# Next.js E-commerce Application

A full-stack e-commerce application built with **Next.js (App Router)**, supporting **Stripe payments**, **secure digital product delivery**, and an **admin dashboard** for managing products, orders, and users.
The project emphasizes **server-side business logic**, **access control**, and **production-style routing**.

---

## Project overview

This application provides a complete purchase flow for digital products, including:

* Customer-facing product browsing and checkout
* Secure payment processing with Stripe
* Backend-verified digital downloads with expiring access
* Admin-only interfaces for managing products, orders, and users
* Database-backed persistence using Prisma

The codebase is structured to separate **customer**, **admin**, and **server-only** concerns clearly.

---

## Tech stack

* **Next.js** (App Router)
* **React**
* **TypeScript**
* **Prisma ORM**
* **Stripe**
* **Tailwind CSS**

---

## Application structure

```
src/
  app/
    (customerFacing)/        # Public product, checkout, and download routes
    admin/                   # Admin-only pages and actions
  actions/                   # Server actions for orders and business logic
  middleware.ts              # Request-level access handling
prisma/
  schema.prisma              # Database schema
  migrations/                # Schema migrations
```

---

## Key features

### Payments and orders

* Stripe checkout integration
* Server-side order creation and confirmation
* Purchase success handling via protected routes

### Secure digital downloads

* Download access verified on the backend
* Time-limited download links
* Protection against unauthorized or repeated access

### Admin functionality

* Product creation and editing
* Order management
* User management
* Server actions scoped to admin access

### Backend-first architecture

* Business logic handled via server actions and route handlers
* Minimal client-side mutation logic
* Middleware used for access enforcement

---

## Database layer

* Prisma used for relational data modeling
* Entities include users, products, orders, and download verification records
* Schema migrations used for controlled database evolution

---

## Running the project

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Open:

```
http://localhost:3000
```

---

## Design considerations

* Customer and admin routes are clearly separated
* Sensitive logic runs only on the server
* Downloads are protected by backend verification
* Data integrity enforced through schema design

---

## License

MIT

---

