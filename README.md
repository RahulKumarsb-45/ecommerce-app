# E-Commerce Full-Stack Application

Full-stack e-commerce platform featuring a customer storefront, an admin management dashboard, and a Node.js + Express REST API with MongoDB, Cloudinary media storage, and Stripe/Razorpay payment support.

**Backend Deployment:** [ecommerce-backend-ten-ashen.vercel.app](https://ecommerce-backend-ten-ashen.vercel.app)

---

## Technology Stack

- **Frontend & Admin:** React.js, Vite, CSS / Tailwind CSS
- **Backend:** Node.js, Express.js
- **Database & Media:** MongoDB, Cloudinary
- **Payments & Auth:** Stripe, Razorpay, JWT

---

## Installation & Running Locally

### 1. Backend (`backend/`)
```bash
cd backend
npm install
cp .env.example .env
npm start
```

### 2. Frontend (`frontend/`)
```bash
cd frontend
npm install
npm run dev
```

### 3. Admin Panel (`admin/`)
```bash
cd admin
npm install
npm run dev
```

---

## Folder Structure

```text
ecommerce-app/
├── admin/          # Admin inventory & order management UI
├── backend/        # Express API, MongoDB models, payment & auth routes
└── frontend/       # Customer storefront UI
```

---

## Author

**Rahul Kumar** — B.Tech CSE, IIIT Ranchi  
GitHub: [@RahulKumarsb-45](https://github.com/RahulKumarsb-45)
