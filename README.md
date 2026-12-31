<div align="center">

<img src="public/logo.png" alt="Attar Luxe Perfume Store Logo" width="110" />

# 🧴 Attar Luxe — Luxury Perfume E-Commerce & Admin CMS (Next.js 16 · Prisma · PostgreSQL)

[![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Prisma 6](https://img.shields.io/badge/Prisma-6%20%2B%20PostgreSQL-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

**Full-stack luxury perfumery storefront and custom Admin CMS built with Next.js 16 App Router, TypeScript, Prisma, PostgreSQL, NextAuth, Framer Motion, Leaflet Maps, and a built-in IMAP/SMTP Unified Inbox.**

<p>
  <a href="#-key-features">Features</a>
  &nbsp;·&nbsp;
  <a href="#-tech-stack">Tech Stack</a>
  &nbsp;·&nbsp;
  <a href="#-local-setup">Local Setup</a>
  &nbsp;·&nbsp;
  <a href="#-admin-cms-routes">Admin CMS</a>
  &nbsp;·&nbsp;
  <a href="#-deployment-vercel--postgresql">Deployment</a>
</p>

</div>

---

## ✨ Key Features

### 🛍️ Luxury Customer Storefront
- **Dynamic Catalog & Collections:** Homepage, full shop with category/collection filtering, sorting, pagination, and interactive fragrance detail pages.
- **Multi-Variant Inventory:** Independent pricing and real-time stock tracking per bottle size (e.g., `50 ml`, `100 ml`).
- **Seamless Cart & Checkout:** Animated cart drawer (Framer Motion), full cart page, home delivery (configurable fee, defaulting to `7 TND`) or in-store pickup with **Leaflet** store map, transactional PostgreSQL order creation, automatic stock deduction, and order confirmation emails.
- **Tunisian Dinar (`TND`) Pricing & Dark/Light Mode** (`next-themes`).

### 🛡️ Full-Featured Admin CMS
- **Concealed Protected Entry:** Unlock `/admin/login?access=YOUR_ADMIN_ACCESS_KEY` with bcrypt-hashed passwords, HTTP-only NextAuth sessions, Zod validation, CSP headers, and rate limiting.
- **Products, Categories & Collections CRUD:** Upload product images (`jpeg`/`png`/`webp` up to 4 MB) and videos (`mp4`/`webm` up to 30 MB) with type & size validation.
- **Order & E-Commerce Management:** Live status filtering, order details (`/admin/orders/[id]`), analytics dashboard (`/admin/analytics`), and real-time notifications (`/admin/notifications`).
- **Built-In Unified Email Inbox (`/admin/inbox`):** Integrated **IMAP (`imapflow` + `mailparser`)** and **SMTP (`nodemailer`)** client so store owners can read and reply to customer emails directly from the admin panel.
- **Dynamic CMS Pages & Navigation Builder:** Create custom `[slug]` pages and reorder, rename, or toggle public navbar links from `/admin/menu`.

---

## 🧰 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework & UI** | Next.js 16 (App Router), React 19, TypeScript 5.9, Tailwind CSS, Framer Motion, Lucide Icons, `next-themes` |
| **Database & ORM** | PostgreSQL, Prisma 6 (`User`, `Category`, `Product`, `ProductVariant`, `Page`, `Order`, `OrderItem`) |
| **Auth & Security** | NextAuth.js v4, `bcryptjs`, Zod v4 schema validation, CSP headers, upload validation, rate limiting |
| **Email & Maps** | Nodemailer (SMTP notifications), `imapflow` + `mailparser` (Unified Inbox), Leaflet + `react-leaflet` |

---

## 🚀 Local Setup

### Prerequisites
- **Node.js >= 20.0.0**
- **PostgreSQL** database (local or hosted via Neon / Supabase / Railway)

### Installation Steps

```bash
# 1. Clone the repository & install dependencies
git clone https://github.com/Mohamed-Moslem-Allouch/Parfume.git
cd Parfume
npm install

# 2. Configure environment variables
cp .env.example .env    # PowerShell: Copy-Item .env.example .env
```

Edit `.env` with your PostgreSQL `DATABASE_URL`, NextAuth secret, `ADMIN_ACCESS_KEY`, seed credentials (`ADMIN_EMAIL`, `ADMIN_PASSWORD`), and optional SMTP/IMAP settings:

```env
DATABASE_URL="postgresql://postgres:password@localhost:5432/attar_luxe?schema=public"
ADMIN_EMAIL="admin@example.com"
ADMIN_PASSWORD="ChangeMe123!"
SMTP_HOST="smtp.example.com"
SMTP_PORT="587"
SMTP_USER="smtp-user"
SMTP_PASSWORD="smtp-password"
SMTP_FROM="Attar Luxe <orders@example.com>"
ADMIN_NOTIFY_EMAIL="owner@example.com"
```

```bash
# 3. Generate Prisma Client, apply migrations & seed sample perfumes + admin account
npm run prisma:generate
npm run prisma:migrate -- --name init
npm run seed

# 4. Launch development server
npm run dev
```

Open **[http://localhost:3000](http://localhost:3000)**.

---

## 🔐 Admin CMS Routes

> The admin link is intentionally hidden from the public storefront. Visit `/admin/login?access=YOUR_ADMIN_ACCESS_KEY` once to unlock login for your browser session.

| Route | Function |
| :--- | :--- |
| `/admin` | Executive dashboard & KPI overview |
| `/admin/products` | Product CRUD, variants (`50ml`/`100ml`), image & video uploads |
| `/admin/categories` & `/admin/collections` | Fragrance taxonomy & curated collections |
| `/admin/orders` | Order lifecycle management & status filtering |
| `/admin/inbox` | Unified IMAP/SMTP customer email inbox |
| `/admin/pages` & `/admin/menu` | Custom CMS pages & storefront navigation builder |
| `/admin/analytics` & `/admin/notifications` | Sales insights & store alerts |

---

## ☁️ Deployment (Vercel + PostgreSQL)

1. Push your repository and import into **Vercel**.
2. Add all `.env` variables in Vercel Project Settings and connect a managed PostgreSQL database (**Neon**, **Supabase**, or **Railway**).
3. Run production migrations and initial seed:
   ```bash
   npx prisma migrate deploy
   npm run seed
   ```
> **Note on File Uploads:** Local uploads write to `public/uploads` / `storage/uploads`. For serverless platforms like Vercel with ephemeral filesystems, point the upload handler to **Cloudinary**, **AWS S3**, or **Cloudflare R2** in production.

---

## 📜 Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Next.js development server |
| `npm run build` | Generate Prisma Client & build production bundle |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint across `.ts` / `.tsx` files |
| `npm run seed` | Seed initial admin user, categories & sample fragrances |
| `npm run prisma:studio` | Open Prisma Studio database GUI |

---

## 👤 Author

Developed by [**Mohamed Moslem Allouch**](https://github.com/Mohamed-Moslem-Allouch).
