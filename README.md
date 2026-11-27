# Rahti Store — Multilingual E-Commerce & Rapid Order Routing Engine

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-React_18_Vite-000000?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Bundler-Vite_6-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Styling-Tailwind_CSS_v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/i18n-Arabic_RTL_%2F_French_%2F_English-22C55E?style=for-the-badge&logo=google-translate&logoColor=white" alt="i18n" />
  <img src="https://img.shields.io/badge/Routing-WhatsApp_Direct_%26_Sheets_API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp" />
</p>

---

## Executive Summary

**Rahti Store** is a lightweight, mobile-first e-commerce platform built for high conversion in emerging and regional markets (Algeria & North Africa). Powered by **React**, **Vite**, and **Tailwind CSS v4**, it implements native trilingual internationalization (**Arabic with full RTL support**, French, and English), route-level code splitting via `React.lazy`, and frictionless multi-channel order routing (direct WhatsApp business checkout + automated serverless Google Sheets integration).

The platform eliminates the heavy database overhead and transactional checkout friction of traditional monolithic platforms, reducing time-to-purchase to under 30 seconds on 3G/4G mobile connections.

---

## System Architecture

```mermaid
flowchart TD
    subgraph ClientLayer["📱 Responsive Client (React 18 & Vite)"]
        UI["Mobile-First UI (Tailwind CSS v4)"]
        I18nEngine["i18next Engine (Dynamic RTL / LTR Bi-Directional Switch)"]
        Router["React Router DOM (Code-Split Lazy Routes)"]
        Cart["Client-Side Order State"]
    end

    subgraph OrderRouting["⚡ Frictionless Conversion Pipeline"]
        WAFunnel["Direct WhatsApp Checkout (Pre-filled Localized Payload)"]
        ServerlessBridge["Google Apps Script / Webhook Endpoint"]
    end

    subgraph DataStorage["📊 Serverless Operations & CRM"]
        SheetsDB[("Google Sheets Operational CRM")]
        EmailDispatcher["Automated Dispatch Notifications"]
    end

    ClientLayer --> I18nEngine
    ClientLayer --> Cart
    Cart -->|"Click to Buy"| WAFunnel
    Cart -->|"Order Sync"| ServerlessBridge
    ServerlessBridge --> SheetsDB
    ServerlessBridge --> EmailDispatcher
```

---

## Key Technical Features

### 1. Trilingual i18n & Dynamic RTL Direction Engine
* **Bi-Directional Support:** Powered by `i18next` and `i18next-browser-languagedetector`. When switching between Arabic (`ar`) and Latin scripts (French `fr`, English `en`), the root DOM document automatically updates its `dir` attribute (`dir="rtl"` vs `dir="ltr"`), seamlessly mirroring layout flows and spacing.
* **Zero Layout Shift:** Flexbox and CSS Grid alignments are abstracted to avoid horizontal overflow during script switching.

### 2. High-Performance Bundle Optimization
* **Route Splitting:** Product detail views and heavier components are split using `React.lazy()` and wrapped in `Suspense` fallbacks, keeping the initial JavaScript bundle footprint minimal.
* **Tailwind CSS v4 Modern Engine:** Utilizing `@tailwindcss/vite` for lightning-fast incremental builds and atomic utility emission.

### 3. Frictionless WhatsApp Direct Checkout
* Formats user cart selections, variant choices, delivery coordinates, and pricing into a clean, pre-encoded WhatsApp direct payload (`api.whatsapp.com/send`), eliminating mandatory account creation hurdles that often cause drop-offs in local markets.

### 4. Serverless Google Sheets Operational CRM
* Seamlessly captures customer inquiries and order receipts into a central Google Sheets ledger via an asynchronous webhook bridge, notifying dispatch teams without requiring a dedicated SQL database instance.

---

## Project Structure

```text
rahti-store/
├── src/
│   ├── assets/                  # High-resolution optimized product imagery
│   ├── components/              # Modular UI components
│   │   ├── Navbar.jsx           # Responsive header with live language selector
│   │   ├── Hero.jsx             # High-conversion hero banner
│   │   ├── ProductCard.jsx      # Dynamic product cards & pricing
│   │   ├── ProductDetails.jsx   # Lazy-loaded product view with gallery
│   │   ├── AboutSection.jsx     # Brand values & delivery guarantees
│   │   └── Footer.jsx           # Contact bar, socials, and legal notices
│   ├── constants/               # Product catalog schemas, pricing, and variants
│   ├── locales/                 # Trilingual translation dictionaries (EN, FR, AR)
│   ├── i18n.js                  # Internationalization initialization & detectors
│   ├── App.jsx                  # Main router & layout root
│   └── main.jsx                 # Vite application mount
│
├── vite.config.js               # Vite + Tailwind v4 compiler configuration
└── package.json                 # Dependencies & scripts
```

---

## Quickstart & Local Setup

### Prerequisites
* **Node.js** >= 18.0.0
* **npm** >= 9.0.0

### 1. Installation
```bash
git clone https://github.com/Lpiks/rahti-store.git
cd rahti-store
npm install
```

### 2. Development Mode
```bash
npm run dev
# Launches local preview on http://localhost:5173
```

### 3. Production Build
```bash
npm run build
# Outputs optimized static distribution to /dist
```

---

## Author & Engineering Credits

Architected and developed by **Abdelhadi Hammaz** ([@Lpiks](https://github.com/Lpiks))  
*Senior Full-Stack & Systems Engineer • Co-founder, Stepping Stones Agency*

Distributed under the **MIT License**.
