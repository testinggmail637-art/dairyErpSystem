# Dairy ERP

A web-based ERP for an Indian dairy business: own cow/buffalo herd, milk collection center (farmers, Fat/SNF
rate charts, payments), milk sales (B2C home delivery subscriptions and B2B bulk supply with monthly billing),
cow/buffalo buying & selling, expenses, loans & overdraft, staff, and profit reports — with every litre and every rupee traceable.

---

## Project status

| Phase | Module | Status |
|---|---|---|
| 0 | Foundation (login, roles, settings, appearance, monitoring, audit log, backups) | ✅ Done (v0.0.0) |
| 1 | Expense Management (no approval) + Excel import | ✅ Done (v0.1.0) |
| 2 | Animals, Milk Production, Milk Stock | ✅ Done (v0.2.0) |
| 3 | Customers, Delivery, Billing, Payments | ✅ Done (v0.3.0) |
| 3A | Loans, Overdraft & Credit Cards | ✅ Done (v0.3.1) |
| 4 | Farmers & Collection Center | ✅ Done (v0.4.0) |
| 5 | Health, Breeding, Feed | ✅ Done (v0.5.0) |
| 6 | Animal Trading & Staff | ✅ Done (v0.6.0) |
| 7 | Dashboard & Reports | ✅ Done (v0.7.0) |
| 8 | Integrations (WhatsApp/SMS, payment gateway, analyzer, portal, PWA …) | ⏸ Only on explicit instruction |

Detailed task-by-task progress: [`docs/PROGRESS.md`](docs/PROGRESS.md) · Version history: [`CHANGELOG.md`](CHANGELOG.md)

---

## Features

- **Expenses** ✅ — two-level categories (9 defaults, tree view); vendors with opening balance; expenses saved directly
  (no approval) as paid (with payment mode) or credit (adds to what we owe the vendor), with quantity/unit, receipt
  upload (private) and filters/totals/Excel export; staff without edit rights may change only their own entry on the
  same day; reason required for edits/deletes (audit log); vendor payments and a vendor ledger with running balance;
  reports — daily, monthly category × section, category-wise, vendor outstanding — on screen, Excel and PDF;
  **Excel import** — template with dropdowns, upload up to 5,000 rows, preview with per-cell errors and duplicate
  warnings, import valid rows, download error rows to fix and re-upload, import history, revert within 7 days.
- **Herd & milk production** ✅ — cow/buffalo breeds (16 seeded); animals with photo, tag unique per farm, breed, mother,
  stage, ownership and filters; animal profile (details, calves, milk history with chart, expenses, status history,
  audit log); stage / status / ownership changes with date and reason kept as history; expenses can be linked to an
  animal; **milk entry grid** for a date and shift (all active milking females, last 3 entries as a hint, live totals,
  phone friendly), single entry with fat/SNF, edit/delete with a reason; **milk drop alerts** when an animal gives
  20 % (farm setting) less than its usual; reports — daily (animal × shift), monthly (day by day), animal-wise — on
  screen, Excel and PDF.
- **Milk stock** ✅ — one ledger per stock (own farm / collection × cow / buffalo); every milk entry moves stock at once;
  daily stock sheet (opening, in, delivered, wastage, home use, calf feeding, adjustment, closing); record wastage /
  home use / calf feeding; adjustments (permission) with a reason; outgoing milk beyond the stock is refused unless the
  farm allows negative stock; ledger with running balance.
- **Customers, delivery & billing** ✅ — routes with a delivery person; products (cow / buffalo milk, default rate);
  customers (home / business, auto code, route stop, opening balance, credit limit) with own rates from a date;
  subscriptions with pauses; daily delivery sheet (scheduled + Generate button); delivery person's mobile sheet
  (delivered / skip / litres / collect payment — milk leaves stock); admin delivery grid (bulk mark delivered, row edit
  with reason); one-off / B2B dispatch with fat / SNF and the dairy plant's readings; bills (single / bulk drafts,
  finalize with number, balance snapshots and PDF, cancel); payments set against bills oldest first (paid / part paid,
  advance); adjustments (discounts / extra charges); customer ledger with running balance (Excel / PDF); sales
  reports (customer-, route-, product-wise, dairy plant reconciliation).
- **Loans, overdraft & credit cards** ✅ — loans and overdrafts with EMI schedule (reducing / flat / interest-only), all loan types (personal, business, dairy / NABARD, vehicle, gold, private, card EMI, OD, cash credit, KCC, credit card), monthly / quarterly / half-yearly / yearly instalments, moratorium, broken-period interest, bullet repayment, rate per year or month, processing fee as expense; payments (split oldest instalment first, editable to the bank's, interest → expense, paid x / y, outstanding), bank charges, prepayment (lower EMI or finish earlier), rate change (EMI or period), close / re-open; OD / CC / KCC entries (withdrawal within the limit, repayment, interest debited, charges, subvention) with running balance and interest estimate; credit cards (card chosen on expenses, statement / due date, bill payment, interest + GST and fees, "part paid — interest is running" warning); daily reminders; dashboard loan cards; Expenses "Loan" filter with "Loan principal repaid" and "Total cash paid out" beside the expense total; reports — loan summary, instalments due, interest & principal per loan / type / financial year, loan statement, monthly payments by type (screen, Excel, PDF).
- **Collection center** ✅ — farmers (auto code F-001, bank / UPI details, opening balance, own rate chart, remote search); rate charts by fixed rate, fat rate, fat + SNF rate or fat / SNF slabs, with minimum fat / SNF, one default per milk on a date and a rate preview calculator; fast keyboard-only collection entry (farmer code, litres, fat, SNF → live rate and amount, Enter saves; below-standard milk asks Accept at this rate or Reject; shift totals below); collection list with filters and totals, edit / delete with reason (operators: own entries, same day); accepted milk goes into collection stock, rejected milk does not; farmer advances; 10-day payment cycles (draft statements with bonus / advance / other deductions, finalize, pay one by one or all in cash, undo with reason; collections of a cycle are locked); statement PDF per farmer; bank sheet Excel; reports — daily collection by shift, farmer-wise collection (litre-weighted fat / SNF), rejected milk.
- **Health, breeding & feed** ✅ — treatments with milk withdrawal date and an optional linked expense (one per treatment, follows edits); vaccine types (6 defaults + own, repeat interval) and vaccinations for one or many animals with next due date and "due" list; breeding events (heat, AI, natural service, pregnancy check, abortion) with expected calving date (cow 280 / buffalo 310 days) and pregnant badge; calvings (mother → milking, lactation + 1, calf created with its mother; undo with reason); Dry off and Mark as heifer actions, dashboard suggestion for female calves over 12 months; feed items with reorder level, opening / purchase / consumption / adjustments, stock and value (purchase = one expense, consumption none, never below zero); daily bell reminders (`reminders:daily`); withdrawal warning on milk entry.
- **Animal trading** ✅ — parties (buyers / sellers, opening balance, ledger with running balance); purchases that create the animals inline (source purchased, approx. age → estimated birth date) with transport / commission / other costs shared by price and an optional first payment; sales of active animals (status sold, leaves milk entry, history kept; cancel with reason makes them active again) with selling costs and a receipt PDF; payments paid / received in installments, linked to a purchase or sale; estimated P&L per animal (purchase cost + expenses + feed × average cost vs sale net + own-herd milk value) on the animal page; trading summary report.
- **Staff & salary** ✅ — staff members (monthly salary, joining / leaving date, optional login user; edits with reason); daily attendance on one screen for all staff (present / absent / half day / leave / holiday); advances (not expenses); monthly salary runs — draft slips from attendance (paid days = present + holiday + ½ half day, leave paid only if the farm setting says so), bonus / deductions, advance recovered by default, finalize → one Labour › Salary expense per staff member and the month locked, mark paid, salary slip PDF; attendance register and salary register reports.
- **Dashboard & reports** ✅ — dashboard cards (today's own production, collection, deliveries, wastage, stock by source and type, expenses, month-to-date sales, customer receivables and unbilled milk, farmer / vendor payable, party balances, loans, milk drop alerts, "needs attention" list: vaccinations due, expected calvings, low feed, overdue bills; money cards only with `dashboard.financial`), charts (milk in and out for 30 days; income vs costs by day / week / month / year), all SQL-aggregated and cached 5 min per farm (cleared on every write). **Reports** (Reports menu, each with period filters, Excel and PDF): expenses (daily, monthly, category-wise, category × month, section × month, vendor outstanding); milk production (daily, monthly, animal-wise, lactation-wise, milk balance / reconciliation with below-zero days, 7 / 30 / 90-day milk forecast); collection (daily by shift, farmer-wise, rejected milk); sales (customer, route, product, dairy plant reconciliation); receivables aging (0–30 / 31–60 / 61–90 / 90+), farmer payables and party balances as of a date; profitability (cost per litre, profit per animal, collection center margin, simple P&L — management summary); loans; animal trading; staff attendance and salary registers.
- **Admin panel** ✅ — login by email or mobile (inactive users blocked, even mid-session); users with roles and
  farms, owner-role protection; roles with a permission matrix; farm settings; sections and payment modes; audit log
  (who changed what, old → new, reason); **Appearance** (logo, colours, fonts, light/dark/auto theme, login page, PDF
  header/footer, live preview, presets, reset; each user can pick their own theme); System Monitor (Pulse, owner only);
  nightly backups with in-app alerts; every screen limited to the current farm (farm switcher when a user has several).

---

## Tech stack

- PHP 8.3+, Laravel 12.x (or newer stable) — modular monolith
- MySQL 8 (InnoDB, utf8mb4)
- Blade + Bootstrap 5.3 + jQuery, Select2, Flatpickr, DataTables, Chart.js — **no npm / no Vite / no build step**
  (libraries committed in `public/vendor/`, versions in `public/vendor/VERSIONS.md`)
- Packages: spatie/laravel-permission, spatie/laravel-activitylog, spatie/laravel-backup, maatwebsite/excel,
  barryvdh/laravel-dompdf, yajra/laravel-datatables-oracle, laravel/pulse, sentry/sentry-laravel,
  intervention/image, laravel/telescope (dev only), Pest, Pint

---

## Requirements

- PHP 8.3+ with extensions: bcmath, ctype, curl, dom, fileinfo, gd, intl, mbstring, openssl, pdo_mysql, tokenizer, xml, zip
- Composer 2
- MySQL 8 (production). MariaDB 10.4+ also works for local development (XAMPP): set `DB_CONNECTION=mariadb`

---

## Installation (local)

```bash
git clone https://github.com/testinggmail637-art/dairyErpSystem.git dairy-erp && cd dairy-erp   # private repo
composer install
cp .env.example .env && php artisan key:generate
# create databases: dairy_erp and dairy_erp_test
cp .env.example .env.testing   # set DB_DATABASE=dairy_erp_test
php artisan key:generate --env=testing
php artisan migrate --seed
php artisan db:seed --class=DemoSeeder   # optional demo data
php artisan serve
```

Open http://127.0.0.1:8000 for the public website (Hindi; English at `/en`) and **http://127.0.0.1:8000/admin** for the ERP — or, with XAMPP, put the project in `htdocs` and open
http://localhost/<folder>/public (set `APP_URL` to the same). Tests: keep `APP_URL=http://localhost` in `.env.testing`.

### Default login (local only — change immediately)

| Role | Email / Phone | Password |
|---|---|---|
| Owner | value of `OWNER_EMAIL` / `OWNER_PHONE` in `.env` | value of `OWNER_PASSWORD` |
| Accountant (demo) | `accountant@dairy.test` / `9876500001` | `password` |
| Herd staff (demo) | `herd@dairy.test` / `9876500002` | `password` |
| Collection operator (demo) | `collection@dairy.test` / `9876500003` | `password` |
| Delivery boy (demo) | `delivery@dairy.test` / `9876500004` | `password` |

Demo users and a year of demo data come from `php artisan db:seed --class=DemoSeeder` (local only — it refuses to run
in production and skips itself if the demo data already exists). Phase 1 data: 25 vendors, ~2,700 expenses over the
last 12 months, month-end vendor payments. Phase 2: 30 animals and a year of milk. Phase 3: 4 routes, 88 customers
(85 home, 2 hotels, 1 dairy plant), subscriptions, ~41,000 deliveries, finalized monthly bills and payments. Phase 4:
60 farmers (40 cow, 20 buffalo), a fat + SNF chart for cow and a fat chart for buffalo, ~41,500 collections, 30 advances
and 36 ten-day payment cycles (older ones paid; the last three: paid, finalized but unpaid, draft). Phase 5:
4 feed items with a year of weekly purchases (each an expense) and daily consumption, 25 treatments (3 under milk
withdrawal now), FMD / HS / deworming rounds, AI + pregnancy checks on half the milking animals. Phase 6: 3 trading parties, 2 purchases (3 animals), a
sale with an installment received, 4 staff with two months of attendance, an advance, last month's salary run
finalized and paid (salary expenses) and this month's as a draft. Phase 7 (dashboard and reports) adds no tables and
reads all of the above; on this year of data a cold dashboard load takes about 0.7 s on a local XAMPP machine.

---

## Important `.env` settings

| Key | Example | Purpose |
|---|---|---|
| `APP_TIMEZONE` | `Asia/Kolkata` | All dates in IST |
| `APP_URL` | `http://localhost/dairyErpSystem/public` | Base URL (XAMPP sub-folder locally) |
| `WEBSITE_FARM_ID` | *(empty)* | Farm shown on the public website (empty = first active farm) |
| `DB_CONNECTION` | `mysql` (prod) / `mariadb` (XAMPP) | Database driver |
| `DB_DATABASE` | `dairy_erp` | Main database |
| `OWNER_NAME`, `OWNER_EMAIL`, `OWNER_PHONE`, `OWNER_PASSWORD` | | First owner user created by seeder |
| `QUEUE_CONNECTION` | `database` | Background jobs |
| `PULSE_ENABLED` | `true` | Monitoring dashboard |
| `PULSE_SLOW_REQUESTS_THRESHOLD` | `1000` | ms |
| `PULSE_SLOW_QUERIES_THRESHOLD` | `500` | ms |
| `SENTRY_LARAVEL_DSN` | _(empty = disabled)_ | Error alerts |
| `DB_DUMP_BINARY_PATH` | `C:/xampp/mysql/bin` (XAMPP) / empty (Linux) | Folder with `mysqldump`, for backups |
| `BACKUP_DISKS`, `BACKUP_PATH`, `BACKUP_ARCHIVE_PASSWORD` | `backups`, empty, empty | Where backups go / optional zip password — see `docs/BACKUP_RESTORE.md` |
| `EXPORT_QUEUE_ABOVE` | `5000` | Excel exports with more rows are built in the background (needs `queue:work`) and announced in the bell |
| `IMPORT_REVERT_DAYS` | `7` | An imported Excel upload can be reverted (its expenses deleted) only within this many days of the import |

---

## Running background processes

```bash
php artisan schedule:work     # local; in production use cron: * * * * * php artisan schedule:run
php artisan queue:work        # production: under Supervisor
php artisan pulse:check       # production: under Supervisor (server stats)
```

Scheduled jobs (IST, defined in `routes/console.php`):

| Time | Command | What |
|---|---|---|
| 02:00 | `backup:run` | Database + uploads backup to `storage/app/backups` (kept 14 days) |
| 02:30 | `backup:clean` | Delete backups older than 14 days |
| 03:00 | `backup:monitor` | Health check; owners get a bell notification if a backup failed or is too old |
| 03:30 | `exports:prune` | Delete queued Excel export files older than 3 days |
| every 5 min | `deliveries:generate --scheduled` | Today's delivery sheet for each farm, once, after its "Delivery sheet time" (Settings → Farm). Manual: `php artisan deliveries:generate 2026-11-10` |
| daily 08:00 | `loans:reminders` | Bell notifications to users with `loans.view`: instalment due in 3 days / today / overdue (day 1, then weekly), card bill due in 3 days, interest debit day of OD / CC / KCC, limit renewal in 15 days. Each farm once a day |
| daily 07:00 | `reminders:daily` | Bell notifications, one summary per kind, to users with its permission: vaccinations overdue / due within `vaccination_reminder_days` (`health.view`), expected calvings up to `calving_reminder_days` ahead or up to 30 days late (`breeding.manage`), feed at / below reorder level (`feed.view`), yesterday's milk drop alerts (`milk_production.view`), overdue unpaid customer bills (`bills.view`). Each farm once a day |

Restore steps: `docs/BACKUP_RESTORE.md`.

---

## Monitoring

| Tool | URL / where | Who |
|---|---|---|
| Laravel Pulse | `/pulse` (Settings → System Monitor) | Owner only (`monitoring.view`); admin/staff get 403. Slow requests > 1000 ms, slow queries > 500 ms, exceptions, queues, users, server stats (needs `php artisan pulse:check` running); 7 days of data |
| Sentry | sentry.io project | Active only when `SENTRY_LARAVEL_DSN` is set; no personal data sent; 20 % tracing |
| Telescope | `/telescope` | Local development only (`APP_ENV=local`); never installed in production (`composer install --no-dev`) |

---

## Running tests

```bash
php artisan test        # uses dairy_erp_test (MySQL), never the main DB
./vendor/bin/pint
```

Current: 788 tests passing (end of Phase 7); the full suite takes about 15 minutes on a local XAMPP machine — while
working run one file or `--filter=<Name>`. `tests/Feature/Phase<N>AcceptanceTest.php` (Phase 0–7, plus 3A) walks through
each phase's acceptance criteria end to end; Phase 7's runs on the full DemoSeeder year and checks every report total
against plain SQL sums of its source tables. `tests/Feature/Performance/QueryCountTest.php` guards against N+1 queries.

---

## Roles & permissions (summary)

| Role | Can do |
|---|---|
| Owner | Everything, including roles, farms, monitoring |
| Admin | Everything except roles, farms, monitoring |
| Accountant | Expenses, vendors, bills, payments, loans, farmer payments, salary, reports |
| Herd staff | Milk entry, health, breeding, feed, add expenses |
| Collection operator | Farmer milk collection entry |
| Delivery boy | Own route deliveries and payment collection |

Full list: `docs/DAIRY_ERP_SPEC.md` Section 5; in code `app/Support/Permissions.php` (permissions) and
`app/Enums/RoleName.php` (default role permissions). Permissions are editable from Settings → Roles.
After adding a permission in code run `php artisan db:seed --class=RolesAndPermissionsSeeder` (keeps role edits).

---

## Customizing the look

Settings → **Appearance**: app name, logo, favicon, colors (primary, sidebar, top bar, background, status
colors), font, font size, corner radius, light/dark/auto theme, login page, PDF header/footer. Includes live
preview, presets (Fresh Dairy, Green Dairy, Cream & Butter, Teal Breeze, Blue Professional, Forest Night, Dark Slate) and "Reset to defaults". No code changes needed.
Permission: `appearance.manage` (owner + admin). Each user can pick their own theme in **My profile**.
"Sample PDF" shows the print branding. Developers: colours/fonts come only from the CSS variables printed by
`App\Services\AppearanceService` — never add colour literals to Blade, `app.css`, JS charts (`App.chartColors()`) or PDFs.
Uploaded images are saved in `public/uploads/` by folder: `branding/{farm_id}/` (logo, favicon, login background) and `animals/{farm_id}/` (animal photos + thumbnails). No `storage:link` needed.

---

## Deployment

Summary: Linux VPS, Nginx, PHP-FPM, MySQL, cron for scheduler, Supervisor for queue and Pulse.
Full steps: [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) · Backups & restore: [`docs/BACKUP_RESTORE.md`](docs/BACKUP_RESTORE.md)

---

## Folder structure

```
app/
├── Contracts/              # MovesMilkStock (records that own a milk stock movement)
├── Enums/                  # backed enums for every status/type (RoleName, ExpenseUnit, AnimalType, MilkShift, MilkMovementType …)
├── Exceptions/             # InsufficientMilkStockException (shown as a form error)
├── Exports/                # Excel exports (expenses, report tables, import template, import error rows)
├── Http/
│   ├── Controllers/        # Auth, Account (profile, notifications, export downloads), Farm (switcher),
│   │                       #   Settings (users, roles, farm, sections, payment modes, audit log, appearance),
│   │                       #   Expenses (categories, expenses, vendors, vendor payments, import), Herd (breeds, animals, milk entry,
│   │                       #   milk alerts, health, breeding, feed), MilkStock, Sales (routes, products, customers, subscriptions,
│   │                       #   deliveries, bills, payments), Loans, Collection (farmers, rate charts, collections, farmer payments),
│   │                       #   Trading (parties, purchases, sales, payments), Staff (staff, attendance, advances, salary), Reports, Dashboard
│   ├── Middleware/         # EnsureFarmSelected (farm), EnsureUserIsActive (active)
│   └── Requests/           # all validation (Form Requests), Concerns/RequiresReason
├── Imports/                # ExpenseImportColumns, ExpenseImportReader (xlsx/xls/csv)
├── Jobs/  Listeners/       # GenerateBills (bulk bills), queued export notification; NotifyOwnersOfBackupProblem
├── Models/                 # Farm, User, Role, Activity, Section, PaymentMode, ExpenseCategory, Vendor, Expense,
│   │                       #   VendorPayment, ExpenseImportBatch, ExpenseImportRow, AnimalBreed, Animal, MilkProductionRecord, MilkStockMovement …
│   ├── Concerns/           # BelongsToFarm, TracksUser, Auditable, HasFarmDefaults
│   └── Scopes/             # FarmScope
├── Notifications/          # in-app (bell) notifications
├── Observers/              # AnimalObserver (status / stage / ownership history)
├── Policies/               # ExpensePolicy, VendorPaymentPolicy, MilkProductionRecordPolicy (OwnEntrySameDay rule)
├── Providers/              # AppServiceProvider (bindings, gates, view composers), TelescopeServiceProvider (local)
├── Reports/                # ReportTable (one definition → screen, Excel, PDF)
├── Services/               # business logic, one service per module (Expense, MilkStock, Billing, Loan, Collection, FarmerPayment,
│                           #   AnimalPurchase, SalaryRun …) and per report group (*ReportService, Dashboard) — see docs/CODEMAP.md
└── Support/                # Money, Format, FinancialYear, Color, CurrentFarm, Permissions, Exporter, ReceiptStorage, AnimalPhotoStorage,
                            #   SvgSanitizer, helpers.php
config/                     # dairy.php (owner seed), menu.php (sidebar), backup, pulse, sentry, permission …
database/
├── factories/  migrations/  seeders/   # DatabaseSeeder = roles, default farm, owner, sections, payment modes,
│                                       #   expense categories; DemoSeeder = local demo data (one year)
docs/                       # spec, PROGRESS, DECISIONS, DEPLOYMENT, BACKUP_RESTORE
public/
├── css/app.css  js/app.js  js/modules/   # app code (no build step)
└── vendor/                 # Bootstrap, jQuery, Select2, Flatpickr, DataTables, Chart.js, SweetAlert2, fonts (VERSIONS.md)
resources/views/
├── components/             # x-form.* fields, x-confirm-form, x-data-table, x-money
├── layouts/                # app, guest, partials (sidebar, top bar, branding head, flash)
├── pdf/                    # shared PDF layout, report PDF, appearance sample
└── auth/ account/ settings/ expenses/ herd/ milk-stock/ sales/ loans/ collection/ trading/ staff/ reports/ dashboard.blade.php
routes/web.php  routes/console.php        # routes; scheduled jobs
tests/Feature/ tests/Unit/ tests/Fixtures/ # Pest; PhaseNAcceptanceTest covers each phase's acceptance criteria
```

---

## Documentation index

| File | What it contains |
|---|---|
| `docs/OWNER_HANDBOOK.md` | Owner guide (Hinglish): run, change, push and deploy the project without Claude Code |
| `CLAUDE.md` | Rules for the AI developer |
| `docs/DAIRY_ERP_SPEC.md` | Full specification (tables, rules, phases) |
| `docs/PROGRESS.md` | Phase-wise checklist and work log |
| `docs/DECISIONS.md` | Assumptions and decisions taken during build |
| `docs/WEBSITE_BRIEF.md` | Public website (Phase 7A): goals, brand colours, font, sitemap, page sections, go-live checklist |
| `docs/CODEMAP.md` | Short map of the code (reference module, shared helpers/components) for quick lookup |
| `docs/DEPLOYMENT.md` | Production deployment |
| `docs/BACKUP_RESTORE.md` | Backup and restore steps |
| `CHANGELOG.md` | Version history per phase |
