# PennyPilot

**A privacy-first personal finance dashboard that keeps your data in your browser.**

PennyPilot is a modern, responsive personal finance tracker for recording income and expenses, checking cash flow, tracking a monthly spending budget, and exporting your data. It does not require an account or a backend server.

![PennyPilot](https://placehold.co/1200x650/f7f8fc/20202a?text=PennyPilot+Personal+Finance+Dashboard)

## Features

- **Privacy-first storage:** transactions and budget are saved in your browser's `localStorage`.
- **Dashboard overview:** balance, income, expenses, savings rate, cash-flow chart, and budget progress.
- **Transaction management:** add, edit, delete, search, and filter transactions.
- **Categories:** separate income and expense categories.
- **Currency display:** switch between USD, INR, EUR, GBP, AED, and CAD.
- **Data portability:** export transactions as CSV or export/import a complete JSON backup.
- **Responsive interface:** desktop, tablet, and mobile layouts.
- **No account required:** no application backend and no analytics code included.

## Tech stack

- React
- Vite
- Recharts
- Lucide React
- CSS

## Requirements

- Node.js 18 or later (Node.js 20 LTS recommended)
- npm

## Run locally

```bash
git clone https://github.com/YOUR_USERNAME/pennypilot.git
cd pennypilot
npm install
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

## Production build

```bash
npm run build
npm run preview
```

The production-ready site is generated in the `dist/` directory.

## Data and privacy

PennyPilot stores your transactions and budget in browser `localStorage` on the device and browser profile you use. The app does not send this data to an application server.

Important details:

- Clearing browser site data can delete your PennyPilot data.
- Data is not automatically synced between browsers or devices.
- Anyone with access to the same browser profile may be able to view the data.
- Use **Export JSON backup** regularly to keep a portable copy.
- Importing a JSON backup replaces the transactions currently in the app.
- Currency selection changes how amounts are displayed. It does not convert amounts between currencies.

The Google Fonts stylesheet is loaded from Google Fonts in the current UI. If you need a fully offline experience with no third-party requests, remove the `@import` line at the top of `src/styles.css` and use system fonts.

## Project structure

```text
pennypilot/
├── index.html
├── package.json
├── README.md
├── LICENSE
├── .gitignore
└── src/
    ├── App.jsx
    ├── main.jsx
    └── styles.css
```

## Roadmap ideas

- Recurring transactions
- Custom categories and category budgets
- Monthly reports and print-friendly summaries
- Optional passphrase-protected encrypted backups
- Installable Progressive Web App support
- Unit and component tests
- Accessibility review and keyboard navigation improvements

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a branch: `git checkout -b feat/your-feature`.
3. Make and test your changes.
4. Open a pull request with a clear description of the change.

For substantial changes, open an issue first to discuss the proposed approach. Please do not submit real financial data in bug reports or screenshots.

## License

Released under the MIT License. See [`LICENSE`](./LICENSE).

---

Built for people who want a clearer view of their money without handing their financial history to another service.