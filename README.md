# med_equip_exchange
CompSci316 Project
GitHub: https://github.com/e410bery/med_equip_exchange

# Zhong Zhao
MS2: Designed page-by-page visuals for "Home", "Log In", "Register", "Profile and Organization Settings", "Browse Equipment / Search Results", "Equipment Listing Detail", "Seller Profile", "Shopping Cart", and "Checkout".

MS3: Implemented the products browsing page and a SQL-backed API supporting keyword search, combined filters, price sorting, and pagination. Users can view equipment specifications, maintenance history, and certifications, and add items to their cart after logging in. The page uses shared website styling and connects to the homepage and cart through common navigation.

MS4: Implemented equipment review creation, editing, and deletion, expanded item details to display specifications and records, and added public seller profiles with seller reviews. Added selection and side-by-side comparison for 2–4 items. Consolidated equipment search under /api/items while preserving existing filters and validation.

# Ella Fortenbery
Designed page-by-page visuals for "Order Confirmation", "My Orders", "Order Details", "Write / Edit Review", "Seller Dashboard", "My Listings", "Create / Edit Listing", "Maintenance and Certification Management", "Seller Orders / Fulfillment".

- Built the Register page (duplicate-email and email-format checks), the
  Profile page (view and edit, change password), Add Funds, and the
  Previous Orders page.
- Built account deletion (password confirmed, past orders kept).
- Built the rentals UI: availability and pricing on the item page, the
  booking flow, and the My Rentals page.

Also implemented all backend logic to support these functions.

# Colin Zeng
- Implemented equipment search and browsing, including keyword search
  across equipment names and descriptions and filtering by category,
  manufacturer, condition, and location.
- Created seed.sql to populate the database with synthetic data
  (users, sellers, equipment listings, categories, manufacturers, etc.)
  for development and testing.
- Expanded the database schema by adding tables/attributes to support
  additional features.
- Built the Shopping Cart, Checkout / Order Confirmation, and Order Details
  pages, and the sellers' Maintenance and Certification Management page.

# Ben Goihman
- Set up the team's hosted PostgreSQL database on Neon and shared access
  with the team (credentials kept out of the repository).
- Created the database schema by adding tables/attributes to support
  basic features (user, items, etc.).
- Built the Seller Dashboard: restock listings, fulfill one item or a whole
  order, see customers and reviews received, and an alert banner for
  expired or expiring certifications.
- Built the Create / Edit Listing page and listing removal. Listing the
  same item in the same condition twice is rejected.
- Built the Sales Analytics page (revenue by month, best sellers,
  inventory turnover).
- Expanded seed.sql to 52 users, 228 listings, and 150 orders over the
  past year, with reviews, maintenance records, certifications, and rentals.
- Shared styling and consistent navigation across pages, indexes for the
  common lookups, and fixes for concurrent cart edits and duplicate listings.

# Running locally
```
source .venv/bin/activate
pip install -r requirements.txt


Only use the following commands if resetting your database:
python run_sql.py db/create.sql
python run_sql.py db/seed.sql


python app.py
```
Run `python app.py` from the project root (not `docs/`), then open http://127.0.0.1:5000/.
Flask serves the pages in `docs/` at `/docs/...` as well as the API, so no second server is needed.
`.env` needs `DATABASE_URL` and `SECRET_KEY` (see `.env.example`).
`db/create.sql` drops and rebuilds every table, and `db/seed.sql` wipes and reloads
the sample data, so both reset the shared database for the whole team.
Every seeded user's password is `password123` (e.g. `alice@example.com`, `dukeclinic@example.com`).

# API
Account deletion: authenticated `DELETE /api/me` with JSON
`{"password": "your-current-password"}` returns `{"ok": true}` and clears the
session. It deletes the user's open cart and authored reviews in one transaction.
Missing passwords return 400; incorrect passwords return 403. Accounts with no
remaining dependencies are permanently deleted. Otherwise their ID is retained
as "Deleted User" to preserve order, listing, rental, and received review links.
Personal information and balance are cleared, login is disabled, existing sessions
are invalidated, and listings are deactivated. The original email can be reused.
No schema migration is required; an empty password hash marks anonymous accounts.

All routes return JSON. Logging in sets a session cookie, so requests that need
a user (marked 🔒) must send cookies (`fetch(url, {credentials: "include"})`).
Request bodies can be JSON or form data. Errors look like `{"error": "..."}`.
Money is returned as strings like `"189.99"`; dates as `"2026-11-03"`.

| Feature | Route |
|---|---|
| B1 accounts | `POST /api/register` `{email, password, full_name, address, organization?}` · `POST /api/login` `{email, password}` · `POST /api/logout` · 🔒 `GET /api/me` · 🔒 `PATCH /api/me` `{full_name?, email?, address?, organization?}` · 🔒 `DELETE /api/me` `{password}` · 🔒 `POST /api/me/password` `{current_password, new_password}` · 🔒 `POST /api/me/balance` `{amount}` |
| B2 browse | `GET /api/items?q=&category_id=&manufacturer_id=&seller_id=&condition=&location=&min_price=&max_price=&in_stock=1&rentable=1&certified=1&sort=name\|price_asc\|price_desc\|newest\|rating&page=&per_page=` · `GET /api/filters` (dropdown options) |
| B3 detail | `GET /api/items/<id>` (specs, seller, avg rating, reviews, maintenance, certifications, related) · `GET /api/sellers/<id>` |
| B4 listings | 🔒 `GET /api/seller/listings` · 🔒 `POST /api/seller/listings` · 🔒 `PATCH /api/seller/listings/<id>` · 🔒 `DELETE /api/seller/listings/<id>` |
| B5 cart | 🔒 `GET /api/cart` · 🔒 `POST /api/cart/items` `{item_id, quantity}` · 🔒 `PATCH /api/cart/items/<item_id>` `{quantity}` · 🔒 `DELETE /api/cart/items/<item_id>` · 🔒 `POST /api/checkout` |
| B6 reviews | 🔒 `PUT`/`DELETE /api/items/<id>/review` `{rating, comment}` · 🔒 `PUT`/`DELETE /api/sellers/<id>/review` |
| B7 orders | 🔒 `GET /api/orders` · 🔒 `GET /api/orders/<id>` · 🔒 `GET /api/seller/orders?status=pending\|fulfilled\|all` · 🔒 `POST /api/seller/line-items/<id>/fulfill` |
| B8 records | 🔒 `GET /api/seller/listings/<id>/records` · 🔒 `POST /api/seller/listings/<id>/maintenance` `{performed_on, description, performed_by?, next_due?}` · 🔒 `POST /api/seller/listings/<id>/certifications` `{name, issuer, issued_on, expires_on}` · 🔒 `PUT`/`DELETE /api/seller/maintenance/<id>` and `/api/seller/certifications/<id>` |
| X1 rentals | `GET /api/items/<id>/availability?start_date=&end_date=` · 🔒 `POST /api/items/<id>/rentals` `{start_date, end_date}` · 🔒 `GET /api/rentals` · 🔒 `GET /api/seller/rentals` |
| X2 alerts | 🔒 `GET /api/seller/alerts` · 🔒 `GET /api/seller/dashboard` |
| X3 compare | `GET /api/compare?ids=1,2,3` (2–4 items) |
| X4 analytics | 🔒 `GET /api/seller/analytics?months=12` (monthly sales, top items, turnover) |
| Pages | Cart `/docs/cart.html` · Checkout `/docs/checkout.html` (redirects to the order page on success) · Order details `/docs/order.html?id=<order_id>` (add `&placed=1` for the confirmation banner) · Maintenance & certifications `/docs/records.html?item_id=<listing_id>` |
| Seller tools | 🔒 `GET /api/seller/customers` · 🔒 `GET /api/seller/reviews` · 🔒 `POST /api/seller/orders/<order_id>/fulfill` · 🔒 `POST /api/seller/listings/<id>/restock` `{amount}` (page: `/docs/seller.html`) |
