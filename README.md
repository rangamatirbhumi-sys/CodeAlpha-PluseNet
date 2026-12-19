# AlphaMart — Full-Stack E-Commerce Store (CodeAlpha Task)

A complete e-commerce web application built with **HTML, CSS, JavaScript** on the frontend and **Express.js (Node.js) + SQLite** on the backend.

## Features
- **Product Listings**: Search, category filtering, and sorting (`Featured`, `Price: Low to High`, `Price: High to Low`, `Top Rated`).
- **Product Details Page**: High-resolution studio photos, ratings, full descriptions, specification table, live stock indicator, and quantity selector.
- **Shopping Cart Drawer**: Persistent cart with quantity controls, item removal, free-shipping progress (`₹2,999+`), 18% GST calculation, and live totals.
- **User Registration & Login**: Passwords hashed with Node `crypto.scryptSync` + per-user random salt and HMAC-SHA256 signed session tokens.
- **Order Processing & History**: Transactional checkout that verifies live database stock, recalculates totals server-side, deducts inventory, generates an order code (`AM-...`), and stores order history in SQLite.

## Quick Start (Local)
```bash
npm install
npm start
```
Open `http://localhost:3000` in your browser. On first launch, `server.js` automatically creates `ecommerce.db` from `schema.sql`, seeds 6 products, and adds a demo shopper account:

- **Email:** `demo@alphamart.in`
- **Password:** `Demo@1234`

## Environment Variables (Optional)
Copy `.env.example` to `.env` (or pass environment variables directly):
- `PORT` (default: `3000`)
- `JWT_SECRET` (set a persistent random string in production so tokens survive server restarts)
- `DB_PATH` (default: `./ecommerce.db`)

## API Endpoints
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Public | Server health check |
| `GET` | `/api/products` | Public | List products (`?category=`, `?search=`, `?sort=`) |
| `GET` | `/api/products/:id` | Public | Get single product details |
| `POST` | `/api/auth/register` | Public | Register a new user account |
| `POST` | `/api/auth/login` | Public | Sign in and receive a bearer token |
| `GET` | `/api/auth/me` | Required | Get authenticated user profile |
| `POST` | `/api/orders` | Required | Place order (server-side total + stock check) |
| `GET` | `/api/orders` | Required | Fetch signed-in user's order history |

## Project Structure
```text
codealpha_ecommerce/
├── package.json
├── .env.example
├── schema.sql
├── server.js
├── README.md
└── public/
    ├── index.html
    ├── styles.css
    ├── app.js
    └── images/
```
