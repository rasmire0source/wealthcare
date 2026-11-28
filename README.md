a basic money management app

## WealthPulse

A single-page personal money manager (`index.html`): income/expenses,
budgets, savings goals, friend splits, money lent, insights, PIN lock,
and JSON/CSV backup. All data stays in the browser's `localStorage`.

### Deploying on Vercel

No build step. Import the repo in Vercel with the **Other** framework
preset, leave the build command empty and the output directory as the
repo root; Vercel serves `index.html` at `/`.
