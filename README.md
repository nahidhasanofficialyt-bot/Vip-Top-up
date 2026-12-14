# VIP Top-Up — starter project

A Pipobazar-inspired responsive game top-up website starter with:
- Homepage and sample game packages
- Customer registration/login (password hashes)
- Order creation and customer order history
- Admin order list/status update and product creation API
- SQLite database created automatically

## Run locally
1. Install Node.js 20 or newer.
2. Extract this folder and open a terminal inside it.
3. Run `npm install`.
4. Copy `.env.example` to `.env`.
5. Set a long random `SESSION_SECRET`, and change the admin email/password.
6. Run `npm start`.
7. Open `http://localhost:3000`.

## Important before launch
- Product names and prices are placeholders. Verify supplier terms and prices.
- Payment is deliberately demo-only. No real money is collected and no top-up is delivered.
- Before accepting real orders, integrate a payment provider through its official merchant API and server-side verification. Never trust a screenshot or a browser success message as proof of payment.
- Use HTTPS, secure cookies, a persistent session store, CSRF protection, input validation, backups, monitoring, and proper privacy/terms/refund pages before public launch.
- Restrict admin access and change all default secrets. Do not publish `.env`.
- Game top-ups should only be fulfilled through authorized suppliers and in compliance with each game's rules.
- This starter is not affiliated with Garena, PUBG, or any game publisher.

## Admin
Set `ADMIN_EMAIL` and `ADMIN_PASSWORD` in `.env` before the first run. Admin APIs:
- `GET /api/admin/orders`
- `PATCH /api/admin/orders/:id` with JSON `{ "status": "processing" }`
- `POST /api/admin/products` with JSON `{ "name": "...", "description": "...", "price": 100 }`

Admin APIs require an authenticated admin session. The starter intentionally has no public admin registration route.
