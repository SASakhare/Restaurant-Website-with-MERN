# 🍽️ Restaurant-Website-with-MERN

A full-stack, production-ready restaurant ordering platform — built end-to-end with the MERN stack in TypeScript.

Browse restaurants and menus, add items to a cart, check out with real payments, and manage everything from a dedicated admin dashboard — all in one type-safe application.

![status](https://img.shields.io/badge/status-active-success)
![react](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=black)
![node](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white)
![mongodb](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![stripe](https://img.shields.io/badge/Payments-Stripe-635BFF?logo=stripe&logoColor=white)
![license](https://img.shields.io/badge/license-MIT-blue)

📸 *Add a screenshot or GIF of the app here — this is the first thing visitors see.*

## Table of Contents
- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Overview](#api-overview)
- [Security](#security)
- [How to Contribute](#how-to-contribute)
- [What's Next](#whats-next)
- [License](#license)
- [Author](#author)

## About

Restaurant-Website-with-MERN is a **full-stack MERN application** that covers the complete lifecycle of an online food-ordering platform — from the customer discovering a restaurant to the admin fulfilling the order.

It's built as a **client/server monorepo**: a React + TypeScript frontend for the customer and admin experiences, and a Node.js/Express + MongoDB backend exposing a secure REST API. The goal was to build something genuinely production-shaped — typed end-to-end, authenticated, payment-integrated, and cleanly structured — rather than a tutorial-style CRUD demo.

## Features

| | |
|---|---|
| 🔍 **Restaurant discovery** | Search and browse restaurants, view menus, and filter by availability |
| 🛒 **Cart & checkout** | Add/remove items, adjust quantities, and check out with a persisted cart |
| 💳 **Real payments** | Stripe integration with **webhook-based** async event handling for reliable order confirmation |
| 🔐 **Role-based access** | Separate authenticated flows for **customers** and **admins**, enforced via JWT |
| 🖼️ **Media storage** | Restaurant and menu images uploaded and served via **Cloudinary** |
| 📊 **Admin dashboard** | Manage restaurants, menus, and orders from a dedicated admin interface |
| 🗂️ **Order tracking** | Users can view past orders; admins can track and update order status |
| 🌗 **Type-safe throughout** | Shared conventions and validation (**Zod**) keep client and server contracts in sync |

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Zustand (state management) |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Auth | JWT (JSON Web Tokens) |
| Validation | Zod |
| Payments | Stripe (Checkout + Webhooks) |
| Media Storage | Cloudinary |
| Tooling | Git, npm |

## Architecture

The project is split into two independently deployable apps sharing one repository:

```
Restaurant-Website-with-MERN/
├── client/     # React + TypeScript frontend
└── server/     # Node.js + Express + MongoDB backend
```

- **State management (`Zustand`)** — small, focused stores for cart, auth/session, and admin data, avoiding prop-drilling without the overhead of a heavier state library.
- **Validation (`Zod`)** — request/response shapes are validated at the API boundary, catching malformed data before it reaches the database layer.
- **Payments** — checkout sessions are created server-side; order status is only confirmed after Stripe's webhook fires, not on client redirect — avoiding orders being marked "paid" before payment actually clears.
- **Media** — images are uploaded directly to Cloudinary rather than stored on the server, keeping the backend stateless and easy to scale/redeploy.

## Project Structure

```
client/
├── src/
│   ├── components/   # Reusable UI components
│   ├── pages/         # Route-level pages (search, menu, cart, checkout, admin views)
│   ├── store/         # Zustand stores (cart, auth, admin)
│   └── App.tsx
server/
├── src/
│   ├── controllers/   # Route handlers (users, restaurants, menus, orders)
│   ├── models/        # Mongoose schemas
│   ├── routes/        # Express route definitions
│   ├── middleware/    # Auth guards, validation, error handling
│   └── index.ts
```

## Getting Started

### Prerequisites
- Node.js 18+
- npm
- A MongoDB instance (local or Atlas)
- A Stripe account (test mode is fine)
- A Cloudinary account

### Clone and install

```bash
git clone https://github.com/SASakhare/Restaurant-Website-with-MERN.git
cd Restaurant-Website-with-MERN

# install server dependencies
cd server && npm install

# install client dependencies
cd ../client && npm install
```

### Run in development

```bash
# from /server
npm run dev

# from /client (in a separate terminal)
npm run dev
```

### Build for production

```bash
# client
npm run build

# server
npm run build && npm start
```

## Environment Variables

Create a `.env` file in `server/` (never commit this file):

```
PORT=5000
MONGO_URI=your-mongodb-connection-string
JWT_SECRET=your-jwt-secret
STRIPE_SECRET_KEY=your-stripe-secret-key
STRIPE_WEBHOOK_SECRET=your-stripe-webhook-signing-secret
CLOUDINARY_CLOUD_NAME=your-cloudinary-cloud-name
CLOUDINARY_API_KEY=your-cloudinary-api-key
CLOUDINARY_API_SECRET=your-cloudinary-api-secret
CLIENT_URL=http://localhost:5173
```

And in `client/`:

```
VITE_API_BASE_URL=http://localhost:5000
VITE_STRIPE_PUBLISHABLE_KEY=your-stripe-publishable-key
```

## API Overview

| Resource | Description |
|---|---|
| `/api/users` | Registration, login, profile |
| `/api/restaurants` | CRUD for restaurants (admin), search/browse (public) |
| `/api/menus` | CRUD for menu items scoped to a restaurant |
| `/api/orders` | Cart checkout, order creation, order history, status updates |
| `/api/payments/webhook` | Stripe webhook endpoint — confirms orders on successful payment |

All protected routes require a valid JWT sent via the `Authorization` header; admin-only routes additionally check the user's role.

## Security

- Passwords are hashed before storage — never stored or logged in plaintext.
- JWTs are used for stateless authentication; protected and admin routes are guarded by middleware.
- All incoming request bodies are validated with **Zod** before touching the database.
- Stripe webhook signatures are verified before any order is marked as paid, preventing spoofed payment confirmations.
- Environment secrets (DB URI, JWT secret, Stripe keys, Cloudinary credentials) are kept out of source control via `.env`.

## How to Contribute

This project is open to contributions:

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Make your changes, keeping commits focused and readable
4. Test locally (`npm run dev` in both `client/` and `server/`) before opening a PR
5. Open a pull request describing what changed and why

For anything larger than a small fix, please open an issue first to discuss the approach.

## What's Next

- [ ] Search filters (cuisine, price range, rating)
- [ ] Multi-restaurant cart handling
- [ ] Deployment CI/CD via GitHub Actions

## License

Released under the MIT License. You're free to use, modify, and distribute this project, provided the original license is included.

## Author

**Sejal Sakhare**

- GitHub: [@SASakhare](https://github.com/SASakhare)
- Repository: [Restaurant-Website-with-MERN](https://github.com/SASakhare/Restaurant-Website-with-MERN)

Questions, ideas, or bug reports are welcome via GitHub Issues.
