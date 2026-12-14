# Flight Emission Calculator

Estimate the CO2 emissions of a flight in the browser. Search airports, add stopovers, choose aircraft type, cabin class, load factor and passengers, then review a dashboard and an emissions report you can export to Excel.

Live: https://emission-calculator-three.vercel.app

## Features

- Airport search with fuzzy matching (Fuse.js) over the public Algolia airports dataset, with recent searches kept in local storage
- Multi-leg routes with stopovers; distance is the great-circle (haversine) distance of each leg
- Emissions per passenger, total and round trip, with a breakdown of base emissions and the cabin-class and load-factor adjustments
- Dashboard and emissions report tabs, with export to `.xlsx`
- Everything runs client-side; there is no backend

## How it is calculated

Distance times a per-kilometre factor by aircraft type (regional, narrow-body, wide-body), scaled by a cabin-class multiplier (economy, premium, business, first) and adjusted for load factor against a 70% baseline. The factors live in `src/components/CO2Calculator.tsx`. They are simplified planning figures, not an audited methodology, so use the output as an estimate.

## Tech stack

React 18, TypeScript, Vite, Tailwind CSS, Radix UI, Fuse.js, SheetJS (xlsx).

## Run locally

```bash
npm install
npm run dev
npm run build
```

## License

MIT, see [LICENSE](LICENSE).

Built by [Waseem Anjum](https://fabwaseem.com).
