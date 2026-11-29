# Cafe de Flora

A polished single-store cafe ordering prototype for an AI-enabled college PBL project.

## Run locally
1. Install Node.js 18+.
2. Open a terminal in this folder.
3. Run: `node server.js`
4. Open: `http://localhost:3000`

## Features
- Yellow/black/cream responsive cafe identity
- 12 menu categories and 70+ generated menu items
- Search, category filtering, Pure Veg filter and sorting
- Favourites saved in localStorage
- Persistent cart with quantity controls and bill breakdown
- Working demo coupons: `FLORA20`, `FREEDEL`, `BITE10`
- Validated checkout with address, phone, email and PIN
- Demo UPI/Card/COD/Wallet selection (no real credentials collected)
- Order confirmation with generated Flora order ID
- Auto-progressing demo order tracking
- My Orders history stored locally
- Demo profile stored locally
- Table reservation confirmation
- Offers section
- Owner dashboard based partly on locally generated orders
- Mobile navigation, toast messages and empty states

## Render deployment
1. Put these files in a GitHub repository.
2. In Render choose **New > Web Service** and connect the repository.
3. Runtime: Node.
4. Build command: leave blank or use `echo No build required`.
5. Start command: `node server.js`.
6. Deploy and open the generated `.onrender.com` URL.

## Prototype vs production
### Working prototype features
Menu browsing, search/filter/sort, cart math, coupons, favourites, profile, reservations, checkout validation, order history, order tracking and dashboard interactions work in the browser.

### Demo-only / not production-ready
- Login/profile is localStorage, not secure authentication.
- Payments are simulated and intentionally do not collect real payment credentials.
- Orders/reservations are stored locally and are not sent to a restaurant database.
- Tracking advances using browser timers rather than a delivery network.
- Dashboard is a demonstration view and includes sample visualization values.
- Food photography is loaded from remote Unsplash image URLs and requires internet access.

For a production system, add a database, authenticated accounts, server-side validation, a real payment gateway, secure order APIs, restaurant operations tools, notifications, and production analytics.
