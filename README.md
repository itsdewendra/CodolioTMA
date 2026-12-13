# CodolioTMA - Transaction Management Application

A React and Tailwind CSS personal transaction management web application for organizing income and expense entries by date, visualizing category breakdowns with Google Charts, and exporting transaction ledgers to PDF.

- **Repository**: [https://github.com/itsdewendra/CodolioTMA](https://github.com/itsdewendra/CodolioTMA)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Build, Run, and Lint](#build-run-and-lint)
- [Screenshots](#screenshots)

## Overview

CodolioTMA provides an interactive client-side dashboard backed by structured sample transaction data (`src/data/transactions.js`). Users can inspect daily income and expense summaries, filter records in real time, create or edit transactions in modal dialogs, and download formatted PDF reports.

## Features

- **Real-Time Search and Filtering**: Filter transactions by title query, transaction type (`Income` / `Expense`), category (`Healthcare`, `Shopping`, `Travel`, `Investment`, `Entertainment`, `Utilities`, `Transportation`, `Salary`, `Freelance`), and currency (`INR`, `USD`, `EUR`, `JPY`).
- **Date-Grouped Ledger Cards**: Automatically sorts transactions newest-first and groups them by date with per-day total income and total expense counters (`src/components/Card.jsx`).
- **In-Place Edit and Delete**: Click any transaction card to open the edit modal or delete entries with confirmation prompts.
- **Add Transaction Modal**: Floating action button opens `InputCard` (`src/components/InputCard.jsx`) to record new income or expense transactions.
- **Category Analytics**: Side-by-side Google Charts pie charts (`src/components/PieChart.jsx`) displaying income and expense distributions alongside aggregate totals.
- **PDF Ledger Export**: Exports the transaction table to `transactions.pdf` using `jsPDF` and `jspdf-autotable`.
- **Theme Support**: Includes `ThemeSwitcher` (`src/components/ThemeSwitcher.jsx`) and `Navbar` (`src/components/Navbar.jsx`) components using Tailwind CSS dark mode classes.

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Frontend | React 18, Vite 5, Tailwind CSS 3, Flowbite, Flowbite React, Lucide React |
| Visualization & Export | `react-google-charts`, `jspdf`, `jspdf-autotable` |
| Tooling | ESLint 8, PostCSS, Autoprefixer |

## Project Structure

```text
CodolioTMA/
|-- index.html                      # Application HTML entry point
|-- package.json                    # Dependencies and Vite/ESLint scripts
|-- tailwind.config.js              # Tailwind and Flowbite configuration
`-- src/
    |-- App.jsx                     # Root component rendering Transactions view
    |-- main.jsx                    # React DOM entry point
    |-- data/transactions.js        # Sample multi-currency transaction dataset
    `-- components/
        |-- transactions.jsx        # Search, filters, grouping, charts, and PDF export
        |-- Card.jsx                # Grouped transaction list, edit modal, delete confirm
        |-- InputCard.jsx           # New transaction form modal
        |-- PieChart.jsx            # Income and expense Google PieCharts
        |-- Navbar.jsx              # Navigation header component
        `-- ThemeSwitcher.jsx       # Light/dark theme toggle component
```

## Configuration

This application runs completely client-side using in-memory state initialized from `src/data/transactions.js`. No environment variables or `.env` file are required.

## Build, Run, and Lint

### Prerequisites

- Node.js (`v18+`) and npm

### Commands

```bash
git clone https://github.com/itsdewendra/CodolioTMA.git
cd CodolioTMA
npm install
```

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Vite local development server. |
| `npm run build` | Build production assets into `dist/` (verified with `vite build`). |
| `npm run preview` | Preview the built `dist/` bundle locally. |
| `npm run lint` | Run ESLint across JS/JSX files. |

## License

MIT License — see [LICENSE](LICENSE).