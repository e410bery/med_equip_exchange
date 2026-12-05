MedEquip Exchange - CompSci 316 Open Project, Final Submission

Team: Zhong Zhao, Ella Fortenbery, Colin Zeng, Ben Goihman
GitHub: https://github.com/e410bery/med_equip_exchange
Demo video: https://drive.google.com/file/d/1ex1oqz0OiLTS6X03nh_9xI8Wxya4HBR7/view?usp=sharing


What each of us built, and where to find it
-------------------------------------------
All endpoints live in routes/ and all pages in docs/ (each page has a
matching script in docs/js/). Every page uses the shared helpers in
docs/js/api.js and the shared styles in docs/css/style.css. Colin wrote
most of the backend routes; each section below lists the routes behind
that person's pages, plus the backend changes they made themselves.

Zhong Zhao - Browsing, item details, reviews, seller profiles, comparison
  - Equipment browsing with keyword search, filters (category,
    manufacturer, condition, location, price, in stock, current
    certification), sorting, and pagination. Merged the two search
    endpoints into one (GET /api/items).
  - Item detail page with specifications, maintenance history,
    certifications, reviews, and related listings.
  - Write / edit / delete an equipment review, only for buyers who
    purchased the item.
  - Public seller profile with the seller's listings and seller reviews,
    and the seller review form.
  - Select 2-4 items while browsing and compare them side by side.
  Endpoints: routes/catalog.py
    GET    /api/items                   (items)
    GET    /api/items/<id>              (item_detail)
    GET    /api/sellers/<id>            (seller_profile)
    GET    /api/compare?ids=            (compare)
    GET    /api/filters                 (filters)
  Frontend: docs/products.html, docs/js/products.js, docs/css/products.css,
            docs/item.html, docs/js/item.js, docs/js/reviews.js,
            docs/seller_profile.html, docs/js/seller_profile.js,
            docs/compare.html, docs/js/compare.js

Ella Fortenbery - Accounts, profile, funds, order history, rentals
  - Register page with duplicate-email and email-format checks.
  - View and edit the profile (rejects an email that is already taken),
    change password (checks the current one), add funds.
  - Past orders list linked to each order's details.
  - Delete account (password confirmed, past orders kept).
  - Rentals: check availability for a date range, book a rental (rejects
    dates that are already booked), and a My Rentals page.
  - Also implemented all backend logic to support these functions.
  Endpoints: routes/auth.py, routes/rentals.py, routes/shop.py
    POST   /api/register, POST /api/login, POST /api/logout
    GET    /api/me, PATCH /api/me, DELETE /api/me
    POST   /api/me/password             (change_password)
    POST   /api/me/balance              (add_funds)
    GET    /api/orders                  (my_orders)
    GET    /api/items/<id>/availability (availability)
    POST   /api/items/<id>/rentals      (rent)
    GET    /api/rentals                 (my_rentals)
  Frontend: docs/register.html, docs/js/register.js, docs/login.html,
            docs/js/login.js, docs/user.html, docs/js/user.js,
            docs/add_funds.html, docs/js/add_funds.js, docs/orders.html,
            docs/js/orders.js, docs/rentals.html, docs/js/rentals.js,
            rental section of docs/js/item.js

Colin Zeng - Schema, API, cart, checkout, order details, records
  - Expanded the schema (db/create.sql) for reviews, maintenance records,
    certifications, and rentals, and built most of the Flask API.
  - Shopping cart: change quantities, remove items, and see stock and
    balance warnings before checkout.
  - Checkout and order confirmation. Checkout is all-or-nothing and
    explains why it is blocked (stock problems or low balance).
  - Order details: each item's price paid and fulfillment status.
  - Maintenance and certification management for sellers, with alerts
    for expired or expiring certifications and overdue maintenance.
  Endpoints: routes/shop.py, routes/reviews.py, routes/seller.py
    GET    /api/cart, POST /api/cart/items
    PATCH  /api/cart/items/<item_id>, DELETE /api/cart/items/<item_id>
    POST   /api/checkout                (checkout)
    GET    /api/orders/<order_id>       (order_detail)
    PUT    /api/items/<id>/review, DELETE /api/items/<id>/review
    PUT    /api/sellers/<id>/review, DELETE /api/sellers/<id>/review
    GET    /api/seller/listings/<id>/records
    POST   /api/seller/listings/<id>/maintenance
    POST   /api/seller/listings/<id>/certifications
    PUT    /api/seller/maintenance/<id>, /api/seller/certifications/<id>
    DELETE /api/seller/maintenance/<id>, /api/seller/certifications/<id>
    GET    /api/seller/alerts           (alerts)
    GET    /api/seller/rentals          (rentals_of_my_items)
  Frontend: docs/cart.html, docs/js/cart.js, docs/checkout.html,
            docs/js/checkout.js, docs/order.html, docs/js/order.js,
            docs/records.html, docs/js/records.js

Ben Goihman - Database setup, seller dashboard, listings, analytics, seed data
  - Set up the shared Neon PostgreSQL database and the first schema.
  - Seller dashboard: restock listings, fulfill one item or a whole
    order, see customers and reviews, and an alert banner for expired
    or expiring certifications.
  - Create / edit / remove listings. Listing the same item in the same
    condition twice is rejected (restock the existing listing instead).
  - Sales analytics: revenue by month, best sellers, inventory turnover.
  - Seed data: 52 users, 228 listings, 150 orders over the past year,
    reviews, maintenance records, certifications, and rentals
    (db/seed.sql).
  - Shared styling pass, consistent navigation, and indexes for the
    common lookups.
  Endpoints: routes/seller_tools.py (Ben), routes/seller.py (Colin; Ben
  added the duplicate-listing check, a unique index in db/create.sql)
    GET    /api/seller/listings, POST /api/seller/listings
    PATCH  /api/seller/listings/<id>, DELETE /api/seller/listings/<id>
    GET    /api/seller/orders           (incoming_orders)
    POST   /api/seller/line-items/<id>/fulfill
    POST   /api/seller/orders/<order_id>/fulfill
    POST   /api/seller/listings/<id>/restock
    GET    /api/seller/customers, GET /api/seller/reviews
    GET    /api/seller/dashboard        (dashboard)
    GET    /api/seller/analytics?months= (analytics)
  Frontend: docs/seller.html, docs/js/seller.js, docs/listing.html,
            docs/js/listing.js, docs/analytics.html, docs/js/analytics.js,
            docs/index.html, docs/css/style.css


Running locally
---------------
  pip install -r requirements.txt
  python app.py      (run from the project root, not docs/)
  Then open http://127.0.0.1:5000/ - Flask serves both the API and the pages.
  .env needs DATABASE_URL and SECRET_KEY (see .env.example).
  To reset a database: python run_sql.py db/create.sql
                       python run_sql.py db/seed.sql
  Sample logins (password123 for all):
    labsupply@example.com  (seller with alerts and orders to fulfill)
    alice@example.com      (buyer with past orders, can write reviews)
    marcus.lee@example.com (buyer with too little balance for their cart)
