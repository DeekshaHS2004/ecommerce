# MERN E‑commerce (Demo)

A minimal, complete MERN e‑commerce starter: products, auth (JWT), orders, admin CRUD, cart UI.

## Quick start

1. **Clone & install**

```bash
# server
cd server
cp .env.example .env
npm install
npm run seed   # seed DB with admin + sample products
npm run dev    # starts API on http://localhost:5000
```

In another terminal:

```bash
# client
cd client
npm install
# point frontend to API (optional; defaults to http://localhost:5000):
# echo "VITE_API_URL=http://localhost:5000" > .env
npm run dev    # opens http://localhost:5173
```

2. **Login**
- Admin: `admin@example.com` / `admin123`  
- Regular: `user@example.com` / `user1234`

3. **What’s included**
- Express + MongoDB + JWT auth
- Products list/search, product details
- Cart (client-side) + demo checkout
- Orders API (create, list user orders, list all for admin)
- Admin product CRUD
- Seed script & sample images

> This is a demo (no real payments). Build on top for inventory, payments (Stripe), and more.

## Environment

`server/.env`

```
MONGODB_URI=mongodb://localhost:27017/mern_ecommerce
JWT_SECRET=change-me
PORT=5000
CLIENT_ORIGIN=http://localhost:5173
```

## License
MIT
