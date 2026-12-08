# 🛍️ ShopMate Commerce

**Single-Retailer E-commerce Platform — Storefront · Customer Portal · Admin Portal**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)

ShopMate Commerce is a three-tier e-commerce solution blueprint and interactive prototype: a public storefront, a logged-in customer portal, and a company/admin operations portal, all sharing one server-side AI assistant for product discovery, support, and operations copilot tasks.

> [!WARNING]
> **Placeholder names & domains.** This repo uses "ShopMate" and `example.com` as placeholders. Replace both before deploying. Payments, promotions, and tax are **out of scope for v1** — payment status is simulated for workflow testing.

---

## 📑 Table of Contents

- [✨ Features](#-features)
- [🧱 Tech Stack](#-tech-stack)
- [📂 Project Structure](#-project-structure)
- [🗄️ Database](#️-database)
- [🤖 AI Integration](#-ai-integration)
- [🚀 Getting Started](#-getting-started)
- [🧪 Testing](#-testing)
- [📦 Deployment](#-deployment)
- [🗺️ Roadmap](#️-roadmap-12-week-delivery-plan)
- [⛔ Out of Scope (v1)](#-out-of-scope-v1)
- [📄 License](#-license)

---

## ✨ Features

- 🛒 **Storefront** — Category browsing, search, product detail, cart, checkout without payment, guest order tracking, CMS pages
- 👤 **Customer Portal** — Order history & tracking, returns/RMA wizard, wishlist, address book, reviews, support tickets
- 🛠️ **Admin Portal** — Catalog & inventory management, order/shipment operations, returns processing, customer 360 view, reports, AI usage dashboard
- 🤖 **AI Assistant (shared, server-side)** — Product discovery on the storefront, support agent in the customer portal, ops copilot in the admin portal — all grounded in real catalog/order data, never exposed to the browser
- 📦 **Inventory & Fulfillment** — Multi-warehouse stock, reservations, movement ledger, simulated carriers & tracking
- 🔐 **RBAC & Security** — Role-based permissions, MFA for staff, audit logging, rate limiting

---

## 🧱 Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Storefront** | Astro (SSR, Cloudflare adapter) + React islands, TypeScript, Tailwind CSS |
| **Customer / Admin Portals** | React + Vite (SPA), TanStack Router/Query, React Hook Form, Zod |
| **UI Kit** | shadcn/ui (Radix), lucide-react, TanStack Table, Recharts |
| **API** | FastAPI, Pydantic v2, SQLAlchemy 2.0 (async), asyncpg, Alembic |
| **Background Jobs** | ARQ (Redis-based) + APScheduler |
| **Database** | PostgreSQL 16 + `pgvector`, `pg_trgm`, `citext`, `pgcrypto` |
| **Cache / Queues** | Redis 7 (or Valkey) |
| **Object Storage** | Cloudflare R2 |
| **AI** | ChatterMate.ai API (server-side only, shared key) |
| **Hosting** | Cloudflare Pages (frontends) + Docker on Coolify / AWS / Azure (API) |

---

## 📂 Project Structure

```text
shopmate/
├─ apps/
│  ├─ storefront/         # Astro + React islands → Cloudflare Pages
│  ├─ customer-portal/    # Vite + React SPA → Cloudflare Pages
│  └─ admin-portal/       # Vite + React SPA → Cloudflare Pages
├─ packages/
│  ├─ ui/                 # shadcn/ui components & Tailwind preset
│  ├─ api-client/         # Generated from OpenAPI
│  ├─ config/             # Shared eslint/tsconfig/tailwind config
│  └─ ai-chat/            # Shared <AssistantPanel/> used by all 3 portals
├─ services/
│  └─ api/                # FastAPI backend
│     ├─ app/
│     │  ├─ core/         # settings, security, logging, deps
│     │  ├─ db/           # session, base, mixins
│     │  ├─ models/       # SQLAlchemy models
│     │  ├─ schemas/      # Pydantic DTOs
│     │  ├─ repositories/
│     │  ├─ services/     # orders.py, inventory.py, returns.py, shipping.py
│     │  ├─ ai/           # chattermate_client.py, gateway.py, prompts/
│     │  ├─ routers/      # store/, account/, admin/, auth/, ai/
│     │  └─ workers/      # arq tasks: notify, embed, tracking_sim, reports
│     ├─ alembic/
│     ├─ seed/            # factories + seed_all.py
│     └─ tests/
├─ infra/
│  ├─ docker-compose.dev.yml
│  ├─ docker-compose.prod.yml
│  └─ terraform/
└─ .github/workflows/
