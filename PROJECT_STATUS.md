# Project Status

_Dates, commits and branches are not tracked here; use `git log` for that._

## Current Implementation

### Domain / Models
- `User` (Devise-backed), `Product`, `Order`, `OrderItem` are implemented with associations: `User has_many :orders`, `Order belongs_to :user, has_many :order_items`, `OrderItem belongs_to :order/:product`.
- `Order` has a `status` enum (`pending`, `paid`, `cancelled`, `refunded`) with prefixed methods, and lifecycle methods `pay!`, `cancel!`, `refund!`, `add_product`.
- `User` has a `role` enum (`customer`, `admin`).
- `Order#calculate_total!` runs as a `before_validation` callback, deriving `total_amount` from `order_items`.

### Database
- Postgres schema with 4 tables: `users`, `products`, `orders`, `order_items` (5 migrations, latest adds Devise columns to `users`).
- Prices/amounts stored as integers (no floats), consistent with the README's stated decision.
- DB-level check constraints enforce: `quantity >= 1`, `unit_price > 0`, `total_amount >= 0`, `price > 0`, `stock >= 0`, minimum name/email lengths.
- Unique indexes: case-insensitive product name, case-insensitive user email, `(order_id, product_id)` on order_items.
- Foreign keys enforced at the DB level for `order_items` → `orders`/`products` and `orders` → `users`.

### Testing
- RSpec is the active test framework (FactoryBot, Shoulda Matchers, Faker configured). The leftover Rails `test/` (Minitest) directory has been removed.
- Current run: **98 examples, 0 failures** (`bundle exec rspec`).
  - The pending helper/mailer stub specs were removed; the 302-vs-401 API failures were fixed by `Api::BaseController#force_json_format`.
- **CI runs RSpec:** `.github/workflows/ci.yml` runs `bin/rails db:test:prepare && bundle exec rspec` (the Chrome install and system-test screenshot upload were removed).
- Coverage exists for: models (`Order`, `OrderItem`, `Product`, `User`), the `Orders::CreateOrder` and `Users::UpdateProfile` services, `Orders::SendConfirmationJob`, and API request specs for auth/products/orders.
- Web controllers/views are intentionally not covered — test scope is limited to the critical path (models, services, API).

### Services / Business Logic
- `ApplicationService::Base` / `ApplicationService::Result` provide a small service-object pattern (`.call` class method, `success?`/`failure?`/`data`/`errors`).
- Two services are implemented. `Users::UpdateProfile` updates a user's own profile (name freely; current password required only to change email or password) and is used by the web `Users::RegistrationsController`; it is meant to be reused by the future `PATCH /api/v1/auth/me`.
- `Orders::CreateOrder`: builds an order + order_items inside a transaction, copies `product.price` into `unit_price` at creation time, enqueues a confirmation job, and returns a `Result`. Used by both the web `OrdersController#create` and `Api::V1::OrdersController#create`.

### Authentication
- Devise is installed and wired for the `User` model (`database_authenticatable`, `registerable`, `recoverable`, `rememberable`, `validatable`).
- Web: standard Devise session-based auth (`devise_for :users`, custom `Users::SessionsController` that preserves the cart in session across logout).
- API: a separate, hand-rolled Devise-based flow under `/api/v1/auth` (`signup`, `login`, `logout`, `me`) using `sign_in`/`sign_out` with Devise's warden helpers on an `ActionController::API` base — this reuses the same session-based mechanism rather than tokens/JWT.
- Devise views are present and customized (registrations, sessions, passwords, confirmations, unlocks).

### Authorization
- Role-based, enum-driven (`User#role`: `customer`/`admin`).
- API: `Api::BaseController#require_admin!` returns 403 for non-admins, applied to product `create`/`update`/`destroy`.
- Web: `ApplicationController#require_admin!` redirects non-admins to root with an alert, applied to `ProductsController` `new`/`create`/`edit`/`update`/`destroy`.
- Checks are ad hoc (`role_admin?`), no policy objects.

### API
- Namespaced under `/api/v1`: `products` (full CRUD), `orders` (`index`, `create`, `show`), and `auth` (`signup`, `login`, `logout`, `me`).
- JSON responses are built with `jsonapi-serializer` (`ProductSerializer`, `OrderSerializer`, `OrderItemSerializer`).
- `Api::BaseController` requires authentication by default; `products#index/show` and `auth#signup/login` opt out.
- `Api::BaseController` forces the request format to JSON (`force_json_format`) so Devise returns `401` rather than redirecting when a client omits the `Accept` header.

### Code Style / Tooling
- RuboCop enforces style in CI (`bin/rubocop`); `Layout/IndentationConsistency` (set to `normal`) and `Lint/Debugger` are enabled in `.rubocop.yml`, since omakase turns them off (commit `fdce4c8`, which also normalized code style across controllers/services and bumped `brakeman` to 8.1.0).

- Ruby 3.4.13 (`.ruby-version` and Dockerfile), because `ruby/setup-ruby` has no 3.4.5 build for `ubuntu-latest` (now Ubuntu 26.04).
- CI least privilege: `.github/workflows/ci.yml` sets a workflow-level `permissions: contents: read`, so `GITHUB_TOKEN` is read-only in every job. A job that later needs more (PR comments, SARIF upload) should get that permission on the job itself. The workflow also has a `workflow_dispatch` trigger, so it can be run by hand (`gh workflow run ci.yml --ref <branch>`) once it is on `main`.

- Rails 8.1.4.1 (upgraded from 8.0.4 with `bin/rails app:update`). `config.load_defaults 8.1` (the 8.1 defaults were enabled one by one and the web pages smoke-tested first): API JSON no longer escapes `<`, `>`, `&`; relative redirects without a leading slash raise; `.first`/`.last` raise on tables with no order column. Kept custom `bin/dev` (foreman + Tailwind watcher) and the letter_opener settings; restored the production SSL, Solid Cache and Solid Queue settings the 8.1 template had reset. Validation failures render 422 as `:unprocessable_content` (Rack deprecated `:unprocessable_entity`). `bin/ci` runs the local CI steps from `config/ci.rb` (setup, RuboCop, importmap audit, Brakeman, RSpec, seeds).
- Dependabot (`.github/dependabot.yml`): monthly, with all gem updates grouped in one PR and all GitHub Actions updates in another (was daily, one PR per dependency).
- VS Code debugging: `.vscode/launch.json` provides launch configs for the current spec file, the Rails server, and attaching to a running process (Ruby LSP + `debug` gem).
- VS Code Testing view: the `ruby-lsp-rspec` gem (development group) lets Ruby LSP discover and run RSpec specs from the Testing sidebar, including debugging with breakpoints.

- DevOps plan: `README_devops.md` describes containerizing the app and deploying it to AWS (us-east-2) with Terraform (state in S3), 2 EC2 instances behind an ALB, RDS PostgreSQL with automated backups, GitHub Actions CI/CD (OIDC + SSM rolling deploy), CloudWatch logs, a 5XX alarm with email, a billing budget, a runbook and k6 load tests. **Plan only, nothing built yet**; next step is Docker locally. Tasks tracked in `to_do.md` (DevOps).

- On-demand review: the `rails-reviewer` subagent (`.claude/agents/rails-reviewer.md`, read-only) reviews uncommitted and branch changes for risks, test quality, API contract, docs sync and cleanup, runs rubocop/brakeman/rspec, and ends with a "Verified" line. A generic copy lives in `~/.claude/agents/rails-reviewer-generic.md`. Its first trial run (config-only diff) came back clean.
- Docs-sync hook: `.claude/settings.json` registers a `PreToolUse` hook (`.claude/hooks/ask-docs-update.sh`) that, before `git commit`/`git merge`/`gh pr create`/`gh pr merge`, stops the command when code changed but neither `to_do.md` nor `PROJECT_STATUS.md` did (a commit is checked on its own changes, an amend together with the commit it replaces; a PR or merge on the whole branch), so Claude asks the user in chat whether to update them. If the user chooses to continue without docs, Claude retries with `DOCS_ACK=1`, which records a fingerprint of the code changes in `.git/`; later commits, PRs and merges of the same changes go through, and new code changes ask again. If the user chooses not to proceed, nothing is recorded, so the hook asks again next time.
- RuboCop hook: a second `PreToolUse` hook (`.claude/hooks/rubocop-before-commit.sh`) runs RuboCop before `git commit` on the changed Ruby files (staged, unstaged and untracked). Safe `Layout`/`Style` offenses are autocorrected, and Claude re-stages the files, reports the fixes in chat and retries. Other offenses (Lint, syntax errors, anything not safely correctable) or an autocorrect that removed code stop the commit, so Claude asks the user whether to fix, keep (retry with `RUBOCOP_ACK=1`) or not commit. Pre-autocorrect copies are kept in `.git/claude-rubocop-backup/`.

### Web Frontend
- Server-rendered ERB views styled with Tailwind CSS, using Turbo Frames (`products_grid`) for filtering/search without full page reloads.
- Stimulus controllers: `products_controller.js` (filter tabs + debounced search, submits the form via `requestSubmit`), `cart_controller.js` (client-side quantity increment/decrement, not yet wired into a view), plus the default `hello_controller.js` scaffold.
- Product listing (`/products`) supports filter (`available`/`active`/`all`) and search (`ILIKE` on name); product cards link to a show page.
- Logged-in users have a read-only profile page (`/profile`, `ProfilesController`) and can edit their own profile through Devise's edit-registration page (custom `Users::RegistrationsController` using `Users::UpdateProfile`). Account deletion is blocked (orders are financial records). Flash messages render in the layout, Devise error box restyled, and orders list shows status badges (`OrdersHelper#order_status_badge`).
- Admin-only product `new`/`edit`/`destroy` (soft delete) on the web, sharing a `_form` partial.

### Shopping Cart
- Implemented as a **session-based** cart (no `Cart`/`CartItem` model): `session[:cart]` is a hash of `product_id => quantity`, managed entirely by `CartsController` (`show`, `add`, `remove`, `update`).
- Cart survives logout via `Users::SessionsController#destroy` re-assigning `session[:cart]` after Devise's sign-out.

### Orders / Checkout
- Web checkout: `OrdersController#create` (requires login) reads the session cart, calls `Orders::CreateOrder`, clears the cart session on success, and redirects to the created order or back to the cart with an error.
- `orders#index` and `orders#show` (web) scope orders to `current_user` and render `app/views/orders/index.html.erb` / `show.html.erb`.
- No update/cancel/refund actions are exposed through any controller (web or API) even though the `Order` model has `pay!`/`cancel!`/`refund!` methods — these are currently unreachable from outside a Rails console or test.

### Background Jobs
- `Orders::SendConfirmationJob` (ActiveJob) is enqueued by `Orders::CreateOrder` and calls `OrderMailer.confirmation(order_id).deliver_now`.
- `solid_queue` is the configured Active Job adapter in production (`config.active_job.queue_adapter = :solid_queue`); development/test rely on Rails' default (inline/async) adapter since no explicit adapter is set there.

### Mailers
- `OrderMailer#confirmation` sends an order confirmation email; HTML view exists (`app/views/order_mailer/confirmation.html.erb`), text view does not appear to exist.
- Development delivery uses `letter_opener`; `OrderMailer` has no dedicated spec (covered indirectly via the job spec).

## Feature Status

- [x] Product catalog (browse, filter, search) — web + API
- [x] Session-based shopping cart (add/update/remove)
- [x] Order creation/checkout (web + API), via `Orders::CreateOrder` service
- [x] Order history and detail view (web + API), scoped to current user
- [x] User authentication (Devise, web sessions + API session-based auth)
- [x] Admin authorization — `require_admin!` on product CRUD in both web and API
- [x] Product API — full CRUD, correct 401/403 handling
- [x] Product management UI on the web (show/new/edit/destroy, admin-only)
- [ ] Order lifecycle actions (pay/cancel/refund) exposed via any controller — model methods exist but are unreachable
- [ ] User management API (own account + admin) — API-first priority
- [x] User profile page and self-edit (web, via `Users::UpdateProfile`)
- [ ] Admin user management (web), after the API version
- [x] CI running the RSpec suite
- [x] Rails 8.1 (8.1.4.1) with `load_defaults 8.1`

## Current Development Focus

The customer flow (browse → cart → checkout → order history) and admin product management are complete on both web and API. The project is now **API/backend-first**: user management and order lifecycle transitions (`pay!`/`cancel!`/`refund!`) get built in the API before their web counterparts, with business rules in service objects so the web pages can reuse them later.

## Recommended Next Steps

1. **User management API:** own account (`PATCH /api/v1/auth/me`: name, email, password with current password) and admin endpoints (`/api/v1/users` index/show/update, deactivate). Rules in services (e.g. `Users::UpdateRole`: no self-demotion, never remove the last admin), plus a `UserSerializer`. Decide whether to add an `active` flag on users for soft delete.
2. **Order lifecycle API:** expose `pay!`/`cancel!`/`refund!` through the API, with admin-only refunds.
3. **Token-based API auth:** replace session cookies before a real client uses the API.
4. **Web admin user management** (own profile is done; reuse `Users::UpdateProfile` for the API `PATCH /me`), reusing the services from step 2.
5. **Small cleanups:** remove the commented-out `require_admin!` in `Api::V1::OrdersController`; wire `cart_controller.js` into the cart view or delete it; add a text version of the confirmation email; seed sample products in `db/seeds.rb` (dev users incl. an admin are already seeded).
6. **Later:** authorization policies (Pundit).

## Architectural Notes

- **Service objects:** business logic for order creation is isolated in `Orders::CreateOrder` (via a small `ApplicationService::Base`/`Result` convention), shared by both web and API controllers — the first service, followed by `Users::UpdateProfile`.
- **Web/API separation:** the app serves both a server-rendered Tailwind/Turbo frontend and a JSON API under `/api/v1`, with `Api::BaseController` (`ActionController::API`) separate from `ApplicationController` (`ActionController::Base`). Both reuse the same Devise-backed `User` model and session mechanism rather than token-based auth for the API.
- **Pricing representation:** all money values (`price`, `unit_price`, `total_amount`) are stored as integers, avoiding floating-point currency, reinforced by DB check constraints.
- **Order price snapshots:** `OrderItem#unit_price` is copied from `Product#price` at order-creation time, and `Order#total_amount` is computed via a `before_validation` callback — this is a deliberate financial snapshot pattern (product prices can change later without altering historical orders).
- **Order immutability:** `Order has_many :order_items, dependent: :restrict_with_error` — orders with items cannot be destroyed, consistent with the README's stated intent to treat orders as financial records.
- **Soft deletion:** `Product` uses an `active` boolean flag rather than hard deletion; `Api::V1::ProductsController#destroy` deactivates (`update!(active: false)`) rather than deleting rows.
- **Session-based cart:** the cart is not a persisted model — it lives entirely in the Rails session as a plain hash, which is simple but means it is not shared across devices and is lost if the session/cookie is cleared.
- **Background processing:** `solid_queue` is configured as the production Active Job adapter; order confirmation emails are dispatched asynchronously via `Orders::SendConfirmationJob`, though the job itself calls `deliver_now` (synchronous mail delivery within the async job).

## Learning Progress

- **Implemented/practiced:** ActiveRecord associations and enums, DB-level constraints, service objects, ActiveJob background jobs, ActionMailer, Devise authentication (web and hand-integrated with an API-only controller, including Warden failure-app behavior per request format), role-based authorization on web and API, JSON serialization with `jsonapi-serializer`, Hotwire (Turbo Frames + Stimulus), session-based state (cart), RSpec/FactoryBot/Shoulda Matchers.
- **Not yet explored:** exposing state-machine-like transitions (`pay!`/`cancel!`/`refund!`) through controllers, authorization policy objects (Pundit/CanCanCan), token-based API auth.

## Discrepancies

- **`Order#pay!`/`cancel!`/`refund!`** exist and are unit-tested at the model level, but no controller (web or API) exposes them, so they are not reachable by users.
- **`cart_controller.js`** exists but is not attached to any view.
