# Looks Likes Garments — Billing + E‑commerce (Starter Kit)

This is a minimal full‑stack app (React + Tailwind + Node/Express + SQLite) for your brand **Looks Likes Garments**.  
It supports product catalog with photos, cart/checkout, order placement, and invoice/billing print.

## What’s included
- **Frontend (client)**: React + Vite + Tailwind. Pages for Products, Cart/Checkout, Orders (billing), and Admin.
- **Backend (server)**: Express + SQLite. Product CRUD, file uploads, order creation, and invoice HTML.
- **Uploads**: Product images saved to `server/uploads/` and served statically.

## Quick start
1) Install **Server** dependencies and run:
```bash
cd server
npm install
npm run dev
```
Server runs at **http://localhost:4000**

2) Install **Client** dependencies and run:
```bash
cd ../client
npm install
npm run dev
```
Client runs at **http://localhost:5173** (proxy to server is configured).

> First run will auto‑create the SQLite DB at `server/data.sqlite` with required tables.

## Admin login
This starter keeps admin open for speed (no password). You can restrict access later (JWT/Bcrypt).

## Production deploy
- You can deploy server on any Node host (Render, Railway, VPS) and client on Netlify/Vercel.  
- Update `VITE_API_URL` in `client/.env` to your server URL.

## Generate invoice
- After placing an order, go to **Orders** page → **View Invoice** → print or “Save as PDF”.

## Notes
- This is a clean starter you can extend with taxes/discounts, payments (Razorpay/UPI), SMS/WhatsApp, etc.
- For image uploads in Admin, JPG/PNG/JPEG under 5MB recommended.
