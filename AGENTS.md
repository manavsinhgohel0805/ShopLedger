# Repository Guidelines

## Project Structure & Module Organization

`server.js` configures Express, serves `public/`, and mounts API routers. Keep HTTP concerns in `routes/`: `products.js`, `orders.js`, `customers.js`, and `reports.js`. Put business logic in `lib/` (inventory, orders, pricing, tax, ledger, invoices, reports, storage, dates, and coupons). The browser UI is plain HTML/CSS/JavaScript under `public/`. `config.js` holds shop, tax, coupon, and runtime settings. `data/db.json` is the mutable JSON ledger; treat it as production-like data. See `docs/architecture.svg` for the component and order-flow map.

## Build, Test, and Development Commands

- `npm start` runs `node server.js` and listens on `PORT` or port 3000.
- `npm test` currently exits with an error because no test suite is configured. Do not report it as a passing verification.

There is no build step, linter, formatter, or test framework in `package.json`. Do not add tooling or dependencies without explicit agreement.

## Coding Style & Naming Conventions

Use the established JavaScript style: CommonJS (`require`, `module.exports`), `var`, two-space indentation, semicolons, and single-quoted strings. Use lower-case filenames and clear domain names such as `inventory.js` and `recordSettlement`. Keep handlers thin: validate/shape requests, then call named `lib/` functions.

Use the current data shapes consistently. Products use `id`, `sku`, `name`, `price`, `stock`, `reserved`, and `hsn`; new order lines use `id` and `qty` (not `productId`). Any stock, cancellation, Khata, coupon, or GST change needs an end-to-end review of `routes/orders.js`, `lib/inventory.js`, `lib/orders.js`, `lib/ledger.js`, `lib/pricing.js`, and `lib/invoice.js`.

## Testing & Verification

Add focused automated tests before changing financial or inventory behavior; place them in a clearly named test directory and document the command in `package.json`. Until then, verify API behavior using isolated data and valid JSON. Cover successful and rejected orders, exact-stock boundaries, duplicate SKUs, cancellation/restocking, Khata reversals, coupon limits, and invoice totals.

## Commits & Pull Requests

Match the existing short, lower-case imperative style: `fix order cancellation stock restore`. Keep commits single-purpose. PRs should state user-visible behavior, affected routes/modules, data migration or backup implications, verification performed, and screenshots for `public/` changes. Link the issue or ticket when available.

## Security & Data Handling

Never commit real customer data, credentials, or exports. Avoid logging personal information. Because writes replace the full JSON file, make backups before data-shape changes and avoid unrelated edits to `data/db.json`.
