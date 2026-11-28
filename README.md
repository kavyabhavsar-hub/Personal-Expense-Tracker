# Smart Personal Expense Tracker

A personal finance and expense tracking web application built with React, Tailwind CSS, Recharts, and Lucide icons.

## Features

- **Dashboard**: Income, expense, and net balance overview, interactive charts, category budget tracking, and a searchable/filterable transaction ledger.
- **Savings Goals**: Set target amounts and target dates and track progress toward savings milestones.
- **Bills & Reminders**: Track upcoming bills, due dates, and payment status.
- **AI Copilot & Scan**: Finance co-pilot chat assistant, voice text entry, and receipt scan workflow.
- **Tools & Split**: Built-in bill splitter and net worth calculator.
- **Audit Logs & Profile**: Activity log history, user profile management, and light/dark theme toggle.

## Tech Stack

- **Frontend**: React 18 (`react-scripts`)
- **Charts**: Recharts
- **Icons**: `lucide-react`
- **Styling**: Tailwind CSS (`Plus Jakarta Sans` typography, dark mode support)

## Project Structure

```text
personal-expense-tracker/
├── public/
│   └── index.html
├── src/
│   ├── context/
│   │   └── ThemeContext.js
│   ├── pages/
│   │   └── Dashboard.js
│   ├── utils/
│   │   └── api.js
│   ├── App.js
│   └── index.js
├── .env.example
├── .gitignore
├── metadata.json
└── package.json
```

## Getting Started

### Prerequisites

- Node.js (v18+ recommended) and npm (or Bun)

### Installation & Local Development

1. Install dependencies:
   ```bash
   npm install
   ```

2. (Optional) Configure environment variables by copying `.env.example` to `.env.local`:
   ```bash
   cp .env.example .env.local
   ```
   > Note: Transaction data and user session state are persisted locally in `localStorage`, with an optional REST API client in `src/utils/api.js` (defaulting to `http://localhost:5001/api`).

3. Start the development server:
   - On macOS / Linux:
     ```bash
     npm start
     ```
   - On Windows PowerShell:
     ```powershell
     npx react-scripts start
     ```

4. Build for production:
   ```bash
   npm run build
   ```
