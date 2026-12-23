# Café Orders: Containerization and Deployment Automation

> Status: **plan only**. Nothing in this document has been built yet (see section 6).
> The goal is to keep everything as simple as possible: this is a learning project.

## 1. What is it and who is it for?

Café Orders is a Ruby on Rails application to manage orders for a coffee shop.

It allows:
- Customers to browse products, fill a cart and place orders.
- Administrators to manage the product catalog.

It has a server-rendered web frontend (Tailwind CSS + Hotwire) and a REST API under `/api/v1`.

Today it runs locally and has a GitHub repository.

## 2. What problem are we solving?

The app has a basic continuous integration (CI) pipeline, but no production infrastructure and no automated deployment process.

Currently:
- Tests and code analysis run through GitHub Actions.
- A production `Dockerfile` exists, but it has never been built or tested as part of a flow.
- There is no production environment in the cloud.
- There is no automated process to publish new versions.
- There is no monitoring: nobody would know if the app started failing.

**Goal:** containerize the app, create its AWS infrastructure with Terraform, deploy it on two servers behind a load balancer with an independent managed database (RDS), extend the existing pipeline to deliver and deploy automatically, and get an email when the app returns server errors (5XX).

## 3. The small service (MVP)

A CI/CD process that validates, builds and deploys new versions of Café Orders to AWS, on infrastructure defined as code, with a basic alarm and a runbook.

### Proposed infrastructure

| Component | Responsibility |
|---|---|
| GitHub | Store the source code. |
| GitHub Actions | Automate tests and deployments. |
| Docker | Package the app and its dependencies. |
| Docker Compose | Run the Rails container on each EC2 instance (one small file, same command locally and in AWS). Locally it also starts a PostgreSQL container for development. |
| Terraform | Create and change all AWS resources from code. |
| Amazon S3 | Store the Terraform state (versioned, encrypted, private). |
| Amazon ECR | Store the Docker images. |
| AWS EC2 | Run the Rails container on **two instances, one per Availability Zone** (AZ = separate data center). |
| Amazon RDS (PostgreSQL) | Independent managed database shared by both instances, with automated backups. |
| Application Load Balancer (ALB) | Single public entry point; spreads traffic over both instances and stops sending traffic to an unhealthy one. |
| Security groups | Firewall rules (see below). |
| AWS Systems Manager (SSM) | Run the deploy command on EC2 and open a shell, without SSH. Also stores the Rails master key (Parameter Store). |
| AWS Secrets Manager | Holds the RDS password (created and rotated-ready by RDS itself, never written in our code or state). |
| CloudWatch Logs | Receive the app logs from the container. |
| CloudWatch Alarm + SNS | Detect 5XX errors and send an email. |

Region: **us-east-2** (the project's assigned Region; every resource is created there).

Two identical EC2 instances (AZ A and AZ B) each run only the Rails container (Docker Compose). The database is **not** on the instances: it is an RDS PostgreSQL instance. This way the servers are disposable (they hold no data), and if one dies or is being deployed, the other keeps serving.

```
Internet
   │  HTTP :80
   ▼
┌───────────────┐  HTTP :80    ┌─────────────────────────┐
│ ALB           │ ───────────► │ EC2 #1 (AZ A) web       │──┐
│ (sg-alb)      │  health: /up │ (sg-app)                │  │ PostgreSQL :5432
│               │ ───────────► │ EC2 #2 (AZ B) web       │──┼──────────────►  RDS PostgreSQL
└───────────────┘              │ (sg-app)                │  │                 (sg-db)
                               └───────────┬─────────────┘  │
                                           │ container logs │
                                           ▼
                        CloudWatch Logs ──► Alarm (5XX) ──► SNS ──► email
```

**RDS choices (kept simple):**
- PostgreSQL, smallest instance class (`db.t4g.micro`), small storage, encrypted, **not publicly accessible**, placed in the default VPC subnets (a DB subnet group needs two AZs).
- **Single-AZ** at first to limit cost. **Multi-AZ** (automatic standby in the other AZ) is the next upgrade, so for now the database is the one remaining single point of failure.
- **Basic automated backups** (built into RDS, no extra tooling):
  - Daily automatic snapshot plus transaction logs, kept **7 days** (`backup_retention_period = 7`), in a fixed night-time backup window.
  - This allows **point-in-time restore**: recover the database to any second within those 7 days (for example, just before a bad migration). A restore always creates a *new* RDS instance; the app is then pointed to it.
  - `deletion_protection = true`: Terraform or the console cannot delete the database by accident.
  - Final snapshot on delete (`skip_final_snapshot = false`): if the database is ever deleted on purpose, a last snapshot is kept.
  - Backup storage up to the size of the database is included at no extra cost.
- Rails uses three databases on the same server (`cafe_orders_production`, plus `_cache` and `_queue` for Solid Cache and Solid Queue). All three live in the one RDS instance; the app's `database.yml` will read the host from an environment variable (`DB_HOST`).
- Password: RDS generates it and stores it in Secrets Manager (`manage_master_user_password`), so it never appears in Terraform code or state. Each instance's IAM role is allowed to read that one secret.

**Two instances: things to keep in mind**
- Both run the same image and the same background jobs (Solid Queue runs inside the web process); that is safe because jobs are locked in the database.
- Migrations run at container start (`db:prepare`). If both started at the same moment with a new migration they could collide, so deployments are **rolling**: deploy to instance #1, wait until it is healthy, then instance #2. A side benefit: the app stays up during a deploy.
- Rolling deploys require migrations that are compatible with the previous version of the code while the old instance is still serving (no dropping/renaming columns in one step).
- User sessions are cookies, so either instance can serve any request. Uploaded files (Active Storage uses local disk) would be a problem across two servers; the app does not use uploads today, and S3 would be needed if it does.

### Terraform and state in S3

All AWS resources live in an `infra/` folder, written in Terraform:

- ECR repository, two EC2 instances (created with one `count = 2` block, each in a different subnet/AZ), RDS instance (+ DB subnet group), ALB (+ target group + listener), security groups, IAM roles, CloudWatch log group, SNS topic, CloudWatch alarm, and the GitHub OIDC role used by the pipeline.
- **Remote state in S3:** Terraform keeps a "state" file that records what it created. Instead of keeping it on a laptop, it is stored in a private S3 bucket with versioning (to recover old versions) and encryption. Terraform's built-in S3 lock file (`use_lockfile`) prevents two runs from changing it at the same time.
- **Bootstrap ("chicken and egg"):** Terraform needs the S3 bucket to exist *before* it can store its state there, so the main Terraform code cannot create its own state bucket. "Bootstrap" means creating that one bucket beforehand, once. We do it with a short AWS CLI script (`infra/bootstrap.sh`): create the bucket, turn on versioning, block all public access. It costs a few cents a month. After that, `terraform init` connects to the bucket and everything else is managed by Terraform.
- The bucket name is not committed; it is passed with `terraform init -backend-config="bucket=..."`.

### Security groups and load balancer

Three security groups (stateful firewalls), each one only accepts traffic from the layer in front of it:

| Security group | Inbound rule | Why |
|---|---|---|
| `sg-alb` (load balancer) | TCP 80 from anywhere (`0.0.0.0/0`) | Public entry point. |
| `sg-app` (both EC2) | TCP 80 **only from `sg-alb`** | Nobody can reach the instances directly, only through the ALB. |
| `sg-db` (RDS) | TCP 5432 **only from `sg-app`** | Only the app servers can talk to the database; it has no public access. |

- No SSH (port 22) is opened. To get a shell on an instance we use SSM Session Manager.
- Outbound traffic is open on `sg-app` (the instances need to reach ECR, SSM, Secrets Manager, CloudWatch and package repositories). `sg-db` needs no outbound rules.
- The ALB and the DB subnet group need subnets in two Availability Zones; we use the default VPC subnets to avoid creating a network.
- The instances get public IPs so they can reach AWS services without a NAT gateway (cheaper, simpler). They stay protected by `sg-app`. Private subnets + NAT would be the more secure version, left for later.
- ALB health check: `GET /up` (Rails returns 200 when it boots correctly), against both instances. If one fails, the ALB stops sending traffic to it and uses the other.

**HTTP first, HTTPS later.** The first version serves plain HTTP on the ALB's AWS-provided DNS name (no domain, no certificate). Rails currently has `force_ssl = true`, which would redirect to HTTPS forever and mark cookies as "secure" (so login would break over HTTP). Therefore a small change is needed: make `force_ssl` / `assume_ssl` depend on an environment variable (`RAILS_FORCE_SSL=false` for this stage). HTTPS (own domain + ACM certificate + port 443 listener) is a later step. This HTTP-only setup is for learning, not for real customers.

### Specific automations

**A. Continuous integration (CI): already implemented**

The current pipeline is kept:

- Brakeman: Rails security analysis.
- Importmap Audit: JavaScript dependency audit.
- RuboCop: code style analysis.
- RSpec: automated tests using PostgreSQL.

It runs on Pull Requests and pushes to `main`.

**B. Build and publish images: to implement**

When changes reach `main` and CI finishes successfully:

1. Build the Rails Docker image.
2. Authenticate the pipeline to AWS with **OIDC** (GitHub gets short-lived credentials; no AWS keys are stored in GitHub).
3. Push the image to ECR, tagged with the commit SHA.

**C. Continuous deployment (CD): to implement**

After the image is published:

Rolling, one instance at a time (instance #1, then instance #2):

1. GitHub Actions asks the instance, through SSM, to run the deploy script (no SSH).
2. The instance pulls the new image from ECR.
3. Docker Compose updates the Rails container.
4. A health check (`/up`) confirms the app responds; if not, the deploy job **stops before touching the second instance** (so one healthy server keeps serving) and shows the container logs.
5. Only if instance #1 is healthy, repeat for instance #2.

**Secrets:** the Rails master key is stored in SSM Parameter Store as an encrypted `SecureString`, created once by hand. The database password is generated by RDS and lives in Secrets Manager. None is committed to git, baked into the image, or stored in Terraform state.

**D. Infrastructure changes (Terraform): to implement**

Terraform is run by hand at first (`terraform plan` → review → `terraform apply`). Automating it in GitHub Actions can come later.

### Monitoring: 5XX alarm and email

- **What we watch:** two ALB metrics, added together over 5 minutes.
  - `HTTPCode_Target_5XX_Count`: Rails answered with an error (500, etc.).
  - `HTTPCode_ELB_5XX_Count`: the ALB itself answered 502/503/504, typically because the containers are down or not responding. Watching only the first metric would miss a crashed app.
- **When it fires:** when the total is 5 or more in one 5-minute period (threshold is a Terraform variable). When there is no traffic the alarm stays OK.
- **With two instances,** one failing server does not make users see errors (the ALB routes around it), so this alarm mostly fires on app errors or when **both** are down. Knowing that one instance is unhealthy is a good next alarm (`UnHealthyHostCount`), left for later.
- **What it does:** publishes to an SNS topic that emails an address we set (`alert_email` variable). The email subscription must be confirmed once by clicking the link AWS sends. An email is also sent when the alarm returns to OK.
- **Logs:** the Rails containers write to stdout; Docker's `awslogs` driver sends them to the CloudWatch log group `/cafe_orders/app` (14 days retention, to limit cost), with one log stream per instance so we can tell which server produced a line. Rails already tags each line with a request ID.
- **Learning to read logs:** the runbook includes the commands to use:
  - `aws logs tail /cafe_orders/app --follow` to watch live.
  - CloudWatch Logs Insights queries, for example filtering lines containing `ERROR` or `Completed 500`, and counting errors per 5 minutes.
  - Matching a failing request across lines using its request ID.

### Cost control: billing alarm

To avoid surprises on the bill, an **AWS Budget** (created with Terraform, `aws_budgets_budget`) sends an email when the monthly cost:

- reaches 50% and 80% of the limit (actual spend), and
- is **forecast** to go over 100% (AWS predicts the end-of-month total, so we are warned early).

The monthly limit is a Terraform variable (for example, USD 40, around the expected cost of 2 EC2 + RDS + ALB; to be confirmed with the AWS Pricing Calculator before applying). The email goes to the same `alert_email`.

Budgets is simpler than a CloudWatch billing alarm: it needs no SNS topic and works from any Region. A budget only **warns**; it does not stop anything. To actually cap spending, the project owner can also set a **spend limit** in AWS Settings > Billing, which pauses the project when reached. The budget is created **first**, before any paid resource.

AWS billing data is updated a few times a day, so the email can arrive hours after the cost happened.

### Load and stress tests

Goal: learn how much traffic this small setup supports, where it breaks first (EC2 CPU, Puma threads, RDS connections), and see the alarm and logs react under pressure.

- **Tool:** [k6](https://k6.io) (free, open source). Tests are short JavaScript files kept in `loadtest/`, run from the laptop against the ALB DNS name. It reports response times and error rates, and can fail the test automatically with thresholds (for example, "95% of requests under 500 ms, less than 1% errors").
- **What to call:** read-only endpoints that touch the database, like `GET /api/v1/products` and the products page. **Not** order creation: it would fill the database and send confirmation emails.
- **Three short runs, increasing gradually:**

| Test | What it does | What we learn |
|---|---|---|
| Smoke | 1–2 virtual users for 1 minute | The script and the app work; baseline response time. |
| Load | Ramp to an expected "normal" level (e.g. 20 users) for ~5 minutes | Response times and resource usage under normal traffic. |
| Stress | Keep increasing users in steps until errors or slow responses appear | The breaking point and which component fails first. |

- **What to watch during the test** (CloudWatch metrics, no extra setup): ALB `RequestCount`, `TargetResponseTime` and 5XX counts; EC2 `CPUUtilization` of each instance (traffic should be split roughly 50/50); RDS `CPUUtilization` and `DatabaseConnections`. Plus the app logs in `/cafe_orders/app`.
- **Expected learning points:** the 5XX alarm firing (and its email) when the stress test pushes past the limit; finding the matching errors in the logs with the runbook; and the results become the argument for the "later" items (auto scaling, a bigger RDS).
- **Rules to stay safe and cheap:**
  - Only test our own resources. AWS allows load testing your own applications, but traffic that looks like a DDoS attack falls under AWS's simulated events policy, so we ramp gradually and keep tests short (minutes, not hours).
  - `t3` instances are "burstable": sustained high CPU uses up their CPU credits and, in the default *unlimited* mode, adds a small extra cost. Short tests keep this negligible.
  - Run the tests only after the budget alarm exists, and write down the results (requests per second, p95 response time, where it failed) in `docs/load_test_results.md`.

### Runbook for 5XX errors

A short document, `docs/runbook_5xx.md`, written for whoever receives the alarm email. Planned content:

1. **Confirm:** open the alarm, check the graph, check `http://<alb-dns>/up`.
2. **Which kind of 5XX?** Target 5XX (app error) vs ELB 5XX (app unreachable). Check the ALB target group: are both targets healthy, one, or none?
3. **Read the logs:** the exact commands and Logs Insights queries to find the error and its request ID, and which instance it came from.
4. **Common causes and fixes:** container stopped or crash-looping, cannot connect to RDS (security group, RDS stopped, out of connections or storage), bad deploy, missing/wrong secret, a failed migration.
5. **Actions:** restart with `docker compose up -d` (through SSM Session Manager), roll back by redeploying the previous image tag (manual at first), check RDS status in the console, and how to verify recovery.
6. **After:** write down what happened and what would prevent it.

### Success criteria

Make a code change, merge it into `main`, and, if it passes the validations, have its Docker image built and deployed automatically (one instance at a time) to AWS behind the load balancer. In addition:

- Stopping one instance's container does not interrupt the app (the other one serves), and the instance returns to service after a restart.
- The whole infrastructure can be created from the `infra/` folder with Terraform, and its state is in S3.
- Forcing a 5XX error (for example, stopping the container) triggers the alarm and sends an email.
- A load test result is recorded: how many requests per second the setup handles, its response time, and which component fails first under stress.
- Following the runbook is enough to find the cause in the logs and recover.

## 4. What can go wrong?

- Automated tests can detect errors.
- Building the Docker image can fail.
- GitHub Actions can have authentication problems with AWS (OIDC role or trust policy misconfigured).
- EC2 may fail to pull the image from ECR (instance role permissions).
- The container may not start correctly (missing secret, cannot reach RDS, failed migration).
- The app may not respond after deployment.
- A migration that is not backward compatible could break the old version still running on the other instance during a rolling deploy.
- The instances may not be able to reach RDS (wrong security group or `DB_HOST`) or read the database secret (IAM permissions).
- The service may not be available in the AWS project (spend limit reached, or a service not supported by the plan).
- The default VPC may not exist in the project (the plan assumes it does).
- The Terraform state could be lost or corrupted (mitigated by S3 versioning) or two people could apply at once (mitigated by the lock file).
- RDS is single-AZ at first: if its AZ fails, the app is down until RDS recovers. Deleting the RDS instance with Terraform also deletes its data unless a final snapshot is kept (we will enable deletion protection and a final snapshot).
- A stress test can make the app slow or unavailable while it runs, and long tests add cost (CPU credits, data transfer). Tests are short and only run against our own environment.
- The alarm email could land in spam or the subscription could stay unconfirmed, so the alarm would fire silently.
- Cost: two EC2 instances, an RDS instance and an ALB are billed per hour while they exist (RDS and the ALB are usually the biggest items). The budget email warns us, and `terraform destroy` removes them when we are done practicing (deletion protection must be turned off first for RDS); check the AWS billing page after the first day.

If CI or the image build fails, the deployment must not continue.

## 5. What is left for later?

- HTTPS with a custom domain and ACM certificate (port 443, redirect from 80).
- Auto scaling (an Auto Scaling Group replacing the two fixed instances).
- RDS Multi-AZ (automatic standby in the second AZ) and read replicas.
- Private subnets + NAT for the servers.
- Automatic rollback.
- Alarm for an unhealthy instance (`UnHealthyHostCount`) and RDS alarms (CPU, storage, connections).
- Advanced monitoring and alerts (latency, CPU, disk, dashboards).
- Zero-downtime deployments.
- Running Terraform from GitHub Actions.
- Moving Active Storage uploads to S3 if the app starts using file uploads.

## 6. What is verified and what is not?

- **Executed:** Rails app running locally, GitHub repository, basic CI pipeline.
- **Checked with a sample:** nothing yet. Docker and AWS have not been tested.
- **Design only:** Docker Compose setup, Terraform infrastructure, S3 state, security groups, ALB, two EC2 instances, RDS with automated backups, billing budget, load/stress tests, ECR publishing, rolling deployment, 5XX alarm with email, logs, and the runbook.

## 7. Contributions

Individual project. The analysis, containerization, infrastructure setup and deployment automation are done by a single person.

## 8. Who changes, who approves and who observes?

- **Who changes:** the developer who modifies the code or the Terraform files and creates Pull Requests.
- **Who approves:** the responsible developer who reviews and approves the changes (including the output of `terraform plan`) before merging into `main` or applying infrastructure.
- **Who observes:** the developer who checks the GitHub Actions results, verifies the app works after deployment, and receives the alarm emails.

## 9. Proposed order of work

Everything is prepared and checked **locally first, at zero cost**. AWS only starts charging when `terraform apply` creates the resources, so that happens at the end, once everything is ready.

**Phase 1: Prepare (no AWS costs)**

1. Docker: make the image and Docker Compose work locally (`RAILS_FORCE_SSL` and `DB_HOST` changes included).
2. Write all the Terraform code in `infra/`: budget, ECR, security groups, RDS (with backups), two EC2 instances, ALB, IAM/OIDC, logs, SNS, 5XX alarm.
3. Check it without creating anything: `terraform fmt`, `terraform validate`.
4. Write the GitHub Actions deploy workflow (it does nothing until the AWS resources exist and the repository variables are set).
5. Write the first version of the runbook and the k6 test scripts (`loadtest/`); try the smoke test against the local Docker Compose app.
6. Estimate the monthly cost with the AWS Pricing Calculator and decide the budget limit.

**Phase 2: Create (costs start here)**

7. `aws login`; confirm the Region (us-east-2) and the account plan (free/paid, spend limit) in AWS Settings.
8. Bootstrap: create the S3 state bucket (cents per month); `terraform init`.
9. `terraform plan`: shows exactly what will be created, still at no cost. Review it.
10. Apply the budget first (`terraform apply -target=aws_budgets_budget...`), then the rest with `terraform apply`. Confirm the SNS email subscription.
11. Create the Rails master key in SSM Parameter Store; first deploy to one instance, check app + RDS connection, then the second.
12. Push to `main` and watch the automated rolling deploy.

**Phase 3: Test and operate**

13. Force a 5XX error, receive the alarm email, follow the runbook, read the logs; improve the runbook.
14. Test availability: stop one instance's container and confirm the app keeps working.
15. Load and stress tests with k6 (smoke → load → stress), watching CloudWatch; record results in `docs/load_test_results.md`.
16. Test a point-in-time restore of RDS (optional, creates a temporary extra database).
17. Update `README.md`, `to_do.md` and `PROJECT_STATUS.md` as each stage is completed.
18. When done practicing: `terraform destroy` (after disabling RDS deletion protection) to stop all costs.
