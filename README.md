# MilesOfIndia

A static, SEO-friendly Indian road-trip planning website built with **Astro + Tailwind CSS + Markdown**.

Brand: **MilesOfIndia**  
Preferred domain: **milesofindia.online**  
Tagline: **Plan Smart. Drive More.**

## Included

- Responsive homepage and navigation
- Markdown article collection and reusable article page
- Road-trip index
- Fuel cost calculator
- Group trip budget calculator
- SEO title/description/canonical/Open Graph metadata
- Article and website JSON-LD structured data
- Sitemap generation and `robots.txt`
- About, contact, privacy policy and disclaimer starter pages
- Two sample route-planning articles

## 1. Run locally

Install Node.js (LTS), then:

```bash
npm install
npm run dev
```

Open the local URL printed by Astro.

Check and build:

```bash
npm run check
npm run build
npm run preview
```

The production site is generated in `dist/`.

## 2. Before publishing

1. Register `milesofindia.online` only after checking availability and renewal price.
2. Update the domain in `astro.config.mjs`, `BaseLayout.astro`, JSON-LD and `public/robots.txt` if your final domain differs.
3. Replace `hello@milesofindia.online` with an email address you control.
4. Review the privacy policy for the analytics, advertising and consent tools you actually use.
5. Add real author/editor information and an editorial review process.
6. Verify every route detail, toll, fuel price, opening time and road condition from current reliable sources. Add source links and a visible last-verified date.
7. Add original photographs or properly licensed images. Do not present AI-generated illustrations as real destination photographs or claim first-hand experience you did not have.
8. Add your Google Search Console property and submit the generated sitemap after deployment.
9. Apply for AdSense only when the site has substantial original, useful content and all required policy pages and consent mechanisms are in place.

The sample articles are **starter drafts**. They deliberately avoid unverified exact route distances, travel times and toll amounts.

## 3. Deploy to Cloudflare Pages

For an AdSense/commercial website, do not assume Vercel Hobby is suitable: Vercel documents that Hobby is for personal, non-commercial use. Check current terms before choosing a host.

Cloudflare Pages static deployment:

1. Push this project to a GitHub repository.
2. In Cloudflare, open **Workers & Pages** and create a Pages project connected to that repository.
3. Set the framework preset to **Astro** (or configure manually).
4. Build command: `npm run build`
5. Build output directory: `dist`
6. Save and deploy.
7. Add your custom domain in the Pages project and follow Cloudflare's DNS instructions.

Cloudflare's current plan features, limits and terms can change; verify them before launch.

## 4. GitHub

Create an empty repository named `milesofindia`, then run from this folder:

```bash
git init
git add .
git commit -m "Initial MilesOfIndia website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/milesofindia.git
git push -u origin main
```

## 5. Add a new article

Create a Markdown file in `src/content/articles/`, for example `delhi-to-agra-road-trip.md`:

```md
---
title: "Delhi to Agra Road Trip: Route & Budget Guide"
description: "A practical planning guide for a Delhi to Agra drive."
pubDate: 2026-12-01
category: "Uttar Pradesh road trips"
author: "MilesOfIndia Editorial Team"
keywords: ["Delhi to Agra by car", "Agra road trip"]
---

Write your original, researched article here.
```

The URL will be `/articles/delhi-to-agra-road-trip/`.

## 6. Calculator assumptions

- Fuel calculator distance must be the **total** distance for the trip, including return and local driving if relevant.
- Fuel estimate = distance ÷ mileage × price per litre.
- Budget calculator sums fuel, tolls/parking, stay, food and other expenses, then divides by traveller count.
- Calculators do not fetch live fuel prices or toll rates.

## 7. Suggested next improvements

- Add reviewed route data with source citations and verification dates.
- Add category pages for states/regions.
- Add a searchable article directory.
- Add a downloadable trip checklist.
- Add a toll/fuel data update workflow.
- Add a consent-management solution before using analytics/advertising cookies where required.
