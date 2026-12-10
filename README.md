# BudgetTracker — Student Budget & Subscription Tracker

A full-stack personal finance web application designed for students to track income, expenses, category budgets, recurring subscriptions, savings goals, and shared bills—built with **React 18**, **Vite**, **Recharts**, and **Supabase (PostgreSQL + Auth + RLS)**.

**Live Demo:** [https://budgettracker-rose.vercel.app](https://budgettracker-rose.vercel.app)

![BudgetTracker Transactions View](docs/budgettracker-transactions.png)

---

## Features

- **Authentication & Protected Routes:** Email/password registration and login powered by Supabase Auth, with route protection via `AuthContext` and `ProtectedRoute`.
- **Dashboard:** High-level overview of total balance, income, expenses, and recent financial activity.
- **Transactions:** Full income and expense management with search, filtering, categories, and dedicated transaction creation.
- **Category Budgets:** Define monthly spending limits per category and track utilization.
- **Subscriptions:** Track monthly and yearly recurring subscriptions along with upcoming payment dates.
- **Savings Goals:** Create savings targets with target amounts, current progress, and target dates.
- **Split Bill:** Split shared expenses across multiple people and track `Pending` / `Paid` status.
- **Analytics:** Visual spending breakdowns and trend charts rendered with Recharts.
- **Profile & Settings:** Manage user profile details and application preferences.

---

## Database & Security (`supabase_schema.sql`)

The PostgreSQL schema in [`supabase_schema.sql`](supabase_schema.sql) defines 6 tables (`profiles`, `transactions`, `subscriptions`, `budgets`, `savings_goals`, `bill_splits`) with:

- **Row Level Security (RLS)** enabled across all tables so authenticated users can only access their own records (`auth.uid()`).
- **Automatic Profile Trigger (`on_auth_user_created`)**: A PL/pgSQL `SECURITY DEFINER` trigger automatically creates a row in `public.profiles` when a new user registers.
- **Query Indexes:** Indexes on `transactions(user_id)` and `transactions(date)` for fast transaction filtering.

---

## Tech Stack

- **Frontend:** React 18, React Router 6, Recharts, Lucide React, CSS
- **Backend / Database:** Supabase (PostgreSQL, Auth, Row Level Security, PL/pgSQL Triggers)
- **Build & Deployment:** Vite 5, Vercel

---

## Local Setup

### Prerequisites
- Node.js 18+ and npm
- A [Supabase](https://supabase.com) project

### 1. Clone and install dependencies

```bash
git clone https://github.com/emirbsl/BudgetTracker.git
cd BudgetTracker
npm install
```

### 2. Configure environment variables

Copy `.env.example` to `.env` and add your Supabase project URL and anon key:

```bash
cp .env.example .env
```

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

### 3. Initialize the database

Open the SQL Editor in your Supabase dashboard and execute [`supabase_schema.sql`](supabase_schema.sql) to create all tables, RLS policies, triggers, and indexes.

### 4. Run the development server

```bash
npm run dev
```

To create a production build:

```bash
npm run build
npm run preview
```
