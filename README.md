# TECHVANTA — Full-Stack Electronics E-Commerce Platform

> **"Upgrade Your Digital Lifestyle."**

TECHVANTA is a complete, production-structured electronics e-commerce marketplace featuring a modern responsive frontend (HTML5, Tailwind CSS, Vanilla JS, Fetch API) backed by a real Node.js + Express REST API and persistent relational SQLite database (`better-sqlite3`).

---

## Key Features

- **Brand Identity & UI/UX**: Original geometric `T` SVG logo, Deep Navy (`#101828`), Electric Blue (`#2563EB`), Cyan (`#22D3EE`), Light & Dark Mode persisted via user preference, sticky navigation with 10-category mega menu, live search suggestions, skeleton loaders, toast notifications, and responsive mobile drawer.
- **Complete Marketplace**:
  - 10 product categories (Smartphones, Laptops, Gaming Accessories, Headphones, Smartwatches, Cameras, Computer Accessories, Speakers, Tablets, Smart Home Devices).
  - 20 realistic seeded electronics products across 8 flagship brands with specs, highlights, warranties, discounts, and reviews.
  - Multi-filter catalog (search, category, brand, price range, minimum rating, stock, deals, sorting, pagination).
  - Side-by-side **Comparison Studio** (up to 4 devices).
  - Recently viewed & related products.
- **Real Backend Auth & Persistence**:
  - Customer registration, login, logout, profile management, address book, password change, forgot/reset password workflow (SHA-256 hashed single-use tokens).
  - SQLite-backed persistent HTTP-only sessions (`tv.sid`) — survives restarts.
  - SQLite-backed shopping cart (with guest-to-customer merge on login!), coupons (`TECH10`, `VANTA50`, `WELCOME15`), stock checks, and wishlist.
- **Transactional Checkout & Invoices**:
  - Atomic SQLite transactions decrement stock & increment coupon usage safely.
  - Supports **Cash on Delivery (COD)** and optional **Razorpay Online Payment** with official server-side HMAC signature verification.
  - Printable/saveable HTML Tax Invoices & live Order Status Tracking timeline (`Pending → Confirmed → Processing → Shipped → Out for Delivery → Delivered / Cancelled`).
- **Separate Admin Dashboard (`/pages/admin-login.html`)**:
  - Isolated `admins` table & session key.
  - Initial credentials come exclusively from `.env` (`scripts/init-admin.js`).
  - Forces initial password change on first login (`must_change_password = 1`).
  - Full CRUD for products (with secure Multer image uploads & magic-byte checks), categories, brands, orders, customers, reviews, promotional banners, coupons, blogs, and newsletter subscribers.
- **Technology Blog**: 3 full original SEO-structured articles with Article JSON-LD schema, related articles, internal links, and social sharing.
- **Security**: `bcrypt` (cost 12), parameterized SQL queries, Helmet CSP headers, CSRF synchronizer tokens (`X-CSRF-Token`), Express Rate Limit, magic-byte image validation, role-based access control.
- **SEO**: Meta tags, Open Graph/Twitter Cards, Organization/Product/Article JSON-LD schemas, dynamic `/sitemap.xml` and `/robots.txt`.

---

## Project Structure

```text
TECHVANTA/
├── frontend/
│   ├── assets/
│   │   ├── css/styles.css
│   │   ├── js/ (api.js, components.js, admin.js)
│   │   └── images/ (logo.svg, hero-banner.jpg, products/, categories/, blogs/)
│   ├── pages/ (admin-login.html, admin.html, forgot-password.html, reset-password.html, order-confirmation.html)
│   ├── index.html, products.html, product-details.html
│   ├── cart.html, checkout.html, wishlist.html, compare.html
│   ├── login.html, register.html, profile.html, orders.html
│   └── blogs.html, blog-details.html
├── backend/
│   ├── config/ (env.js, db.js, sessionStore.js, constants.js)
│   ├── middleware/ (auth.js, csrf.js, rateLimit.js, upload.js, errorHandler.js)
│   ├── models/ (productModel.js)
│   ├── routes/ (auth, products, cart, wishlist, user, orders, blogs, public, admin)
│   ├── services/ (cartService.js, orderService.js, paymentService.js, invoiceService.js)
│   ├── database/ (schema.sql, techvanta.sqlite)
│   ├── uploads/ (products/, banners/, blogs/)
│   ├── scripts/ (init-db.js, seed.js, init-admin.js, generate-assets.js, verify-e2e.js)
│   ├── app.js
│   └── server.js
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

---

## Quick Start (Local Development)

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure environment variables:**
   Copy `.env.example` to `.env` and update `SESSION_SECRET`, `ADMIN_EMAIL`, and `ADMIN_INITIAL_PASSWORD`:
   ```bash
   cp .env.example .env
   ```

3. **Initialize database, seed catalog, and create initial admin:**
   ```bash
   npm run setup
   ```
   *(This runs `init-db.js`, `seed.js`, and `init-admin.js`.)*

4. **Start the server:**
   ```bash
   npm start
   ```
   - Storefront: `http://localhost:3000`
   - Admin Console: `http://localhost:3000/pages/admin-login.html`

5. **Run end-to-end verification tests:**
   ```bash
   npm run test:e2e
   ```

---

## Demo Accounts & Coupons

- **Demo Customer (seeded):** `elena.demo@techvanta.local` / `Password123!`
- **Admin Account:** Initialized from `ADMIN_EMAIL` and `ADMIN_INITIAL_PASSWORD` in your `.env`. You **must** change this password on first sign-in.
- **Active Coupons:**
  - `TECH10` — 10% off orders above \$200
  - `VANTA50` — \$50 off orders above \$500
  - `WELCOME15` — 15% off orders above \$100

---

## Production Deployment

1. Use a host with **persistent disk storage** (e.g., Railway volume, Render persistent disk, Fly.io volume, DigitalOcean Droplet / VPS with PM2 + Nginx). **Do NOT deploy SQLite on ephemeral/serverless filesystems.**
2. Mount a persistent volume (for example `/data`) and configure:
   ```env
   NODE_ENV=production
   APP_URL=https://your-domain.com
   SESSION_SECRET=<64-char random hex>
   COOKIE_SECURE=true
   TRUST_PROXY=true
   DB_PATH=/data/techvanta.sqlite
   UPLOAD_DIR=/data/uploads
   ```
3. Run `npm run setup` once against the persistent volume before launching `npm start`.
4. To enable verified online payments, set:
   ```env
   PAYMENT_PROVIDER=razorpay
   RAZORPAY_KEY_ID=your_key_id
   RAZORPAY_KEY_SECRET=your_key_secret
   ```
   Online payments are verified strictly server-side using HMAC-SHA256 signatures.
5. Schedule automated backups of `/data/techvanta.sqlite` and `/data/uploads`.
