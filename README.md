# Cloudflare Temp Email - Ahmari Edition 🚀

[![Deploy Status](https://img.shields.io/badge/Deploy-Cloudflare-orange?style=flat-square&logo=cloudflare)](https://dash.cloudflare.com)
[![Frontend](https://img.shields.io/badge/Frontend-Vue3-green?style=flat-square&logo=vue.js)](https://8f57a6d0.ahmari-temp-mail.pages.dev)
[![Worker](https://img.shields.io/badge/Backend-Workers-blue?style=flat-square&logo=cloudflareworkers)](https://cloudflare_temp_email.ahmari-mail.workers.dev)

A fully serverless temporary email service running 100% on Cloudflare's edge. Private, fast, and free.

---

## 🌟 Features

- **📨 Instant Email**: Receive emails instantly via WebSocket/polling.
- **🔐 Secure**: Credential-based login, admin panel, and 100% private data (stored in your D1 database).
- **⚡ Super Fast**: Powered by Cloudflare Workers and Rust WASM parser.
- **🤖 Smart**: AI-ready architecture for extracting verification codes (optional).
- **📱 Responsive**: Mobile-friendly UI (Vue 3 + Vite).

---

## 🔗 Deployed Links

| Component | URL |
|-----------|-----|
| **Frontend** | [ahmari-temp-mail.pages.dev](https://8f57a6d0.ahmari-temp-mail.pages.dev) |
| **API** | [ahmari-mail.workers.dev](https://cloudflare_temp_email.ahmari-mail.workers.dev) |
| **Admin Panel** | [/admin](https://8f57a6d0.ahmari-temp-mail.pages.dev/admin) |

> **Email Address**: `*@mail.ahmari.my.id`

---

## 🛠️ Tech Stack

- **Frontend**: Vue 3, Vite, Naive UI
- **Backend**: Cloudflare Workers (TypeScript)
- **Database**: Cloudflare D1 (SQLite)
- **Email Parser**: Rust WASM (`mail-parser-wasm`)
- **Email Routing**: Cloudflare Email Routing

---

## 📖 Documentation

Detailed documentation is available in the `docs/` directory:

- [Architecture](docs/architecture.md) - System design and components.
- [Changelog](docs/CHANGELOG.md) - Version history and changes.
- [Roadmap](docs/ROADMAP.md) - Future plans and features.

---

## 🚀 Deployment

This project is deployed using `wrangler`.

### Architecture Overview

```mermaid
graph LR
    Email[Incoming Email] -->|Email Routing| Worker
    Worker -->|Store| D1[(D1 Database)]
    User[User/Browser] -->|Frontend| Pages
    Pages -->|API Call| Worker
    Worker -->|Query| D1
```

### Manual Deployment

```bash
# Backend
cd worker
wrangler deploy

# Frontend
cd frontend
npm run build
wrangler pages deploy dist
```

---

## ⚖️ License
MIT License. Based on [dreamhunter2333/cloudflare_temp_email](https://github.com/dreamhunter2333/cloudflare_temp_email).
