# Bryelis Virescent

**Bryelis Virescent** is a controlled-preview web project for a premium botanical, terrarium, paludarium, and aquascape ecosystem brand.  
The website combines plant discovery, multilingual presentation, a virtual ecosystem builder concept, cart preview flows, user authentication, dashboard features, cookie consent, legal-readiness pages, and SEO foundations.

> **Live Demo:** https://bryelis.vercel.app  
> **Status:** Controlled Preview / Testing Build  
> **Production Commerce:** Not enabled yet

---

## Project Overview

Bryelis Virescent is designed as a modern botanical web experience for users who are interested in terrariums, paludariums, aquascapes, and curated plant-based ecosystem design.

The project focuses on:

- Premium botanical brand presentation
- Thai / English multilingual routing
- Plant catalog and botanical archive structure
- Plant detail pages with care and ecosystem suitability information
- Virtual Biome Builder MVP
- Cart and checkout preview flow
- User authentication and dashboard foundation
- Email verification and password reset flow
- Cookie consent and privacy preference readiness
- SEO metadata, sitemap, robots, and structured data foundations

This project is currently intended for preview, testing, review, and continued development.

---

## Live Demo

You can view the current preview version here:

```txt
https://bryelis.vercel.app
```

---

## Tech Stack

The project is built with:

- **Next.js**
- **TypeScript**
- **React**
- **Prisma**
- **PostgreSQL**
- **NextAuth / Auth.js**
- **Vercel**
- **Resend** for email delivery readiness
- **next-intl** for Thai / English localization
- **CSS Modules** for component-level styling

---

## Main Features

### 1. Multilingual Website

The website supports localized routes for:

- English: `/en`
- Thai: `/th`

The language system includes localized navigation, metadata, page content, legal pages, authentication pages, and dashboard UI.

---

### 2. Plant Catalog

The plant catalog is centralized and used across:

- Shop / botanical archive
- Plant detail pages
- Sitemap generation
- Builder options
- Home spotlight sections
- Structured data preparation

Plant records include information such as:

- Scientific name
- Common names
- Category
- Ecosystem suitability
- Light requirements
- Humidity guidance
- Substrate notes
- Watering notes
- Difficulty level
- Stock / availability status
- Verification status

Some botanical records are still marked as requiring verification before production use.

---

### 3. Plant Detail Pages

Each plant detail page includes:

- Scientific and common names
- Botanical/care overview
- Ecosystem suitability
- Light, humidity, substrate, watering, and difficulty cards
- Verification notice when plant data is still under review
- Related paths and internal links
- FAQ-style content where appropriate
- Localized metadata and breadcrumbs

Example route:

```txt
/en/plant/fittonia-albivenis
/th/plant/fittonia-albivenis
```

---

### 4. Virtual Biome Builder MVP

The Virtual Biome Builder is an MVP concept that allows users to:

- Browse plants from the centralized plant catalog
- Filter plants by ecosystem type
- Add plants to a design workspace
- Adjust quantities
- Preview a 2D ecosystem composition
- Estimate pricing
- Save designs locally in the browser

The current builder is **local-only** and does not sync saved designs to a database yet.

---

### 5. Cart and Checkout Preview

The project includes a local cart MVP with:

- Add to cart from shop cards
- Add to cart from plant detail pages
- Add saved builder designs to cart
- Cart drawer
- Quantity update
- Remove and clear cart
- Estimated subtotal
- LocalStorage persistence

The checkout page is a **preview-only** page.  
Real payment, order creation, tax, shipping, invoices, and production commerce are **not enabled yet**.

---

### 6. Authentication System

The project includes an authentication foundation with:

- Register
- Login
- Logout
- Authenticated navbar account menu
- Email OTP verification
- Forgot password
- Password reset
- Login cooldown after repeated failed attempts
- Protected dashboard route

Authentication uses credentials-based login with password hashing and session handling.

---

### 7. Dashboard

The protected dashboard includes:

- Account overview
- Email verification status
- Minimal customer profile fields
- Display name update
- Preferred locale update
- Local saved builder design visibility
- Consent preference section
- Placeholder order history section

The dashboard does not yet include real order history, payment information, shipping details, or full customer profile management.

---

### 8. Cookie and Consent Preferences

The project includes a cookie preference center with:

- Essential cookies: always required
- Analytics cookies: optional, default off
- Marketing cookies: optional, default off
- LocalStorage persistence for browser preferences
- Dashboard consent preferences for logged-in users

No analytics or marketing scripts are currently active.

---

### 9. Legal and Policy Pages

The project includes draft-level legal and policy pages:

- Privacy Policy / Privacy Notice
- Terms of Service
- Cookie Policy
- Refund / Return Policy
- Shipping Policy
- Live Plant / Fragile Goods Disclaimer
- Plant Care Disclaimer

All legal content is currently **draft-level** and requires business/legal review before production launch.

---

### 10. SEO Foundation

The project includes SEO-readiness work such as:

- Metadata helpers
- Localized canonical URLs
- Hreflang alternates
- Sitemap generation
- Robots rules
- Conservative structured data
- Plant page SEO expansion
- Breadcrumbs
- FAQPage structured data where visible FAQ content exists
- Search Console readiness hook

Private/auth-only routes are excluded or noindexed where appropriate.

---

## Current Status

The project is currently ready for:

- Controlled preview
- Internal review
- UX testing
- Code review
- Design review
- SEO review
- Legal review
- Security review
- Further development

The project is **not yet ready** for:

- Public production launch
- Real payment processing
- Real order creation
- Admin/order management
- Inventory sync
- Shipping/tax/invoice workflows
- Production legal/PDPA compliance claims
- Full customer-data operations
- Analytics or marketing script activation

---

## Important Limitations

Before production launch, the following must still be completed or reviewed:

- Final legal and PDPA review
- Verified business contact details
- Resend domain verification for external email delivery
- SPF / DKIM / DMARC setup
- Custom domain configuration
- Search Console verification
- Broader security and abuse-protection review
- Real-device QA across browsers and devices
- Botanical content verification
- Payment/order/admin architecture
- Backup and monitoring readiness

---

## Local Development

Install dependencies:

```bash
npm install
```

Run development server:

```bash
npm run dev
```

Run lint:

```bash
npm run lint
```

Run TypeScript check:

```bash
npx tsc --noEmit
```

Run production build:

```bash
npm run build
```

---

## Environment Variables

The project uses environment variables for database, authentication, email, site URL, and optional Search Console verification.

Example variables include:

```txt
DATABASE_URL=
DIRECT_URL=
NEXT_PUBLIC_SITE_URL=
NEXTAUTH_SECRET=
NEXTAUTH_URL=
RESEND_API_KEY=
EMAIL_FROM=
EMAIL_VERIFICATION_SECRET=
PASSWORD_RESET_SECRET=
NEXT_PUBLIC_GOOGLE_SITE_VERIFICATION=
```

Real secret values must never be committed to the repository.

---

## Deployment

The project is deployed on Vercel.

Current preview deployment:

```txt
https://bryelis.vercel.app
```

Required deployment considerations:

- Correct Vercel Root Directory
- Production environment variables
- Database connection
- Auth secret
- Email provider configuration
- Site URL configuration
- Resend domain verification before external email delivery
- Custom domain setup before production launch

---

## Repository Notes

This repository is part of an active development project. Some features are intentionally marked as preview, draft, disabled, or coming soon.

The current build focuses on a safe MVP foundation and controlled preview experience rather than full production commerce.

---

## License

License information has not been finalized yet.

Before public reuse, redistribution, or commercial production use, the license should be reviewed and explicitly defined.

---

## Author / Project

**Project:** Bryelis Virescent  
**Type:** Botanical ecosystem / terrarium / paludarium / aquascape web platform  
**Status:** Controlled preview build  
**Live Demo:** https://bryelis.vercel.app
