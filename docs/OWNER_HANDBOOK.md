# Owner Handbook — bina Claude Code ke project kaise chalaye aur badle

> Ye guide aapke (owner) liye hai. Isme simple Hinglish me likha hai ki project ko apne computer par kaise chalaye,
> chhote-mote badlav khud kaise kare, GitHub par kaise bheje aur live server (Hostinger) par kaise update kare.
> Bade technical details ke liye `README.md`, `docs/DEPLOYMENT.md`, `docs/BACKUP_RESTORE.md` dekhe.

---

## 1. Project ek nazar me

- **Kya hai:** Dairy ERP — herd (gaay/bhains), doodh entry, milk stock, customer delivery + bill + payment,
  farmer collection center, loans/OD/credit card, health/breeding/feed, animal trading, staff/salary, reports,
  aur public website (Hindi + English).
- **Technology:** Laravel (PHP 8.2+), MySQL, Blade + Bootstrap 5 + jQuery. **npm / Vite / build step nahi hai** —
  CSS/JS file seedhe edit karo, refresh karo, ho gaya.
- **Do hisse:**
  - ERP (admin panel): `http://localhost/dairyErpSystem/public/admin`
  - Public website: `http://localhost/dairyErpSystem/public/` (Hindi) aur `/en` (English)

---

## 2. Computer par kya install hona chahiye

| Tool | Kaam | Check kaise kare |
|---|---|---|
| XAMPP (Apache + MySQL/MariaDB + PHP 8.2+) | Website chalane ke liye | XAMPP Control Panel me Apache aur MySQL "Start" |
| Composer | PHP packages | terminal me `composer -V` |
| Git | Code save / GitHub par bhejna | `git --version` |
| VS Code | Code edit karna | — |
| GitHub account access | PR banana / merge karna | github.com par login |

Project folder: `C:\xampp\htdocs\dairyErpSystem`

---

## 3. Roz project chalana (local)

1. XAMPP Control Panel kholo → **Apache** aur **MySQL** Start karo.
2. Browser me kholo: `http://localhost/dairyErpSystem/public/admin`
3. Login: `.env` me `OWNER_EMAIL` / `OWNER_PASSWORD` (local default `owner@dairy.test` / `password`).
4. Background kaam (delivery sheet, reminders, backup, bade export) chalane ho to VS Code terminal me alag-alag:
   ```bash
   php artisan schedule:work     # scheduler (har minute check karta hai)
   php artisan queue:work        # bade Excel/PDF export, bulk bill
   ```
   Roz ke chhote kaam ke liye ye zaroori nahi; sirf jab export/bill generation "pending" dikhe.

### Pehli baar setup (naya computer)
```bash
cd C:\xampp\htdocs\dairyErpSystem
composer install
copy .env.example .env               # .env me DB_DATABASE=dairy_erp, DB_USERNAME=root set karo
php artisan key:generate
# phpMyAdmin (http://localhost/phpmyadmin) me 2 database banao: dairy_erp aur dairy_erp_test
php artisan migrate --seed           # tables + roles + owner user + master data
php artisan db:seed --class=DemoSeeder   # (optional) ek saal ka demo data
```
Test ke liye `.env.testing` bhi chahiye (`.env.example` copy karke `DB_DATABASE=dairy_erp_test`, phir
`php artisan key:generate --env=testing`).

> XAMPP me MariaDB aata hai — agar error aaye to `.env` me `DB_CONNECTION=mariadb` kar do.

---

## 4. Kaunsi cheez kahan hai (folder map)

| Aapko badalna hai… | File / folder |
|---|---|
| Rang, logo, font, app ka naam, PDF header | **Code nahi** — ERP me *Settings → Appearance* |
| Farm settings (delivery sheet time, reminder days) | ERP me *Settings → Farm* |
| User / role / permission dena | ERP me *Settings → Users* aur *Settings → Roles* |
| Website ka text (Hindi / English) | `lang/hi/*.php` aur `lang/en/*.php` (jaise `home.php`, `website.php`) |
| Website pages ka design (HTML) | `resources/views/website/pages/`, `resources/views/website/partials/` |
| Website CSS / JS | `public/css/website.css`, `public/js/website.js` |
| Website photos | `public/` ke andar image folder (page me `website.partials.img` se lagti hain) |
| ERP screens (forms, lists) | `resources/views/<module>/…` (jaise `expenses/`, `sales/`, `herd/`) |
| ERP CSS / JS | `public/css/app.css`, `public/js/app.js`, `public/js/modules/` |
| Sidebar menu | `config/menu.php` |
| URL / route | `routes/web.php` (ERP, `/admin` ke andar), `routes/website.php` (website) |
| Business rules (calculation, bill, balance) | `app/Services/*Service.php` |
| Form validation (kaunsa field zaroori) | `app/Http/Requests/<Module>/*Request.php` |
| Kaun kya kar sakta hai (permission list) | `app/Support/Permissions.php`, default roles `app/Enums/RoleName.php` |
| Database table / column | `database/migrations/` (naya file banao — purana mat badlo) |
| Status / type ki list (dropdown values) | `app/Enums/*.php` |
| PDF (bill, report) ka layout | `resources/views/pdf/` |
| Roz ke automatic kaam (time) | `routes/console.php` |
| Code kahan hai, shortcut | `docs/CODEMAP.md` |

---

## 5. Chhote kaam — step by step recipes

Har badlav se pehle **section 7 (Git)** ke step 1 se naya branch banao.

### 5.1 Website ka koi text badalna
1. `lang/hi/home.php` (Hindi) aur `lang/en/home.php` (English) kholo.
2. Purana text dhoondho (VS Code me `Ctrl+Shift+F`), naya likho. **Dono language me** badlo.
3. Browser refresh karo. Na dikhe to: `php artisan optimize:clear`.

### 5.2 Rang / logo / font badalna
ERP → *Settings → Appearance* → badlo → Save. Code ko haath mat lagao.
Code me kabhi `#ff0000` jaise rang seedhe mat likho — hamesha CSS variable (`var(--…)`) use hota hai.

### 5.3 Kisi user ko naya kaam allow karna
ERP → *Settings → Roles* → role kholo → permission tick karo → Save. Code ki zaroorat nahi.

### 5.4 Sidebar me item ka naam / order badalna
`config/menu.php` me `'label' => '…'` badlo ya line upar-neeche karo. Refresh.

### 5.5 Kisi form me naya field (column) jodna — example: Expense me "bill_no"
1. Migration banao (purana migration **kabhi edit mat karo**):
   ```bash
   php artisan make:migration add_bill_no_to_expenses_table
   ```
   File me:
   ```php
   Schema::table('expenses', fn (Blueprint $t) => $t->string('bill_no', 50)->nullable()->after('amount'));
   // down(): Schema::table('expenses', fn (Blueprint $t) => $t->dropColumn('bill_no'));
   ```
   Phir `php artisan migrate`.
2. Model `app/Models/Expense.php` → `$fillable` list me `'bill_no'` jodo.
3. Validation `app/Http/Requests/Expenses/ExpenseRequest.php` → `'bill_no' => ['nullable', 'string', 'max:50'],`
4. Form `resources/views/expenses/expenses/form.blade.php` me:
   `<x-form.input name="bill_no" label="Bill no." :value="$expense->bill_no" />`
5. Dikhana ho to `show.blade.php` / `index.blade.php` me `{{ $expense->bill_no }}`.
6. Agar Service me data manually set hota hai (`app/Services/ExpenseService.php`) to wahan bhi field jodo.
7. Test chalao (section 6).

Paisa ho to column `decimal(12,2)`, litre/kg `decimal(10,2)`, fat/SNF `decimal(5,2)` — **float kabhi nahi**.

### 5.6 Naya permission banana
1. `app/Support/Permissions.php` me sahi group me naam jodo (jaise `'expenses.export'`).
2. Default roles ko dena ho to `app/Enums/RoleName.php`.
3. Route par lagao: `->middleware('can:expenses.export')`.
4. Chalao: `php artisan db:seed --class=RolesAndPermissionsSeeder` (purane role edits safe rehte hain).

### 5.7 Naya poora module (naya screen with list / add / edit / delete)
**Expenses** module ko copy karke banao — har layer ki file `docs/CODEMAP.md` ki pehli table me hai:
migration → Model (`BelongsToFarm` trait zaroor) → Enum (status ho to) → Form Request → Service
(`DB::transaction`) → Policy → Controller → routes (`can:` middleware ke saath) → views (index/form/show)
→ `config/menu.php` me entry → permission (5.6) → test.

### 5.8 Automatic roz ka kaam / time badalna
`routes/console.php` me `->dailyAt('07:00')` jaisa time badlo. Live server par cron chalna chahiye (DEPLOYMENT §6).

---

## 6. Test aur code formatting

```bash
php artisan test --filter=Expense     # sirf ek module ke test (jaldi)
php artisan test                      # poore test (~15 min) — PR se pehle ek baar
./vendor/bin/pint                     # code formatting apne aap theek
```
- Test hamesha `dairy_erp_test` database par chalte hain — asli data safe hai.
- Koi test laal (FAIL) ho to merge mat karo; error message padho, ya Claude Code se fix karwao.

---

## 7. Git aur GitHub — apne haath se

Rule: **`main` par seedha kabhi commit nahi.** Har kaam ek naya branch → Pull Request → GitHub par merge.

```bash
# 1. Latest main se naya branch
git checkout main
git pull --ff-only origin main
git checkout -b fix/expense-bill-no        # naam: fix/…, chore/…, docs/…, task/…

# 2. Kaam karo, test + pint chalao, phir dekho kya badla
git status
git diff

# 3. Save (commit)
git add .
git commit -m "Fix: expense me bill no field"

# 4. GitHub par bhejo
git push -u origin fix/expense-bill-no
```
5. Browser me PR kholo:
   `https://github.com/testinggmail637-art/dairyErpSystem/compare/main...fix/expense-bill-no?expand=1`
   → *Create pull request* → check karo → *Merge pull request*.
6. Merge ke baad local me: `git checkout main && git pull`.

**Dhyan rahe:**
- Remote hamesha `git@github.com-me:…` (personal SSH key) hai — `git@github.com:` mat use karo.
- `.env` file kabhi commit nahi hoti (passwords hain).
- Galti se kuch bigad gaya aur commit nahi kiya: `git restore <file>` (us file ke badlav hat jayenge).

---

## 8. Live server (Hostinger) par update

1. GitHub par PR merge karo.
2. Hostinger hPanel → Git → **Redeploy**.
3. SSH se `public_html` me ye chalao:
   ```bash
   php artisan package:discover
   php artisan migrate --force
   php artisan db:seed --class=RolesAndPermissionsSeeder --force   # sirf jab naya permission aaya ho
   php artisan optimize:clear
   php artisan optimize
   ```
4. Site kholo, login karke check karo.

VPS par update ki poori list: `docs/DEPLOYMENT.md` §9. Pehli baar setup: §11.

> Live par `.env` me `APP_ENV=production` aur `APP_DEBUG=false` hona chahiye.
> `.env` badla ho to `php artisan optimize` dobara chalao, warna purani setting chalti rahegi.

---

## 9. Backup aur restore

- Roz raat 02:00 automatic backup (`storage/app/backups`, 14 din tak) — tabhi jab cron chal raha ho.
- Haath se abhi backup: `php artisan backup:run` (sirf database: `--only-db`).
- **Bada badlav / migration se pehle hamesha backup lo.**
- Backup ki copy server ke bahar bhi rakho (Google Drive / laptop).
- Restore ke steps: `docs/BACKUP_RESTORE.md` §5. Har mahine ek baar restore try karo (§6).

---

## 10. Problem aaye to

| Problem | Kya kare |
|---|---|
| Page blank / "500 Server Error" | `storage/logs/laravel.log` ki aakhri lines padho; `php artisan optimize:clear` |
| Badlav dikh nahi raha | `php artisan optimize:clear`, browser `Ctrl+F5` |
| `.env` badla par asar nahi | `php artisan config:clear` (live par `php artisan optimize`) |
| "Table/column doesn't exist" | `php artisan migrate` (live: `--force`) |
| Login nahi ho raha (local) | `php artisan db:seed --class=OwnerUserSeeder` ya phpMyAdmin me user check |
| 403 "This action is unauthorized" | User ke role me permission nahi — *Settings → Roles* |
| Export / bulk bill atka hua | `php artisan queue:work` chal raha hai? Failed: `php artisan queue:failed` |
| Delivery sheet / reminder nahi aaya | Scheduler (`schedule:work` / live cron) chal raha hai? |
| Website 403 on Hostinger | Root `.htaccess` missing — DEPLOYMENT §11 |
| Page bahut slow | `/pulse` (owner) me slow request / slow query dekho |
| MySQL start nahi ho raha (XAMPP) | Port 3306 koi aur use kar raha hai, ya XAMPP ko admin ki tarah chalao |

---

## 11. Sunehre niyam (inko kabhi mat todna)

1. **Paisa / litre / fat me float nahi.** PHP me `App\Support\Money` (`Money::add`, `Money::mul` …) use karo.
2. Har business table me `farm_id` + model me `BelongsToFarm` trait.
3. Ek se zyada table me likhna ho to `DB::transaction()` ke andar.
4. Purana migration kabhi edit nahi — hamesha naya migration.
5. Finalized bill / statement / salary run / billed delivery edit ya delete nahi hote.
6. Permission backend (route `can:` / Policy) par lagao — sirf menu chhupana security nahi.
7. Rang / font code me hard-code nahi — Settings → Appearance.
8. Expense me **approval workflow nahi** banana (spec ka "out of scope").
9. Har list paginated ho, poori table ek saath load mat karo (site tez rahe).
10. Date `DD-MM-YYYY`, paisa `inr()` helper se (₹1,25,000.00).

---

## 12. Aur kahan dekhe

| File | Kab kholo |
|---|---|
| `docs/PROGRESS.md` (upar ka "Current status") | Kya bana, aage kya banana hai |
| `docs/DAIRY_ERP_SPEC.md` | Kisi module ka poora rule / table |
| `docs/DECISIONS.md` | "Ye aise kyun bana?" — topic se search karo |
| `docs/CODEMAP.md` | Kaunsi file kahan |
| `docs/WEBSITE_BRIEF.md` | Website ke pages / design plan |
| `README.md` | Install, settings, monitoring, roles |
| `docs/DEPLOYMENT.md`, `docs/BACKUP_RESTORE.md` | Server aur backup |

**Wapas Claude Code se kaam karwana ho:** bas bolo "PROGRESS ka next task karo" ya kaam batao — `CLAUDE.md`
me saare niyam pehle se likhe hain. Agar aapne khud kuch badla ho to use bata do (ya PR merge kar do) taaki wo
latest `main` se shuru kare.
