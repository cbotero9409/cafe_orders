# To do

## API first

### User management API
- [ ] Own account: `PATCH /api/v1/auth/me` (name, email, password with current password), maybe `DELETE`. Reuse `Users::UpdateProfile` (already used by the web edit page).
- [ ] Admin: `GET /api/v1/users`, `GET /api/v1/users/:id`, `PATCH /api/v1/users/:id` (role, details), deactivate user.
- [ ] Rules in services (e.g. `Users::UpdateRole`: can't demote yourself, can't remove the last admin).
- [ ] `UserSerializer` (jsonapi-serializer) instead of rendering the raw model in `auth#me`.
- [ ] Decide: `active` flag on users (migration) for soft delete, like `Product`.

### Orders API
- [ ] Expose order `pay!` / `cancel!` / `refund!` through the API (refund admin-only).
- [ ] Remove the commented-out `require_admin!` in `Api::V1::OrdersController`.

### Auth
- [ ] Token-based API auth (API currently relies on session cookies).

## Maintenance
- [ ] Rails 8.1 follow-up: replace the deprecated `:unprocessable_entity` status with `:unprocessable_content` (4 controllers, 3 request specs; Rack deprecation warning).
- [ ] Rails 8.1 follow-up: enable the new defaults in `config/initializers/new_framework_defaults_8_1.rb` one at a time (note `escape_json_responses` changes API JSON output), then set `load_defaults 8.1` and delete the file.
- [ ] Close the dependabot branch `rails-8.1.3` (superseded by the 8.1.4.1 upgrade).
- [ ] Decide: drop Active Storage from `config/application.rb` (unused), so `app:update` stops generating its migrations.
- [ ] Test `rails-reviewer` on a deliberately flawed change (missing `includes`, missing `require_admin!`, spec without expectation) on a throwaway branch, to check it catches them.

## DevOps (plan in `README_devops.md`, section 9)
Phase 1, prepare (no AWS costs):
- [ ] Docker: image + Docker Compose working locally (`RAILS_FORCE_SSL` and `DB_HOST` env vars in Rails config).
- [ ] Terraform in `infra/`: budget, ECR, security groups, RDS (backups), 2 EC2, ALB, IAM/OIDC, logs, SNS, 5XX alarm; `terraform validate`.
- [ ] GitHub Actions deploy workflow (build, push to ECR, rolling deploy through SSM).
- [ ] Runbook `docs/runbook_5xx.md` and k6 scripts in `loadtest/`.
- [ ] Cost estimate (AWS Pricing Calculator) and budget limit.

Phase 2, create (costs start): bootstrap S3 state bucket, `terraform plan`/`apply` (budget first), secrets in SSM, first deploy.

Phase 3, test: forced 5XX + runbook, one-instance failure, k6 load/stress tests, RDS restore (optional), `terraform destroy` when done.

## Web (after the API version)
- [ ] Web user administration by admin.
- [ ] Wire up `cart_controller.js` (quantity +/-) in the cart view, or delete it.

## Small cleanups
- [ ] Add text version of `OrderMailer#confirmation` email.
- [ ] `db/seeds.rb`: seed sample products for development (dev users incl. admin already seeded).
- [ ] Authorization policies (Pundit) to replace ad-hoc `role_admin?` checks.

## Ideas for later
- `order_historic` table: record each order status change (pending/paid/cancelled/refunded) with who changed it and when.
