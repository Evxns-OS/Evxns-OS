<div align="center">

# Evans Ebuka

### Software Engineer · Full-Stack Developer

Building secure, production-minded web platforms, from database design to deployment.

[![Email](https://img.shields.io/badge/Email-ebukaevans60%40gmail.com-0A66C2?style=flat-square&logo=gmail&logoColor=white)](mailto:ebukaevans60@gmail.com)
[![Interllix](https://img.shields.io/badge/Live-Interllix-6C63FF?style=flat-square)](https://interllix.vercel.app/)
[![Roofus](https://img.shields.io/badge/Live-Roofus-0E9F6E?style=flat-square)](https://roofus-web-tau.vercel.app/)

BSc Computer Science · Federal University Kashere, Nigeria · Graduating June 2027
Open to full-time, part-time, contract and internship roles, in Nigeria and remote worldwide.

</div>

---

## About

I design and build web products end to end: data modelling, APIs, authentication, front end and deployment. I work alone on two products, so I own every layer, including the parts that break at 2 a.m.

I treat security as a design decision. That means row-level security, least-privilege database roles, audited admin actions and idempotent background jobs from the first migration, not bolted on at the end.

---

## Featured work

<table>
<tr>
<td width="50%" valign="top">

### Interllix
**Education platform for university students**
*Founder and solo engineer*

Helps students understand what lecturers expect before grades are released.

- Recorded lecturer interviews and comments
- Group-study spaces for sharing materials
- **Lexi**, an integrated AI study assistant
- Tiered subscriptions with Flutterwave payments
- Supabase backend

[**View live →**](https://interllix.vercel.app/)

</td>
<td width="50%" valign="top">

### Roofus
**Verified accommodation platform, Kashere**
*Designer and engineer · pre-launch*

A rental platform built around trust: listings are reviewed, and advertisers must reconfirm availability every seven days.

- TypeScript and Node.js API on Render
- PostgreSQL on Supabase with row-level security
- Next.js front end for seekers, advertisers and admins
- Scheduled jobs with `pg_cron`

[**View live →**](https://roofus-web-tau.vercel.app/)

</td>
</tr>
</table>

---

## Inside Roofus

### The 7-day availability rule

Stale listings are a major source of rental scams, so Roofus enforces freshness in the database itself.

```mermaid
flowchart LR
    A[Advertiser confirms listing] --> B[Next due date: +7 days]
    B --> C[Reminders on day 4, 6 and 7]
    C --> D{Reconfirmed?}
    D -- Yes --> B
    D -- No --> E[Listing auto-hidden]
```

### Engineering decisions

| Area | What I built |
| --- | --- |
| **Access control** | Row-level security on application tables, least-privilege database roles, no superuser or `BYPASSRLS` at runtime |
| **Authentication** | Phone OTP sign-in, Supabase JWT verification through JWKS |
| **Admin safety** | MFA-gated permissions and an audit log of admin actions |
| **Automation** | Three `pg_cron` jobs for reminders, auto-hide and notification delivery, with idempotent processing and capped retries |
| **Uploads** | EXIF metadata stripped from photos, images converted to WebP |
| **Delivery** | API on Render, web app on Vercel, 25-page Next.js build |

---

## Tech stack

**Languages** &nbsp; TypeScript · JavaScript · Python · SQL · HTML · CSS
**Back end** &nbsp; Node.js · Express · REST APIs
**Front end** &nbsp; Next.js
**Data** &nbsp; PostgreSQL · Supabase · PostGIS · pg_cron
**Deployment** &nbsp; Render · Vercel
**Security** &nbsp; Row-level security · JWT/JWKS · Access control · Audit logging
**Analysis** &nbsp; pandas · Excel · Power BI

---

## Also

**Fuel price trend analysis (1990–2025).** Analysed 35 years of fuel prices with Python, pandas and Excel to find recurring patterns and periods of sharp increase.

**Currently learning.** Web security fundamentals: HTTP and DNS analysis and testing with Burp Suite, in authorised environments only.

---

<div align="center">

**Let's work together**

[ebukaevans60@gmail.com](mailto:ebukaevans60@gmail.com)

</div>
