<div align="center">

<img src="docs/assets/hero-banner.svg" alt="MH Dental World — Premium Clinic Presence &amp; Patient Portal" width="100%" />

<br />

# 🦷 MH Dental World

### Modern Rose-Crystal Glass Dental Clinic Website, Patient Portal &amp; Admin CMS

[![Live App](https://img.shields.io/badge/Live_Site-mh--dental--world.vercel.app-DC3558?style=for-the-badge&logo=vercel&logoColor=white)](https://mh-dental-world.vercel.app)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/)
[![CSS3](https://img.shields.io/badge/Rose_Glass-CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](assets/css/main.css)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres_RLS-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](supabase-schema.sql)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](LICENSE)

<p>
  <a href="https://mh-dental-world.vercel.app"><strong>Visit Live Site</strong></a> •
  <a href="#-pages--modules"><strong>Pages &amp; Modules</strong></a> •
  <a href="#-architecture"><strong>Architecture</strong></a> •
  <a href="#-getting-started"><strong>Getting Started</strong></a>
</p>

</div>

---

**MH Dental World** is a responsive dental clinic platform built with a **Light Rose & Blush Crystal Glassmorphism** design system (`Playfair Display`, `Inter`, and `Outfit`). It delivers online appointment scheduling, interactive treatment & doctor showcases, before-and-after galleries, emergency dental guidance, an integrated patient chatbot, and a Supabase-backed clinic admin portal.

---

## ✨ Pages & Modules

| Experience | Features | Files |
|---|---|---|
| 🏥 **Clinic Showcase** | Hero experience, clinic story, treatments, emergency care, FAQs | [`index.html`](index.html), [`about.html`](about.html), [`services.html`](services.html), [`emergency.html`](emergency.html), [`faq.html`](faq.html) |
| 👨‍⚕️ **Doctors & Results** | Specialist directory, detailed doctor profiles, before/after transformations, gallery, patient reviews | [`doctors.html`](doctors.html), [`doctor-detail.html`](doctor-detail.html), [`before-after.html`](before-after.html), [`gallery.html`](gallery.html), [`reviews.html`](reviews.html) |
| 📅 **Booking & Support** | Patient contact & appointment request workflow plus clinic chatbot styling | [`contact.html`](contact.html), [`assets/css/chatbot.css`](assets/css/chatbot.css) |
| 🔐 **Admin Portal** | Dedicated administrative workspace & Supabase Row-Level Security schema | [`admin/`](admin/), [`supabase-schema.sql`](supabase-schema.sql), [`fix-rls.sql`](fix-rls.sql) |

---

## 🧭 Architecture

```mermaid
flowchart LR
  Visitor["Patient / Visitor Browser"] --> Pages["Responsive Clinic UI (Rose-Crystal Glass CSS)"]
  Visitor --> Chatbot["Interactive Patient Assistant (chatbot.css)"]
  Staff["Clinic Staff"] --> Admin["Admin Portal (admin/)"]
  Pages --> Supabase["Supabase PostgreSQL + RLS (supabase-schema.sql)"]
  Admin --> Supabase
```

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/fazil-dev-tech/mh-dental-world.git
cd mh-dental-world

# 2. Apply Supabase schema
# Run supabase-schema.sql (and fix-rls.sql if updating policies) in your Supabase SQL Editor

# 3. Preview locally
python -m http.server 8080
```

Live production site: [mh-dental-world.vercel.app](https://mh-dental-world.vercel.app)

---

<div align="center">
  <sub>Built by <a href="https://github.com/fazil-dev-tech">Mohamed Fazil (@fazil-dev-tech)</a> · Distributed under the <a href="LICENSE">MIT License</a>.</sub>
</div>
