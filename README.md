# Minova Marketing Hub — Enterprise Agency, CRM & Marketing Automation Platform

**Developed by [Minova Enterprise](https://minovaenterprise.com/)**

Minova Marketing Hub is an all-in-one multi-tenant SaaS platform built for digital agencies, software houses, and sales/marketing teams. It combines **multi-channel outreach**, **automated lead extraction**, **team task & call-center operations**, **financial & loyalty tracking**, **domain/hosting renewal automation with Google Calendar sync**, and a **branded bilingual Client Project Portal**.

---

## Core Pillars

### 1. Multi-Channel Outreach & Growth Automation
- **3-Slot WhatsApp Campaign Engine:** Multi-session routing with smart delays, personalized variables, contact/group management, and delivery tracking.
- **Email & Telegram Broadcasts:** Bulk campaigns with SMTP configuration, templates, and scheduling.
- **Smart Social Autoposter & Auto-Reply:** Content publishing and comment/DM automation workflows.
- **AI Sales Funnels & Growth Tools:** Gemini-powered copywriting, marketing strategy, and conversion workflows.

### 2. Lead Intelligence & B2B Scraping
- **Google Maps & Social Lead Scraper:** Targeted business data extraction directly into tenant CRM pipelines.
- **Call Center & Lead Distribution:** Assign leads to agents, track call outcomes, and schedule follow-up reminders.

### 3. Agency Operations, Finance & Infrastructure
- **Financial Tracker & Loyalty Cashback:** Record deals, costs, debts, scheduled installment reminders, receipts, and customer reward points.
- **Domains & Hosting Lifecycle + Google Calendar Sync:** Automatic expiry calculation (`1Y - 1 month` alerts), separate or unified Domain & Hosting records created directly from Finance deals, and two-step automatic Google Calendar event syncing.

### 4. Client Documentation & Branded Public Tracking Portal
- **Internal Client Profiles (`ملفات العملاء 📋`):** Auto-generated from Finance deals or created manually from curated bilingual templates (Website Full Package with Domain, Hosting/SSL, Bilingual AR/EN, SEO, GEO, Full-Year Support; E-Commerce; Digital Marketing).
- **Executive Client Portal (`/portal/<client-slug>`):** Mobile-first portfolio dashboard featuring an Obsidian & Aurora hero showcase, orbital animated progress gauge, 4-stage milestone pipeline, collapsible categorized deliverables (`Completed`, `In Progress`, `Ongoing Full Year`, `Ongoing Until Date`), revision logs, domain status, optional financial summary, instant Arabic/English toggle, and direct WhatsApp CTA (`01205350397`).

---

## High-Level Architecture

```
+-------------------------------------------------------------------+
|  Client SPA (React 19 + Vite + Custom Design System + PWA SW)     |
|  - Internal Agency Workspace (Dashboard, CRM, Finance, Docs Hub)  |
|  - Public Branded Client Portal (/portal/:slug - RTL/LTR, Dark/Lt)|
+---------------------------------+---------------------------------+
                                  | REST API + SSE Real-Time Events
+---------------------------------v---------------------------------+
|  Backend Core (Node.js + Express + Docker Alpine + Chromium)      |
|  - JWT Multi-Tenant Auth & SuperAdmin Controls                    |
|  - Background Marketing & Reminder Worker                         |
|  - Google Calendar OAuth2 Integration                             |
+---------------------------------+---------------------------------+
                                  | mssql
+---------------------------------v---------------------------------+
|  Database (Microsoft SQL Server)                                  |
|  - Multi-Tenant Isolation, Financials, Campaigns & Client Portals |
+-------------------------------------------------------------------+
```

---

## Module Reference
See [MODULES.md](./MODULES.md) for a full module-by-module guide in English and Arabic.

---

## Links & Contact
- **Company:** [Minova Enterprise](https://minovaenterprise.com/)
- **WhatsApp:** `01205350397`
