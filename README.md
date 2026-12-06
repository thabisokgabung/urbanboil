# Urban Boil — D2C E-Commerce & Online Ordering Platform

**A direct-to-consumer (D2C) e-commerce storefront built for Urban Boil, a virtual seafood boil restaurant and ghost kitchen.**

🔗 **Live Site:** [urbanboil.co.za](https://urbanboil.co.za) 

![Urban Boil Storefront Preview](https://raw.githubusercontent.com/thabisokgabung/urban-boil/main/assets/screenshot.png)
*(Update `urban-boil` in the URL above to match your exact repository name)*

---

## Overview

Urban Boil required a high-converting, resilient digital storefront engineered specifically for a ghost kitchen and virtual restaurant model—where the website serves as the primary sales engine rather than a static brochure. The architecture combines custom WooCommerce checkout funnels, South African payment gateway integration, edge-level Cloudflare security and DNS management, and native AI-assisted content workflows.

## Key Features

- **D2C E-Commerce & Custom Checkout Funnels:** Powered by **WooCommerce** and **CartFlows** to create friction-free ordering flows, customized seafood boil variations, and conversion-focused checkout pages that minimize cart abandonment during peak mealtime traffic.
- **Local South African Payment Processing:** Integrated **WooCommerce Payfast Gateway** for seamless, secure local checkout via Instant EFT, credit/debit cards, and mobile wallets.
- **Edge Security & Performance Optimization:** Layered behind **Cloudflare** (full DNS/nameserver management, DDoS mitigation, WAF, and edge CDN) paired with **WP Super Cache** for sub-second mobile page loads.
- **AI-Enhanced Content & Operations:** Configured with the official **WordPress AI** client and **AI Provider for Google** (Gemini integration) to streamline product copy, menu updates, and operational content workflows.
- **Modular Frontend & Custom Code:** Built on Gutenberg with **Spectra** for lightweight responsive layouts, using **WPCode Lite** for clean custom tracking scripts and functional snippets without theme bloat.
- **Disaster Recovery & Migration Readiness:** Automated off-site backups via **UpdraftPlus** alongside **Duplicator** for zero-downtime staging and environment cloning.

## Tech Stack & Infrastructure Architecture

| Layer | Technology / Plugin | Purpose |
| :--- | :--- | :--- |
| **DNS, CDN & Edge Security** | Cloudflare (Full Nameserver Setup) | Edge caching, DDoS protection, WAF, and SSL/TLS termination |
| **CMS & Core** | WordPress (Gutenberg) | Content management and storefront foundation |
| **E-Commerce & Funnels** | WooCommerce, CartFlows | Menu catalog, custom boil variations, and conversion checkout flows |
| **Payments** | WooCommerce Payfast Gateway | South African payment processing (Cards, Instant EFT, local wallets) |
| **Frontend & Custom Code** | Spectra, WPCode Lite | Lightweight block layouts, custom PHP/JS snippets, and tracking pixels |
| **Caching & Speed** | WP Super Cache | Static HTML page caching for high-concurrency mealtime traffic |
| **AI Integration** | WordPress AI, AI Provider for Google | Native Gemini integration for AI-assisted content and workflows |
| **Backups & Migration** | UpdraftPlus, Duplicator | Scheduled automated backups and full-site packaging/migration |
