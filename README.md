<h1 align="center">RestoPos Engine</h1>

<p align="center">From a table on the floor plan to a ticket in the kitchen, RestoPos follows an order through restaurant service.</p>

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" alt="" width="19" height="19" align="absmiddle">&nbsp;React 19 &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" alt="" width="19" height="19" align="absmiddle">&nbsp;TypeScript &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/laravel/laravel-original.svg" alt="" width="19" height="19" align="absmiddle">&nbsp;Laravel 12 &nbsp;·&nbsp; Sanctum &nbsp;·&nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/tailwindcss/tailwindcss-original.svg" alt="" width="19" height="19" align="absmiddle">&nbsp;Tailwind CSS 4
</p>

<p align="center"><a href="#local-setup">Local setup</a> &nbsp;·&nbsp; <a href="#source-guide">Source guide</a></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/alihassanfullstackdev-code/Portfolio-Website/4f272e9386924e3e39414744370681dee4564b1c/ali-hassan-_-portfolio/src/assets/work/restopos.jpg" alt="RestoPos Engine preview from Ali Hassan’s portfolio" width="780">
</p>

## How an order moves

| Station | Capabilities |
| --- | --- |
| **Floor** | Select a table, transfer an order, merge or separate tables, and split an order. |
| **Point of sale** | Open the terminal for a selected table, build a ticket, and submit order items. |
| **Kitchen** | Poll the queue every ten seconds, mark an order ready, and revisit kitchen history. |
| **Stockroom** | Record stock movements, issue supplies to the kitchen, and review supplier records. |
| **Management** | Manage categories, products, staff, roles, and direct user permissions. |

## Repository layout

| Application | Purpose |
| --- | --- |
| [RestoPos client](restopos-pro/restopos/) | React operator interface with Axios, Recharts, and separate views for each station. |
| [RestoPos API](restopos-pro/restopos-backend/) | Laravel API with Sanctum authentication, permission checks, and transactional table operations. |
| [California Pizza](california-pizza/) | A standalone customer-facing menu and promotions site. It runs independently of the operator console. |

## Local setup

Use PHP 8.2 or later with Composer, a local SQL database, Node.js 22, and npm. The commands below start in the repository root in separate POSIX terminals.

> [!IMPORTANT]
> A fresh database needs preparation before staff can sign in and operate the POS. The user model references `role_id`, which the checked-in user migration does not define. The product seeder also uses `category`, while a later migration requires `category_id`. Reconcile these fields and provision a local staff account with the required permissions before running a full service test.

### 1. Laravel API

```bash
cd restopos-pro/restopos-backend
composer install
cp .env.example .env
php artisan key:generate
```

Choose a disposable development database in `.env`. The example selects SQLite. If you keep it, create the empty file with `touch database/database.sqlite`. Inspect the migrations before applying them.

```bash
php artisan migrate
php artisan route:list --path=api
php artisan serve --host=127.0.0.1 --port=8000
```

### 2. Operator console

```bash
cd restopos-pro/restopos
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). The client points to `http://127.0.0.1:8000/api`. If you move the API, review the shared client and the direct requests in the login and kitchen components.

### 3. Optional public menu

In [`california-pizza/`](california-pizza/), run `npm ci` and `npm run dev -- --port 3001` to keep the two Vite apps on separate ports. Each frontend provides `npm run lint` and `npm run build`.

## Source guide

| File | What to look for |
| --- | --- |
| [`restopos-backend/routes/api.php`](restopos-pro/restopos-backend/routes/api.php) | Endpoint groups and permission names. |
| [`restopos-backend/app/Http/Controllers/FloorPlan/TableOperationController.php`](restopos-pro/restopos-backend/app/Http/Controllers/FloorPlan/TableOperationController.php) | Transactions for transfers, merges, and order splits. |
| [`restopos-backend/app/Providers/AppServiceProvider.php`](restopos-pro/restopos-backend/app/Providers/AppServiceProvider.php) | How Laravel checks user permissions. |
| [`restopos/src/api.js`](restopos-pro/restopos/src/api.js) | Base URL and bearer token handling. |
| [`restopos/src/pages/KitchenDisplay/KitchenDisplay.tsx`](restopos-pro/restopos/src/pages/KitchenDisplay/KitchenDisplay.tsx) | Queue polling and order status updates. |

**Service check.** With local sample data and a permitted account, create a dine-in ticket, find it on the kitchen display, mark it ready, and check the order history. Use a second table to test transfers.
