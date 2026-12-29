# Osteria Sera & Forma

Two independent concept businesses in Riffa sharing one Node.js service. Original AI-generated photography. All prices and stock are illustrative. Use fictional contact details when evaluating.

## Osteria Sera

![Osteria Sera](osteria/desktop.png)

Browse dinner, review ingredients and reserve one of three seatings with live capacity checks. [Mobile layout](osteria/mobile.png)

## Forma

![Forma](forma/desktop.png)

Explore furniture, filter by category, edit a persistent bag and place a next-day studio pickup order. Stock is reserved at checkout. Payment takes place at pickup. [Mobile layout](forma/mobile.png)

## Start

Use Node 24+ and run `node server.mjs`. Visit http://127.0.0.1:4173/ for both sites. The server uses built-in SQLite. Set STAFF_KEY to a long random secret of at least 20 characters before starting to enable /staff. Staff can review, complete and cancel tickets. Cancellations restore stock or table capacity.

Set HOST, PORT and DB_PATH as needed. Use a persistent writable disk and one app instance. Before real orders, supply actual venue and pickup addresses, verify menu and allergen information, configure HTTPS, staff access, backups, abuse protection, notification delivery and a privacy and retention policy. This project has no live payment gateway. GitHub Pages cannot run the backend.

## Test

With Chrome installed, run `npm install --no-save playwright-core` then `node test.mjs`. Tests use an isolated in-memory database and update the screenshots.
