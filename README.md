<div align="center">

<img src="./screenshots/minova-logo.png" alt="Minova Marketing Hub Logo" width="110" />

# Minova Marketing Hub — Enterprise Agency, CRM & Growth Platform

**منظومة مينوفا المتكاملة للتسويق الذكي، المبيعات، المالية، وإدارة مشاريع العملاء**

[![Minova Enterprise](https://img.shields.io/badge/Powered%20by-Minova%20Enterprise-7C5CFF?style=flat-square)](https://minovaenterprise.com/)
[![Bilingual](https://img.shields.io/badge/UI-Arabic%20RTL%20%7C%20English%20LTR-3B82F6?style=flat-square)](#)
[![Architecture](https://img.shields.io/badge/Stack-React%2019%20%7C%20Node.js%20%7C%20SQL%20Server%20%7C%20Docker-10B981?style=flat-square)](#)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-01205350397-25D366?style=flat-square&logo=whatsapp&logoColor=white)](https://wa.me/201205350397)

> Official Public Showcase & Documentation by **[Minova Enterprise](https://minovaenterprise.com/)**.  
> مستودع التعريف الرسمي ومميزات منظومة **Minova Marketing Hub** باللغتين العربية والإنجليزية.

</div>

---

## Visual Showcase | صور حية من المنصة وبوابة العملاء

| Platform Landing & Value Overview | Complete Marketing & CRM Toolkit |
| :---: | :---: |
| <img src="./screenshots/landing-hero.png" alt="Minova Landing Hero" width="100%" /> | <img src="./screenshots/landing-features.png" alt="Minova System Features" width="100%" /> |

### Executive Client Project Portal (`/portal/<client-slug>`)

| Desktop Portfolio View (EN) | Mobile Arabic RTL Hero | Mobile EN Deliverables Scope |
| :---: | :---: | :---: |
| <img src="./screenshots/portal-desktop-en.png" alt="Client Portal Desktop EN" width="100%" /> | <img src="./screenshots/portal-mobile-ar.png" alt="Client Portal Mobile AR" width="260" /> | <img src="./screenshots/portal-mobile-en.png" alt="Client Portal Mobile EN" width="260" /> |

<div align="center">
  <img src="./screenshots/analytics-3d.jpg" alt="Minova Analytics & Growth Suite" width="760" />
</div>

---

## Complete Feature Catalog | جميع مميزات المنصة بالتفصيل

### 1. Multi-Channel Outreach & AI Content | محركات التواصل والمحتوى الذكي
- **3-Slot WhatsApp Engine:** Connect up to 3 WhatsApp sessions with automatic round-robin load balancing, smart human-like delays, personalized `{NAME}` / `{COMPANY}` Spintax variables, group & contact extraction, drip follow-up sequences, blacklist safety, and scheduled broadcasts.
- **Gemini AI Auto-Publisher & Auto-Reply:** Generate multiple viral social post variations using AI, schedule campaigns across Facebook, Instagram, LinkedIn, TikTok, and YouTube via visual calendar, and automate keyword-triggered comment replies & private Auto-DMs.
- **Email & Telegram Broadcasts:** Responsive HTML email sequences over custom SMTP with open/click tracking, plus interactive broadcasts to Telegram channels and groups.
- **Visual AI Sales Funnels:** Drag-and-drop pipeline stages, funnel cloning, and webhook automation.

### 2. B2B Lead Scraper & Smart Call Center | جلب العملاء والكول سنتر
- **Google Maps & Social Lead Scraper:** Extract targeted businesses, phone numbers, star ratings, addresses, and websites by keyword and location with automatic deduplication and Excel/CSV export.
- **Smart Call Center & Lead Distribution:** Fair Round-Robin or manual lead assignment for agents, call session logs, disposition tracking, follow-up alerts, and a **Live AI Objection Handler** offering real-time closing scripts.
- **Team Tasks, OKR Strategic Plans & KPI Leaderboard:** Manage internal teams/sub-teams, track weekly/monthly/yearly business OKRs, auto-calculate sales commissions, and trigger celebratory chimes when deals close.

### 3. Finance CRM, Domains, Subscriptions & Google Calendar | المالية والدومينات والاشتراكات
- **Financial Ledger, Installments & Loyalty Points:** Record sales, service costs, net profit, customer balances/debts, scheduled installment calendars, monthly analytics, customer loyalty cashback points, and auto-generated WhatsApp payment receipts.
- **Automated Domains, Hosting & Subscriptions Sync:** Add **Domain**, **Hosting**, **Both** (unified or separated), and/or a **Subscription** (`ChatGPT Plus`, `Canva Pro`, AI tools — **Monthly** or **Yearly** with custom duration) directly while creating a sale in Financials — automatically calculating renewal alerts (**1 month** before Domain/Hosting/Yearly expiry; **2 days** before Monthly subscription end), generating `.ics` live calendar feeds, triggering **two-step Google Calendar synchronization**, and sending automatic WhatsApp alerts (`01002072461`).

### 4. Client Documentation Hub & Branded Portal | ملفات العملاء وبوابة المتابعة التفاعلية
- **Client Documentation Hub (`ملفات العملاء 📋`):** Auto-generates a project profile directly from Finance deals or curated bilingual presets (**Full Website Package** with Domain, Cloud Hosting & SSL, Bilingual AR+EN, SEO, GEO for AI engines, Full-Year Support; **E-Commerce Store**; **Marketing Package**).
- **Custom Client Name Links (`/portal/<client-name>`):** Human-friendly portal URLs generated from each client's English name (with automatic uniqueness checks and instant WhatsApp link sharing).
- **Executive Portfolio Experience:**
  - Deep **Obsidian & Aurora** hero card featuring a glowing orbital telemetry progress gauge (`%`), **4-stage delivery timeline** (`Blueprint → Engineering → Polish & QA → Live Launch`), horizontal **Delivered Milestones Spotlight**, and collapsible categorized scope sections with search.
  - Flexible deliverable statuses: **Completed (`خلصت`)**, **In Progress (`شغالين فيها`)**, **Ongoing Full Year (`مستمرة طول السنة`)**, **Ongoing Until Date (`مستمرة حتى تاريخ`)** with validity countdown bars, and **Planned (`في الخطة`)**.
  - Revision tracker, linked domain/hosting expiry cards, bilingual **Arabic (RTL) / English (LTR)** instant toggle (translating categories & preset templates automatically), **Dark / Light** mode, and floating **WhatsApp (`01205350397`) + `minovaenterprise.com`** quick dock.

### 5. Security, Multi-Tenancy & PWA | الأمان وتعدد المؤسسات
- **Multi-Tenant Isolation & Role Permissions:** Supports Super Admin, Tenant Admin, Call Center Agents, and View-Only roles with local subscription management (Vodafone Cash / InstaPay).
- **Installable PWA & Full SEO/GEO Attribution:** Responsive desktop and mobile experience with offline-ready shell, JSON-LD structured data, `llms.txt` / `sitemap.xml`, and full developer attribution to **[Minova Enterprise](https://minovaenterprise.com/)**.

---

## High-Level Architecture (نظرة عامة على معمارية النظام)

```
+-------------------------------------------------------------------+
|  Client SPA (React 19 + Vite + Responsive Design System + PWA)    |
|  - Internal Agency Workspace (Dashboard, CRM, Finance, Docs Hub)  |
|  - Public Executive Client Portal (/portal/:slug - AR/EN, Dark/Lt)|
+---------------------------------+---------------------------------+
                                  | REST API + SSE Real-Time Events
+---------------------------------v---------------------------------+
|  Backend Core (Node.js + Express + Docker Alpine + Chromium)      |
|  - Multi-Tenant JWT Auth, RBAC & SuperAdmin Governance            |
|  - Background Marketing, Domain Alerts & Reminder Worker          |
|  - Google Calendar OAuth2 Sync & Receipt Renderer                 |
+---------------------------------+---------------------------------+
                                  | mssql
+---------------------------------v---------------------------------+
|  Database (Microsoft SQL Server)                                  |
|  - Isolated Multi-Tenant CRM, Financials, Domains & Portals       |
+-------------------------------------------------------------------+
```

---

## Module Guide | دليل الأقسام
See [MODULES.md](./MODULES.md) for the complete module-by-module bilingual reference table.

---

## نبذة سريعة بالعربية 🇪🇬

**Minova Marketing Hub** هي منظومة متكاملة من تطوير **[Minova Enterprise](https://minovaenterprise.com/)** لإدارة شركات البرمجة والتسويق والمبيعات، وتجمع في مكان واحد بين:
- حملات الواتساب ثلاثية الخطوط مع التدوير الذكي، وسكرابر خرائط جوجل ومنصات السوشيال لجلب عملاء B2B، والنشر والرد التلقائي بالذكاء الاصطناعي (`Gemini AI`)، وبث الإيميل والتليجرام.
- الكول سنتر وتوزيع العملاء، أقماع المبيعات، لوحة الشرف وحساب العمولات، خطط الـ OKR، وإدارة المهام والفرق.
- **Direct Billing & Subscription Management:** الإدارة المالية والأرباح والأقساط ونقاط الولاء، مع نزول الدومينات والاستضافة والاشتراكات (`ChatGPT Plus` / شهري أو سنوي) تلقائياً ومزامنتها مع تقويم **Google Calendar** وتنبيهات واتساب تلقائية (`01002072461`) قبل الدومين بشهر وقبل انتهاء الاشتراك الشهري بيومين.
- **ملفات ودوكومنتيشن العملاء وبوابة المتابعة التفاعلية (`/portal/<client-slug>`)** بتصميم بورتفوليو احترافي متجاوب للموبايل وباللغتين العربية والإنجليزية.

---

## Links & Contact | التواصل
- **Developed & Owned By:** [Minova Enterprise](https://minovaenterprise.com/) (`https://minovaenterprise.com/`)
- **WhatsApp:** `01205350397`
