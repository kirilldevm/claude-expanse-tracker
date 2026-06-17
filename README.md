# Finance Tracker

A simple personal finance tracker for monitoring income and expenses. Built with React and Vite, it provides a dashboard summary, transaction entry form, and filterable transaction list.

## Features

- **Dashboard summary** — View total income, total expenses, and current balance at a glance
- **Add transactions** — Record income or expenses with a description, amount, type, and category
- **Filter transactions** — Narrow the list by type (income/expense) or category
- **Categories** — food, housing, utilities, transport, entertainment, salary, other

## Tech Stack

- [React](https://react.dev/) 19
- [Vite](https://vite.dev/) 7
- ESLint

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- npm

### Installation

```bash
npm install
```

### Development

Start the dev server with hot reload:

```bash
npm run dev
```

Open the URL shown in the terminal (typically `http://localhost:5173`).

### Build

Create a production build:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

### Lint

```bash
npm run lint
```

## Usage

1. Review the summary cards at the top for income, expenses, and balance.
2. Use the **Add Transaction** form to record a new entry:
   - **Description** — What the transaction was for
   - **Amount** — Dollar amount
   - **Type** — Income or expense
   - **Category** — One of the predefined categories
3. Browse the transaction table below and use the filters to show only income, only expenses, or a specific category.

> **Note:** Transactions are stored in memory only. Refreshing the page resets all data.

## Project Structure

```
├── public/          # Static assets
├── src/
│   ├── App.jsx      # Main app component (state, forms, transaction list)
│   ├── App.css      # App styles
│   ├── main.jsx     # React entry point
│   └── index.css    # Global styles
├── index.html       # HTML shell
├── vite.config.js   # Vite configuration
└── package.json
```

## License

Private project.
