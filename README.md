<h1 align="center">Kitchen App</h1>
<p align="center">
  <b>Modern Kitchen & Restaurant Management</b><br/>
  Manage your kitchen, inventory, recipe book, and prep-lists with a modern reactive UI installable as a PWA.<br/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-active-00bcd4.svg" alt="Status: Active" />
  <img src="https://img.shields.io/badge/next.js-v15.0+-000000.svg" alt="Next.js 15+" />
  <img src="https://img.shields.io/badge/react-v19+-61DAFB.svg" alt="React 19" />
  <img src="https://img.shields.io/badge/prisma-ORM-2D3748.svg" alt="Prisma ORM" />
  <img src="https://img.shields.io/badge/postgresql-15+-4169E1.svg" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/docker-compose-2496ED.svg" alt="Docker Compose" />
  <img src="https://img.shields.io/badge/PWA-ready-5A0FC8.svg" alt="PWA Ready" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-orange.svg" alt="License: PolyForm Noncommercial 1.0.0" /></a>
  <a href="https://buymeacoffee.com/giosci1994u"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee" /></a>
</p>

<p align="center"><b>🌐 <a href="https://giosci1994.github.io/kitchen-app/">giosci1994.github.io/kitchen-app</a></b></p>

<p align="center">
  <img src="docs/social-preview.png" width="800" alt="Kitchen App — modern kitchen and restaurant management" />
</p>

---

## 📸 UI overview

> Dark theme, built for kitchen tablets, headless servers and responsive mobile screens.

<table align="center" style="border: none; text-align: center;">
  <tr>
    <td align="center" style="border: none; padding: 10px;">
      <img src="docs/Home.jpg" alt="Home" width="200" /><br>
      <sup>Dashboard</sup>
    </td>
    <td align="center" style="border: none; padding: 10px;">
      <img src="docs/Magazzino.jpg" alt="Magazzino" width="200" /><br>
      <sup>Inventory</sup>
    </td>
    <td align="center" style="border: none; padding: 10px;">
      <img src="docs/Ricettario.jpg" alt="Ricettario" width="200" /><br>
      <sup>Recipe book</sup>
    </td>
    <td align="center" style="border: none; padding: 10px;">
      <img src="docs/Menu.jpg" alt="Menu" width="200" /><br>
      <sup>Menus</sup>
    </td>
  </tr>
  <tr>
    <td align="center" style="border: none; padding: 10px;">
      <img src="docs/Prep_list.jpg" alt="Prep List" width="200" /><br>
      <sup>Prep-list</sup>
    </td>
    <td align="center" style="border: none; padding: 10px;">
      <img src="docs/Mis_en_place.jpg" alt="Mise en place" width="200" /><br>
      <sup>Mise en place</sup>
    </td>
    <td align="center" style="border: none; padding: 10px;">
      <img src="docs/Eventi.jpg" alt="Eventi" width="200" /><br>
      <sup>Events calendar</sup>
    </td>
    <td align="center" style="border: none; padding: 10px;">
      <img src="docs/Chat.jpg" alt="Chat" width="200" /><br>
      <sup>Brigade chat</sup>
    </td>
  </tr>
</table>

---

## ✨ Overview

**Kitchen App** is a lightweight, responsive web application designed to streamline the daily operations of professional kitchens and restaurants.
It provides a **real-time dashboard** for inventory management, a detailed digital recipe book with photos, prep-lists, mise en place task tracking, and an integrated staff chat system. Everything is packaged in a modern Progressive Web App (PWA) ready to be installed on any device.

No bloated enterprise software: just Docker, Next.js, Prisma, and PostgreSQL.

## 🚀 Main features

### Inventory & Stock
- Real-time stock overview.
- Mobile and tablet-optimized interface designed specifically for kitchen use, stripping away unnecessary clutter to focus on **Ingredient name, stock level, and units**.

### Recipe Book & Menus
- Comprehensive recipe cards with precise measurements and step-by-step procedures.
- Restaurant menu planning, including dedicated **Degustation Menus**.

### Prep-list & Mise en place
- Date-specific brigade task planning and service line organization.
- Instant visual progress of preparations (Task completion).

### Organization & Events
- Built-in calendar to manage banquets and special reservations.
- Internal chat for quick communication between front-of-house and the kitchen brigade.

### Progressive Web App (PWA)
- The app can be **natively installed** on iOS, Android, and Desktop.
- Full-screen, app-like experience without browser UI elements.

## 🧱 Architecture

- **Frontend / Backend** — Built with **Next.js 15 (App Router)** and React 19, leveraging optimized server-side rendering (SSR). The UI uses Vanilla CSS for maximum control and minimal footprint.
- **Database** — PostgreSQL managed via **Prisma ORM**.
- **Deployment** — Fully containerized using **Docker** and `docker-compose.yml`, ready to deploy with a single command.

## 📋 Requirements

- Docker Engine 20.10+ with Docker Compose.
- NodeJS (if running locally for development).

## 🛠️ Quickstart (Docker)

```bash
git clone https://github.com/giosci1994/kitchen-app.git
cd kitchen-app
docker compose up -d --build
```

To initialize the database with demo data:
```bash
docker compose exec app npx prisma migrate deploy
docker compose exec app node scripts/seed-demo.js
```

## ☕ Support

If Kitchen App is useful to you, you can buy me a coffee.

<a href="https://buymeacoffee.com/giosci1994u"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="45" alt="Buy Me a Coffee" /></a>

## 📄 License

Source-available under the [PolyForm Noncommercial License 1.0.0](LICENSE) — free for personal, educational, and noncommercial use. Commercial use requires a separate license from the author.

Required Notice: Copyright 2026 giosci1994 (https://github.com/giosci1994/kitchen-app)

---

<p align="center">
  Crafted with ❤️ by <a href="https://github.com/giosci1994">giosci1994</a>
</p>
