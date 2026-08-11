# 🌾 AgriLink – Farmer-to-Buyer Marketplace

AgriLink is a full-stack MERN (MongoDB, Express.js, React, Node.js) web application designed to connect agricultural producers (farmers) directly with buyers (retailers, wholesalers, and consumers). By bypassing intermediaries, AgriLink delivers price transparency, direct market access, and real-time transaction analytics.

---

## 📁 Repository Structure

```
agrilink/
├── client/              # React frontend (Vite + Tailwind CSS)
│   ├── src/
│   │   ├── assets/      # Static icons, graphics
│   │   ├── components/  # Navbar, Footer, ProductCard, Modals, Charts
│   │   ├── pages/       # HomePage, FarmerDashboard, BuyerDashboard, OrdersPage, Auth
│   │   ├── context/     # AuthContext (JWT + User role state)
│   │   ├── services/    # Centralized Axios API instances
│   │   ├── App.jsx      # React Router configuration
│   │   ├── main.jsx     # Entry point
│   │   └── index.css    # Custom CSS & Tailwind styles
│   ├── package.json
│   ├── vite.config.js
│   └── .env.example
└── server/               # Node.js + Express backend API
    ├── config/           # MongoDB (db.js) & Cloudinary (cloudinary.js)
    ├── models/           # User.js, Product.js, Order.js
    ├── routes/           # authRoutes, productRoutes, orderRoutes, analyticsRoutes
    ├── controllers/      # authController, productController, orderController, analyticsController
    ├── middleware/       # auth.js (JWT verify), roleCheck.js, upload.js
    ├── seed.js           # Database population script
    ├── server.js         # Express app server entry point
    ├── package.json
    └── .env.example
```

---

## ⚡ Core Features

1. **Role-Based Authentication**: Secure JWT auth with password hashing via `bcryptjs`. Signup options for **Farmer** vs **Buyer** (retailer, wholesaler, consumer).
2. **Role-Restricted Middleware**: Restricts route actions (`farmer` only for product CUD & status updates, `buyer` only for placing orders).
3. **Product Listing Management**: Farmers can publish, edit, and delete produce listings (vegetables, fruits, grains, pulses, dairy, spices) with image uploads to Cloudinary via Multer.
4. **Marketplace Catalog**: Buyers can browse, search, and filter produce by category, price range, and origin location.
5. **Direct Purchasing**: Buyers can place orders with quantity selection, stock validation, and delivery address configuration.
6. **Marketplace Analytics**: Farmer dashboard displays total sales revenue, order counts, status breakdowns, top-selling produce, and interactive sales trend charts.

---

## 🚀 Quick Start Guide

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+ recommended)
- [MongoDB](https://www.mongodb.com/) (running locally on port 27017 or a MongoDB Atlas URI)

---

### 1. Setup & Run Server

```bash
# Navigate to server directory
cd server

# Install Node dependencies
npm install

# (Optional) Seed demo data into MongoDB
npm run seed

# Start development server (Port 5000)
npm run dev
```

*The server will run at:* `http://localhost:5000`

#### Server Environment Variables (`server/.env`)
```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/agrilink
JWT_SECRET=agrilink_super_secret_jwt_key_2026
CLIENT_URL=http://localhost:5173

# Cloudinary (Optional - fallback images will be used if omitted)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

---

### 2. Setup & Run Client

```bash
# Open a new terminal and navigate to client directory
cd client

# Install dependencies
npm install

# Start Vite React development server (Port 5173)
npm run dev
```

*The frontend application will run at:* `http://localhost:5173`

---

## 🔑 Demo Login Credentials

You can use the built-in quick demo buttons on the Login page or log in with these pre-seeded accounts:

| Role | Email | Password | Features |
|---|---|---|---|
| **Farmer** | `farmer@agrilink.com` | `password123` | Product CUD, Sales Analytics, Order Fulfillment |
| **Farmer #2** | `farmer2@agrilink.com` | `password123` | Orchard produce management & analytics |
| **Buyer (Retailer)** | `buyer@agrilink.com` | `password123` | Direct ordering, catalog filtering, order tracking |
| **Buyer (Wholesaler)** | `wholesaler@agrilink.com` | `password123` | Bulk crop purchasing |

---

## 🛠️ API Endpoint Summary

### Auth Routes (`/api/auth`)
- `POST /api/auth/register` - Create new user account (Farmer or Buyer)
- `POST /api/auth/login` - Authenticate user & receive JWT token
- `GET /api/auth/me` - Get current authenticated user profile

### Product Routes (`/api/products`)
- `GET /api/products` - Public catalog with category, price, search, and location filters
- `GET /api/products/farmer` - Get listings created by logged-in farmer
- `GET /api/products/:id` - Get single product details
- `POST /api/products` - Create new listing (Farmer only, with image upload)
- `PUT /api/products/:id` - Update existing listing (Farmer owner only)
- `DELETE /api/products/:id` - Delete listing (Farmer owner only)

### Order Routes (`/api/orders`)
- `POST /api/orders` - Place direct order (Buyer only)
- `GET /api/orders/buyer` - Get order history for logged-in buyer
- `GET /api/orders/farmer` - Get incoming orders for logged-in farmer
- `PUT /api/orders/:id/status` - Update order status (Farmer only)

### Analytics Routes (`/api/analytics`)
- `GET /api/analytics/farmer` - Aggregate sales revenue, order counts, and top products (Farmer only)

---

## 📄 License
MIT License. Created for AgriLink Digital Agriculture Solutions.
