# Food Delivery Application

Full-stack food delivery platform with three apps:
1. Customer frontend (React + Vite)
2. Admin dashboard (React + Vite)
3. Backend API (Node.js + Express + MongoDB)

This project supports user login/register, cart management, Stripe checkout, cash on delivery, and admin order/food management.

## Current Repository Structure

```text
food__delivery-main/
  backend/
  frontend/
  admin/
  README.md
```

## Tech Stack

- Frontend/Admin: React 18, Vite, React Router, Axios, React Toastify
- Backend: Node.js, Express, Mongoose, JWT, Bcrypt, Multer, Stripe
- Database: MongoDB

## Features

- User authentication using JWT
- Food list and category browsing
- Cart add/remove with persistence
- Place order with Stripe or cash on delivery
- View user order history
- Admin food CRUD and order status updates

## Prerequisites

- Node.js 18+
- npm 9+
- MongoDB instance (Atlas or local)
- Stripe account (for online payments)

## Installation

From project root:

```bash
cd backend
npm install

cd ../frontend
npm install

cd ../admin
npm install
```

## Backend Environment

Create file: backend/.env

```env
PORT=4000
JWT_SECRET=replace_with_secure_secret
STRIPE_SECRET_KEY=replace_with_stripe_secret
MONGODB_URI=replace_with_mongodb_connection_string
```

Important:
1. In the current code, database connection and frontend Stripe callback URL are hardcoded in backend files. If you want clean environment-based configuration, update:
   - backend/config/db.js
   - backend/controllers/orderController.js
2. Keep secrets out of source control.

## Run Locally

Start backend:

```bash
cd backend
npm run server
```

Start customer frontend (new terminal):

```bash
cd frontend
npm run dev
```

Start admin panel (new terminal):

```bash
cd admin
npm run dev
```

Typical local URLs:
- Backend: http://localhost:4000
- Frontend: http://localhost:5173
- Admin: http://localhost:5174 (or next available Vite port)

## API Routes

User:
- POST /api/user/register
- POST /api/user/login

Food:
- GET /api/food/list
- POST /api/food/add
- POST /api/food/remove

Cart:
- POST /api/cart/add
- POST /api/cart/remove
- POST /api/cart/get

Orders:
- POST /api/order/place
- POST /api/order/placecod
- POST /api/order/userorders
- GET /api/order/list
- POST /api/order/status
- POST /api/order/verify

Static uploads:
- GET /images/:filename

## Notes for Local Development

In frontend source, API base URL is currently set to a deployed backend URL in frontend/src/context/StoreContext.jsx. If you run backend locally, switch it to your local API URL.

## Build

Frontend build:

```bash
cd frontend
npm run build
```

Admin build:

```bash
cd admin
npm run build
```

## License

ISC

