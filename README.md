# Expense Manager · Billu Budget

A responsive personal-finance **frontend prototype** designed to explore expense-entry, budget insights and savings-goal workflows. The current application runs in the browser using React and TypeScript.

## Implemented workflows

- Guided onboarding with user preferences.
- Responsive navigation and dashboard with example financial summaries.
- Quick-add expense form; submitted transactions are saved to browser local storage.
- Spending trend and category visualizations using demonstration data.
- Interactive savings-goal creation and contribution tracking in React state.
- Illustrative expense forecasts based on mock history and simple trend calculations, not a trained ML model.
- Settings interface and JSON export of browser-stored data.

## Current architecture and limitations

```text
React components (TypeScript)
      |
      +-- Browser localStorage: onboarding / quick-add transactions / settings
      +-- React state: savings goals and current UI
      +-- Example data: dashboard / insights / forecasts
```

The code includes the Supabase JavaScript package, but the main application currently uses local browser storage and in-memory state. A connected Supabase authentication/database workflow and standalone Express backend are not established by the committed implementation. Dashboard charts still use sample data; new quick-add transactions are not yet reflected in every dashboard/insights view. Settings controls are UI prototypes, not guarantees of encryption, biometrics or cloud backup. Forecasts are illustrative and are not financial advice.

## Run locally

Install Node.js and npm, then:

```bash
git clone https://github.com/Krishna-Kush-05/Expense-Manager.git
cd Expense-Manager
npm ci
npm run dev
```

Open the URL printed by Vite. Build a production bundle with `npm run build`.

## Technology

- React 18, TypeScript, Vite
- Radix UI components, utility CSS, Lucide icons
- Recharts for visualizations
- Browser local storage

## Repository map

- [src/App.tsx](src/App.tsx): app state, navigation and transaction persistence.
- [src/components/](src/components/): onboarding, dashboard, quick add, insights, goals, predictions, settings and shared UI.
- [package.json](package.json): development and build scripts.

## Roadmap

1. Replace dashboard mock data with saved transaction history and consistent storage.
2. Persist savings goals and add validated edit/delete operations.
3. Implement and test authentication, database policies and optional sync if Supabase is adopted.
4. Evaluate any future predictive model using real, consented or public data and a separate validation set.

## Credits

Team project by Manmath Kornule, Krishna Kushwah and Om Channawar. Individual roles are not specified in the existing project documentation.
