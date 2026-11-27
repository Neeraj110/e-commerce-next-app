# 🛍️ Modern E-Commerce Store

A full-stack e-commerce platform built with **Next.js 16**, **React 19**, **TypeScript**, and **MongoDB**. Features server-rendered product discovery, NextAuth authentication, Razorpay & Cash-on-Delivery checkout with transactional inventory management, Redis caching & rate limiting, and an AI shopping assistant powered by **Gemini** and **Pinecone**.

---

## 🚀 Tech Stack

### Frontend
- **Next.js 16 (App Router + Turbopack)** — Server Components (ISR), dynamic `robots.ts` & `sitemap.ts`
- **React 19** — UI rendering
- **Tailwind CSS v4 & ShadCN UI** — Styling & accessible UI primitives
- **Redux Toolkit & RTK Query** — Client state & API caching
- **React Hook Form + Zod** — Form & schema validation
- **Lucide Icons & Sonner** — Icons and toast notifications

### Backend & Infrastructure
- **Next.js Route Handlers** — Serverless API endpoints
- **MongoDB + Mongoose** — Database with compound/text indexes & atomic transactions
- **NextAuth.js (JWT)** — Credentials, Google, and GitHub OAuth
- **Cloudinary** — Product image storage and parallel asset cleanup
- **Razorpay + Webhooks** — Online payments (HMAC-verified) & Cash on Delivery (COD)
- **Redis (`ioredis`)** — Non-blocking `UNLINK` cache invalidation & sliding-window rate limiting
- **Pinecone + Google Gemini (`@google/genai`)** — Semantic product search & AI chatbot

---

## 📂 Project Structure

```text
├── src/
│   ├── app/
│   │   ├── (auth)/              # /login, /register, /forgot-password
│   │   ├── (dashboard)/         # /admin, /admin-auth, /checkout, /orders, /product, /profile
│   │   ├── api/                 # Serverless API route handlers
│   │   │   ├── admin/           # Admin analytics, dashboard, products, orders, reviews, users, index-products
│   │   │   ├── auth/            # NextAuth [...nextauth], register, reset-password
│   │   │   ├── cart/            # Cart CRUD
│   │   │   ├── chatbot/         # AI assistant (Pinecone + Gemini)
│   │   │   ├── orders/          # User order creation & history
│   │   │   ├── payments/        # Razorpay create, verify, webhook, & COD endpoints
│   │   │   ├── products/        # Product listing, detail, categories, latest, reviews
│   │   │   └── user/            # Profile & addresses
│   │   ├── chatbot/             # AI chatbot page
│   │   ├── homepage/            # Server-rendered landing page (ISR)
│   │   ├── layout.tsx           # Root layout
│   │   ├── page.tsx             # Root entry (delegates to homepage RSC)
│   │   ├── robots.ts            # Dynamic robots.txt
│   │   └── sitemap.ts           # Dynamic XML sitemap (static + MongoDB products)
│   ├── components/              # Reusable UI & ShadCN primitives
│   ├── config/                  # connectDb, cloudinary, pinecone
│   ├── lib/                     # authOption, cache, redis, rateLimiter, validations, utils
│   ├── models/                  # Mongoose models (User, Product, Order, Cart, Review)
│   ├── redux/                   # Store, slices, and RTK Query APIs
│   ├── utils/                   # adminAuth, embeddings, formatting, theme, SessionProvider
│   └── proxy.ts                 # NextAuth route protection middleware
├── public/                      # Static assets
├── next.config.ts               # Next.js configuration
├── tsconfig.json                # TypeScript configuration
└── package.json                 # Dependencies & scripts
```

---

## ⚙️ Key Features

### 🧑‍💻 Customer Features
- **Authentication:** Email/password registration & login, Google & GitHub OAuth, password reset.
- **Product Discovery:** Server-rendered homepage (ISR), category/price/text filtering, product detail pages, and customer reviews.
- **Shopping Cart & Checkout:** Persistent MongoDB cart with Redis caching, stock validation, and shipping address management.
- **Payments:**
  - **Razorpay:** Server-side order creation with pre-payment stock check, transactional verification (`/api/payments/verify`), and a server-to-server `payment.captured` / `payment.failed` webhook (`/api/payments/webhook`).
  - **Cash on Delivery (COD):** Order creation and admin delivery verification.
- **AI Shopping Assistant:** Semantic vector search via Pinecone + natural-language responses via Gemini (`gemini-2.0-flash`), protected by Redis sliding-window rate limiting.

### 🧑‍💼 Admin Features
- Role-protected `/admin` dashboard & `/api/admin/*` endpoints.
- Product CRUD with parallel Cloudinary image uploads/deletions and Pinecone vector sync.
- Order status & tracking management, low-stock alerts, review moderation, and revenue/order analytics.

### 🔒 Security & Performance
- **Stateless JWT Auth:** `jwt` callback queries MongoDB only on initial OAuth sign-in, not on every request.
- **Zod Validation & Mass-Assignment Protection:** Central schemas in `src/lib/validations.ts` and explicit field whitelisting on order and user updates.
- **Atomic Stock Deduction:** Mongoose `withTransaction()` ensures stock and order status update together on payment.
- **Redis Rate Limiting:** Sliding-window limiter (`src/lib/rateLimiter.ts`) on `/api/chatbot` and `/api/auth/register`.
- **SEO:** Dynamic `/robots.txt` and `/sitemap.xml` via `src/app/robots.ts` and `src/app/sitemap.ts`.

---

## 🔧 Environment Variables

Create a `.env` or `.env.local` file in the project root:

```env
# Database
MONGODB_URI=<your_mongodb_connection_string>

# Authentication
NEXTAUTH_SECRET=<your_nextauth_secret>
NEXTAUTH_URL=http://localhost:3000
GOOGLE_CLIENT_ID=<your_google_client_id>
GOOGLE_CLIENT_SECRET=<your_google_client_secret>
GITHUB_CLIENT_ID=<your_github_client_id>
GITHUB_CLIENT_SECRET=<your_github_client_secret>

# Cloudinary
CLOUDINARY_CLOUD_NAME=<your_cloud_name>
CLOUDINARY_API_KEY=<your_api_key>
CLOUDINARY_API_SECRET=<your_api_secret>

# Razorpay
NEXT_PUBLIC_RAZORPAY_KEY_ID=<your_razorpay_key_id>
RAZORPAY_KEY_ID=<your_razorpay_key_id>
RAZORPAY_SECRET=<your_razorpay_key_secret>
RAZORPAY_WEBHOOK_SECRET=<your_razorpay_webhook_secret>

# Redis
REDIS_URL=<your_redis_connection_url>

# AI (Pinecone & Gemini)
PINECONE_API_KEY=<your_pinecone_api_key>
GEMINI_API_KEY=<your_gemini_api_key>

# Optional: Canonical URL for robots.txt & sitemap.xml
NEXT_PUBLIC_SITE_URL=https://e-commerce-next-app-peach.vercel.app
```

> **Razorpay Webhook Setup:** In your Razorpay Dashboard → **Webhooks**, set the URL to `https://<your-domain>/api/payments/webhook`, enable `payment.captured` (and optionally `payment.failed`), and match `RAZORPAY_WEBHOOK_SECRET`.

---

## 🛠️ Installation & Running Locally

```bash
# 1. Install dependencies
npm install

# 2. Run development server (Turbopack)
npm run dev

# 3. Type-check, build, and start production server
npx tsc --noEmit
npm run build
npm start
```

Open `http://localhost:3000` in your browser.

---

## 👨‍💻 Author

**Neeraj Gaur**  
- 📧 Email: neerajgaur8448@gmail.com
- 🌍 [LinkedIn](https://www.linkedin.com/in/neerajgaur12)
- 💼 [Portfolio](https://www.neerajgaur.me)

---

⭐ If you find this project helpful, consider giving it a star!
