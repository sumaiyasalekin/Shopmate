# 🛍️ ShopMate Commerce — Interactive UI Prototype

**Single-Retailer E-commerce Platform Concept with ChatterMate.ai Integration**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-CDN-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

ShopMate Commerce is a **self-contained, single-file interactive HTML prototype** showcasing a three-tier e-commerce platform architecture—combining a **Storefront**, a **Customer Portal**, an **Admin Portal**, and an **Architecture/Specs View** powered by **ChatterMate.ai** assistant workflows.

> [!NOTE]
> **Prototype Scope:** This repository contains a front-end UI prototype (`index.html`). Backend services (FastAPI, PostgreSQL 16 + `pgvector`, ChatterMate.ai API gateway) and payments are **simulated in the browser** for interactive demonstration and layout review.

---

## 📑 Table of Contents

- [✨ Overview & Views](#-overview--views)
- [🧱 Tech Stack](#-tech-stack)
- [📂 Project Structure](#-project-structure)
- [🚀 Getting Started](#-getting-started)
- [🎨 Design System](#-design-system)
- [⚠️ Current Limitations](#️-current-limitations)
- [📄 License](#-license)

---

## ✨ Overview & Views

Switch seamlessly between four simulated views from the sticky top navigation bar:

1. 🛒 **1. Storefront (`shop.example.com`)**
   - Hero section featuring simulated vector search input (`pgvector` concept) and category filters (*All*, *Electronics*, *Clothing & Apparel*, *Accessories & Gear*, *Home & Kitchen*).
   - Product sorting (*Featured*, *Price: Low to High*, *Price: High to Low*) and interactive shopping cart drawer/badge.
   - Quick-launch trigger for the **AI Shopping Assistant**.

2. 👤 **2. Customer Portal (`account.example.com`)**
   - Customer profile summary (`usr_7f9a8b12`) with key metrics (Total Orders, Active RMAs, Support Tickets).
   - Live order tracking card (`SM-100245`) with a 5-stage **Shipment Lifecycle Stepper** (*Confirmed → Processing → In Transit → Out for Delivery → Delivered*).
   - Return/RMA initiation trigger and **Support Assistant** shortcut.

3. 🛠️ **3. Admin Portal (`admin.example.com`)**
   - Operations & Control Center header with role badge (`Super Admin Role`).
   - Executive KPI summary cards and an **AI Ops Copilot** action trigger.

4. 📄 **PDF Specs & Arch (`18 Modules`)**
   - Architectural overview and system specification reference view.

---

## 🧱 Tech Stack

| Component | Implementation |
| :--- | :--- |
| **Markup** | Semantic HTML5 (`index.html`) |
| **Styling** | Tailwind CSS (via Play CDN) + custom glassmorphism CSS & keyframe animations |
| **Typography** | Google Fonts (`Plus Jakarta Sans`, `Outfit`, `JetBrains Mono`) |
| **Interactivity** | Vanilla JavaScript (portal tab switching, catalog filtering/sorting, cart & modal triggers) |

---

## 📂 Project Structure

```text
shopmate-commerce-prototype/
├─ index.html       # Complete single-file prototype (HTML, Tailwind config, CSS, JS)
└─ README.md        # Project documentation
