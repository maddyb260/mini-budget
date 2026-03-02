# Mini Budget App (React + Vite)

A lightweight budgeting app that runs fully in the browser and stores your data in **localStorage**.

## Features
- Add **income** and **expense** transactions
- Optional category + notes
- Live totals: income, expenses, net balance
- Filters (type + category) and search
- Data persists via localStorage
- Export / import JSON backup

## Requirements
- Node.js 18+ recommended

## Run locally
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Project structure
- `src/` app source
- `src/lib/storage.ts` localStorage helpers
- `src/lib/budget.ts` core calculations
