# Personal Finance Tracker - Backend Actions

This document describes the server-side actions for a personal finance tracking application built using Next.js, Prisma, and Clerk for authentication. These actions handle core business logic related to accounts, transactions, budgets, and data seeding.

## Overview

The application allows users to manage their financial accounts, track income and expenses, and set budgets. The backend logic is implemented as Next.js Server Actions, providing a secure and efficient way to interact with the database and perform operations directly from server components or client components.

## Features (Implemented in Actions)

*   **User Authentication:** Leverages Clerk (`@clerk/nextjs/server`) to secure actions and associate data with the logged-in user.
*   **Account Management:**
    *   Create new financial accounts (`createAccount` in `dashboard.js`).
    *   Retrieve all accounts for the logged-in user (`getUserAccounts` in `dashboard.js`).
    *   Set a specific account as the default (`updateDefaultAccount` in `accounts.js`).
    *   Retrieve a specific account along with its transactions (`getAccountWithTransactions` in `accounts.js`).
*   **Transaction Management:**
    *   List transactions for a specific account (included in `getAccountWithTransactions`).
    *   Bulk delete transactions and automatically update the corresponding account balances (`bulkDeleteTransactions` in `accounts.js`).
*   **Budget Management:**
    *   Set or update the monthly budget for the user (`updateBudget` in `budget.js`).
    *   Retrieve the current budget and compare it against the current month's expenses for a specific account (`getCurrentBudget` in `budget.js`).
*   **Data Seeding:**
    *   Populate the database with sample transaction data for development and testing purposes (`seedTransactions` in `seed.js`).

## Technology Stack

*   **Framework:** Next.js (App Router with Server Actions)
*   **Authentication:** Clerk
*   **ORM:** Prisma
*   **Database:** (Assumed - e.g., PostgreSQL, MySQL, SQLite - compatible with Prisma)
*   **Language:** JavaScript (Node.js environment)

## Project Structure (Actions)

The core backend logic resides in the `actions/` directory:

*   `actions/accounts.js`: Handles operations specific to individual accounts, including fetching details, managing transactions linked to an account, and setting the default account.
*   `actions/dashboard.js`: Contains actions generally related to the user's overall dashboard view, such as creating accounts and listing all user accounts. *(Note: Some functions might logically fit better in `accounts.js`)*.
*   `actions/budget.js`: Manages user budget settings and retrieves budget vs. spending data.
*   `actions/seed.js`: Contains utility actions for seeding database data, primarily for development.

## Key Functions / API

### `actions/accounts.js`

*   `updateDefaultAccount(accountId)`: Sets the specified account as the user's default, unsetting others. Requires authentication.
*   `getAccountWithTransactions(accountId)`: Fetches a single account by its ID, including its associated transactions (ordered by date descending) and transaction count. Requires authentication.
*   `bulkDeleteTransactions(transactionIds)`: Deletes multiple transactions by their IDs and adjusts the balance of the affected account(s) accordingly within a database transaction. Requires authentication.

### `actions/dashboard.js`

*   `createAccount(data)`: Creates a new account for the logged-in user. Handles setting the first account as default. Requires authentication. `data` object should contain `name`, `balance`, `currency`, `type`, `isDefault` (optional).
*   `getUserAccounts()`: Retrieves all accounts associated with the logged-in user, including their transaction counts. Requires authentication.

### `actions/budget.js`

*   `getCurrentBudget(accountId)`: Fetches the user's set budget amount and calculates the total expenses for the current month for the specified `accountId`. Requires authentication.
*   `updateBudget(amount)`: Creates or updates the monthly budget amount for the logged-in user. Requires authentication.

### `actions/seed.js`

*   `seedTransactions()`: **For Development Only.** Clears existing transactions for a hardcoded account (`ACCOUNT_ID`) and user (`USER_ID`) and populates it with 90 days of randomly generated sample income/expense transactions. Updates the account balance. *Note: Requires the specified `USER_ID` and `ACCOUNT_ID` to exist in the database.*

## Setup and Usage

1.  **Prerequisites:** Node.js, npm/yarn, a database supported by Prisma.
2.  **Environment Variables:** Set up a `.env` file with your `DATABASE_URL` and Clerk API keys (`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`).
3.  **Database Migration:** Run `npx prisma migrate dev` to set up the database schema.
4.  **Dependencies:** Install project dependencies using `npm install` or `yarn install`.
5.  **Running the App:** Start the Next.js development server: `npm run dev` or `yarn dev`.
6.  **Calling Actions:** These server actions are designed to be imported and called from Next.js Server Components or Client Components within the application.

## Data Handling

*   **Serialization:** A `serializeTransaction` helper function is used to convert Prisma's `Decimal` types for `balance` and `amount` fields into standard numbers before returning data from actions. This is important for client-side compatibility.
*   **Error Handling:** Actions generally use `try...catch` blocks and return an object with either `{ success: true, data: ... }` or `{ success: false, error: errorMessage }`. Some actions might throw errors directly, which should be handled by the calling component.
*   **Cache Revalidation:** `revalidatePath` from `next/cache` is used after data mutations (create, update, delete) to ensure the UI reflects the latest changes (e.g., after creating an account, `revalidatePath("/dashboard")` is called).

## Seeding Data

To populate the database with sample data for development:

1.  Ensure the `USER_ID` and `ACCOUNT_ID` specified in `actions/seed.js` exist in your database. You might need to create a user and an account manually or modify the script to use dynamic IDs.
2.  Trigger the `seedTransactions` action. This might be done via:
    *   A dedicated button/page in the development environment UI that calls the action.
    *   A separate script that imports and runs the action (requires careful setup for environment and authentication context if needed, though this specific seed script doesn't use `auth`).

---

This README provides a starting point based on the provided action files. You should expand it with details about the frontend, deployment, testing, and other relevant aspects of the full application.
