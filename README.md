<div align="center">

# 💰 Expense Tracker

**A full-stack personal finance app for tracking income and expenses, setting monthly budgets, automating recurring transactions and saving toward goals.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=for-the-badge&logo=mongoose&logoColor=white)
![EJS](https://img.shields.io/badge/EJS-B4CA65?style=for-the-badge&logo=ejs&logoColor=black)
![Passport](https://img.shields.io/badge/Passport-34E27A?style=for-the-badge&logo=passport&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)

[Live Demo](#-live-demo) · [Features](#-features) · [Tech Stack](#-tech-stack) · [Architecture](#-architecture) · [Getting Started](#-getting-started) · [Routes](#-routes)

</div>

---

## 📖 Overview

Expense Tracker is a server-rendered web application built with **Node.js, Express and MongoDB**. Each user gets a private dashboard showing total income, total expenses and remaining balance, with monthly category budgets, recurring income/expense rules and savings goals in one place. Built-in checks warn when a new expense would push the balance negative or exceed a category budget, helping users stay on top of their spending.

## 🚀 Live Demo

**[expensetracker-00.onrender.com/expense](https://expensetracker-00.onrender.com/expense)**

> **Note:** The app is hosted on Render's free tier, so the first request after a period of inactivity can take **~30–60 seconds** while the server wakes up.

## ✨ Features

- 🔐 **Authentication** – Sign up, log in and log out with Passport (local strategy + `passport-local-mongoose`), sessions persisted in MongoDB via `connect-mongo`.
- 💸 **Income & expense tracking** – Create, view, edit and delete transactions with type, amount, category, date and description. Only the owner can edit their entries.
- 📊 **Dashboard summary** – Total income, total expenses, remaining balance and a "Budget Health" indicator (Good / Fair / Poor).
- 🛡️ **Spending safeguards**
  - Blocks an expense that would make the balance negative.
  - Warns when an expense would exceed the category's monthly budget.
  - Warns when the remaining balance drops below 20% of total income.
  - New transactions must be dated within the current month and year.
- 🎯 **Monthly budgets** – Set a spending limit per category per month and see usage per budget on the dashboard.
- 🔁 **Recurring transactions** – Daily, weekly, bi-weekly, monthly, quarterly or yearly rules with optional end dates; pause/resume, and process all due items in one click (creates the matching transactions and schedules the next due date).
- 📈 **Recurring dashboard charts** – Category and income-vs-expense charts rendered with Chart.js, plus **CSV export** of recurring transactions.
- 🏦 **Savings goals** – Target amount, deadline and category, with contributions, progress percentage, remaining amount and days left; goals are marked complete when the target is reached.
- 🌗 **Light / dark theme** – Toggle stored in `localStorage`, defaulting to the system preference.
- 🔑 **Password UX** – Strength indicator on sign-up and show/hide password toggle.
- ⚠️ **Flash messages & error page** – Friendly feedback for actions, invalid IDs and 404s.

## 🛠️ Tech Stack

| Layer | Technology |
| --- | --- |
| Runtime | Node.js |
| Server framework | Express 4 |
| Templating | EJS with `ejs-mate` layouts |
| Database | MongoDB (Atlas) |
| ODM | Mongoose 8 |
| Authentication | Passport, `passport-local`, `passport-local-mongoose` |
| Sessions | `express-session` + `connect-mongo` |
| Frontend | HTML, CSS, vanilla JavaScript, Chart.js, Font Awesome |
| Utilities | `connect-flash`, `method-override`, `dotenv` |
| Hosting | Render |

## 🧭 Architecture

The app follows a classic server-rendered pattern: Express routers handle each feature area, query MongoDB through Mongoose models and render EJS views.

```mermaid
flowchart LR
    B[Browser] -->|HTTP request| A[app.js<br/>Express server]
    A --> M[Middleware<br/>session · passport · flash · method-override]
    M --> R{Routers}
    R --> U["/ — user.js<br/>signup · login · logout"]
    R --> E["/expense — expense.js"]
    R --> BG["/budget — budget.js"]
    R --> RC["/recurring — recurring.js"]
    R --> S["/savings — savingsGoal.js"]
    E & BG & RC & S & U --> MD[(Mongoose models)]
    MD --> DB[(MongoDB Atlas)]
    E & BG & RC & S & U --> V[EJS views]
    V -->|HTML response| B
```

## 📂 Project Structure

```
expenseTracker/
├── app.js                  # Express setup, sessions, Passport, route mounting, error handler
├── middlewares.js          # isLoggedIn and isOwner guards
├── ExpressError.js         # Custom error class
├── models/
│   ├── user.js             # User (passport-local-mongoose)
│   ├── expense.js          # Income / expense transaction
│   ├── budget.js           # Monthly category budget
│   ├── recurringTransaction.js  # Recurring rule + next-due-date logic
│   └── savingsGoal.js      # Savings goal with progress virtuals
├── routes/
│   ├── user.js             # Signup, login, logout
│   ├── expense.js          # Transactions + dashboard
│   ├── budget.js           # Budgets
│   ├── recurring.js        # Recurring transactions
│   └── savingsGoal.js      # Savings goals
├── views/                  # EJS templates (auth, expense, budget, recurring, savings, layout, includes)
├── public/
│   ├── css/                # Page and theme stylesheets
│   └── js/                 # Client scripts (charts, CSV export, theme toggle, password helpers)
├── DEPLOYMENT_*.md         # Deployment notes
└── package.json
```

## 🏁 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 16.20.1 or newer (required by Mongoose 8)
- A MongoDB connection string (e.g. a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster or a local MongoDB instance)
- Git

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/ghanshyamhadiya/expenseTracker.git
cd expenseTracker

# 2. Install dependencies
npm install
```

### Environment variables

Create a `.env` file in the project root (it is already listed in `.gitignore`). It is loaded automatically when `NODE_ENV` is not `production`.

| Variable | Purpose |
| --- | --- |
| `MONGO_ATLAS_URL` | MongoDB connection string (used for app data and session storage) |
| `SECRET` | Secret used to sign session cookies and encrypt the session store |
| `NODE_ENV` | Optional. Set to `production` in deployment to skip loading `.env` |

### Run the app

```bash
node app.js
```

The server starts on **http://localhost:3000**. Open **http://localhost:3000/signup** to create an account; you will then be redirected to the dashboard at `/expense`.

> There is no `npm start` script in `package.json`, so start the server with `node app.js`.

## 🗺️ Routes

### Authentication

| Method | Path | Description |
| --- | --- | --- |
| GET | `/signup` | Sign-up form |
| POST | `/signup` | Register and log in a new user |
| GET | `/login` | Login form |
| POST | `/login` | Authenticate with Passport |
| GET | `/logout` | Log out |

### Transactions (`/expense`) – login required

| Method | Path | Description |
| --- | --- | --- |
| GET | `/expense` | Dashboard: totals, budget overview, transaction list |
| GET | `/expense/new` | New transaction form |
| POST | `/expense/new` | Create a transaction (balance and budget checks) |
| GET | `/expense/update/:id` | Edit form (owner only) |
| PUT | `/expense/update/:id` | Update a transaction (owner only) |
| DELETE | `/expense/remove/:id` | Delete a transaction |

### Budgets (`/budget`)

| Method | Path | Description |
| --- | --- | --- |
| GET | `/budget/add` | New budget form |
| POST | `/budget` | Create a monthly category budget |
| DELETE | `/budget/:id/delete` | Delete a budget |

### Recurring transactions (`/recurring`) – login required

| Method | Path | Description |
| --- | --- | --- |
| GET | `/recurring` | List recurring rules with charts |
| GET | `/recurring/new` | New rule form |
| POST | `/recurring` | Create a rule |
| GET | `/recurring/edit/:id` | Edit form |
| PUT | `/recurring/:id` | Update a rule |
| DELETE | `/recurring/:id` | Delete a rule |
| POST | `/recurring/process` | Generate transactions for all due rules |
| POST | `/recurring/:id/toggle` | Pause / resume a rule |

### Savings goals (`/savings`) – login required

| Method | Path | Description |
| --- | --- | --- |
| GET | `/savings` | List savings goals |
| GET | `/savings/new` | New goal form |
| POST | `/savings` | Create a goal |
| GET | `/savings/edit/:id` | Edit form |
| PUT | `/savings/:id` | Update a goal |
| DELETE | `/savings/:id` | Delete a goal |
| POST | `/savings/:id/contribute` | Add a contribution to a goal |

> `PUT` and `DELETE` requests are sent from HTML forms using `method-override` (`?_method=PUT` / `?_method=DELETE`).

---

<div align="center">

### 👤 Author

**Ghanshyam Hadiya**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/ghanshyam-hadiya-13971b2bb/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ghanshyamhadiya)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://ghanshyamhadiya.vercel.app/)

</div>
