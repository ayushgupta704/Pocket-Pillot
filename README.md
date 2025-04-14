
## Overview

The application allows users to manage their financial accounts, track income and expenses, and set budgets. The backend logic is implemented as Next.js Server Actions, providing a secure and efficient way to interact with the database and perform operations directly from server components or client components.

# 💸 Pocket Pillot

**Pocket Pillot** is a modern and intuitive personal finance tracking web app that helps users manage budgets, track expenses, and stay in control of their financial goals — all in one place.

---

## 🚀 Features

- 🔐 **User Authentication** with Clerk
- 💼 **Account Management** — Create and manage multiple accounts
- 💰 **Transaction Tracking** — Log income and expenses
- 📊 **Budgeting** — Set budgets and monitor spending
- 📁 **Category-wise Analysis** — (Extendable for graphs and visualizations)
- 🌐 **Full Stack with Next.js + Prisma**

---

## 🛠 Tech Stack

| Technology | Purpose |
|------------|---------|
| **Next.js** | Frontend & Backend (App Router) |
| **Prisma** | ORM and Database Management |
| **Clerk** | Authentication and User Management |
| **Tailwind CSS** | Styling and Responsiveness |
| **PostgreSQL** | Database (configurable) |

---
## 🔧 Install dependencies
npm install

## Set up your .env file
DATABASE_URL=your_postgresql_connection_url
CLERK_SECRET_KEY=your_clerk_secret
CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key

## Set up the database
npx prisma generate
npx prisma db push
npm run seed 

## . Run the app locally
npm run dev

## 🔮 Future Enhancements
📉 Income vs Expense Charts — Visual dashboards using libraries like Recharts or Chart.js (done)

🧠 AI-Powered Budget Suggestions — Personalized savings and investment tips using machine learning (inprogress..)

📆 Recurring Transactions — Automate monthly rent, bills, or subscriptions

🔔 Spending Alerts & Notifications — Get notified when you're nearing budget limits (done)

💳 Bank API Integration — Sync real-time transactions with services.

📤 Export Data — Download transactions or budget reports as CSV/PDF

🔍 Advanced Search & Filters — Easily find transactions by tags, amount range, date, or category(done)

🏷️ Smart Categories & Auto-tagging — Automatically categorize transactions using NLP

🧾 Receipt Upload & OCR — Scan bills and auto-fill transaction info

👥 Shared Wallets — Collaborate with family, roommates, or teams on budgets

🔐 Two-Factor Authentication (2FA) — Enhance account security