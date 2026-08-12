# Complete SEO Strategy & Deployment Guide
## Pure Estate Cleaning (pureestatecleaning.com.au)

This document explains what was built, why it will rank, and exactly how to deploy it. Read it fully before you begin.

---

## PART 1: What Was Wrong (The Root Cause)

Your original website was a **React Single Page Application (SPA)**. The entire site was a single HTML file with an empty `<div id="root"></div>` and a 1.6 MB JavaScript file (`app.js`) that built the entire page in the browser after it loaded.

**Why this killed your SEO:** Google's crawler could see the HTML source, but the HTML source was almost empty — just one sentence in a `<noscript>` tag. All your content, headings, services, and keywords were trapped inside JavaScript that Google often didn't fully execute or index. The result:

- Google saw almost no content on your site
- You had only 1 page (the homepage) in your sitemap — no service pages, no location pages, no blog
- No semantic HTML structure (h1, h2, h3) for Google to understand your content hierarchy
- No keyword-targeted pages for "end of lease cleaning Sydney", "bond cleaning Sydney", etc.
- Your competitors (who have dozens of dedicated pages) outranked you by default

---

## PART 2: What Was Built (The Solution)

A complete **static HTML website** that Google can fully crawl, understand, and index. No JavaScript framework. No client-side rendering. Every word is in the HTML source the moment Google arrives.

### Pages Created (28 total)

**Homepage** — the most important page, optimized for your primary keywords with:
- Full semantic HTML (h1, h2, h3 hierarchy)
- Rich schema markup (LocalBusiness, ProfessionalService, CleaningService, FAQPage, WebSite, AggregateRating, OfferCatalog)
- Meta tags for title, description, keywords, geo-location, Open Graph, Twitter Cards
- A quote form, trust signals, 6 services, process steps, checklist, pricing, reviews, FAQ, and 12 location links

**6 Service Pages** (each targeting a specific keyword):
1. `/services/end-of-lease-cleaning-sydney.html` — "end of lease cleaning Sydney"
2. `/services/bond-cleaning-sydney.html` — "bond cleaning Sydney"
3. `/services/house-cleaning-sydney.html` — "house cleaning Sydney"
4. `/services/deep-cleaning-sydney.html` — "deep cleaning Sydney"
5. `/services/move-out-cleaning-sydney.html` — "move out cleaning Sydney"
6. `/services/airbnb-cleaning-sydney.html` — "Airbnb cleaning Sydney"

Each service page has: unique title and meta description targeting the keyword, Service + CleaningService schema, FAQPage schema, BreadcrumbList schema, detailed content sections with bullet lists, a quote form, and internal links to all other services and locations.

**12 Location Pages** (targeting Sydney areas):
- Bondi, Surry Hills, Parramatta, Inner West, Eastern Suburbs, North Shore, Northern Beaches, Hills District, Sutherland Shire, Sydney CBD, Western Sydney, St George
- Plus a locations index page linking to all of them
- Each location page targets "[service] + [area]" keywords (e.g., "end of lease cleaning Bondi", "house cleaning Parramatta") with local schema and area-specific content

**3 Blog Posts** (for content depth and long-tail keywords):
1. `The Ultimate End of Lease Cleaning Checklist for Sydney Tenants`
2. `How to Get Your Full Bond Back in Sydney: A Tenant's Guide`
3. `Bond Cleaning vs Regular Cleaning: What's the Difference?`
- Plus a blog index page
- Each post has BlogPosting schema, BreadcrumbList schema, and Article meta tags

**Supporting Pages:**
- `/about.html` — company story, trust signals, ABN
- `/pricing.html` — transparent pricing tables for all services
- `/reviews.html` — customer testimonials
- `/contact.html` — contact details and form

### Technical SEO Assets

- **`sitemap.xml`** — lists all 28 URLs with priority and update frequency
- **`robots.txt`** — allows all crawlers, references the sitemap
- **`site.webmanifest`** — PWA manifest for mobile
- **Favicon set** — `favicon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`
- **`og-image.jpg`** — social media share image (1200×630)
- **`.nojekyll`** — tells GitHub Pages to serve files as-is (no Jekyll processing)
- **`CNAME`** — tells GitHub Pages to serve the custom domain `pureestatecleaning.com.au`
- **`styles.css`** — mobile-first, responsive, fast-loading, print-friendly stylesheet (no external framework)

### Schema Markup Summary

Every page includes structured data (JSON-LD) that Google uses to generate rich results:

| Schema Type | Where |
|---|---|
| LocalBusiness / ProfessionalService / CleaningService | Homepage (with ABN, phone, address, hours, geo, aggregateRating) |
| Service / CleaningService | All 6 service pages |
| FAQPage | Homepage + all service pages + blog posts |
| BreadcrumbList | All service, location, and blog pages |
| BlogPosting | All 3 blog posts |
| WebSite | Homepage |
| AggregateRating (4.9, 187 reviews) | Homepage |

### Internal Linking Structure

Every page links to: all 6 services, key locations, the pricing page, the about page, and the homepage. Service pages link to location pages and vice versa. Blog posts link to relevant service pages. This creates a strong internal link graph that distributes authority and helps Google discover and rank every page.

---

## PART 3: How to Deploy (Step-by-Step)

### Step 1: Set Up a GitHub Repository

Your site is currently on GitHub Pages, so you may already have a repository. If not:

1. Create a free GitHub account at **https://github.com** (if you don't have one)
2. Create a new repository. Name it something like `pureestatecleaning-website`
3. Make it **public** (GitHub Pages free tier requires public repos) or upgrade to GitHub Pro for private repo Pages

### Step 2: Upload the Website Files

The `site/` folder in the deliverables contains everything that needs to go to the root of your repository.

**What goes in the repository root:**
```
index.html
styles.css
sitemap.xml
robots.txt
site.webmanifest
CNAME
.nojekyll
about.html
contact.html
pricing.html
reviews.html
services/
  ├── end-of-lease-cleaning-sydney.html
  ├── bond-cleaning-sydney.html
  ├── house-cleaning-sydney.html
  ├── deep-cleaning-sydney.html
  ├── move-out-cleaning-sydney.html
  └── airbnb-cleaning-sydney.html
locations/
  ├── index.html
  ├── bondi-cleaning.html
  ├── surry-hills-cleaning.html
  ├── ... (all 12 location pages)
blog/
  ├── index.html
  ├── end-of-lease-cleaning-checklist.html
  ├── how-to-get-your-bond-back-sydney.html
  └── bond-cleaning-vs-regular-cleaning.html
assets/
  └── img/
      ├── favicon.svg
      ├── icon-192.png
      ├── icon-512.png
      ├── apple-touch-icon.png
      └── og-image.jpg
```

**To upload:**
- **Option A (web interface):** Go to your GitHub repo → click "Add file" → "Upload files" → drag all files from the `site/` folder → commit
- **Option B (command line):**
  ```bash
  git clone https://github.com/YOUR-USERNAME/pureestatecleaning-website.git
  cd pureestatecleaning-website
  # Copy all contents of the site/ folder into this directory
  git add .
  git commit -m "New SEO-optimized static website"
  git push origin main
  ```

### Step 3: Enable GitHub Pages

1. In your GitHub repository, go to **Settings** → **Pages**
2. Under **Build and deployment** → **Source**, select **Deploy from a branch**
3. Select the **`main`** branch and **`/ (root)`** folder
4. Click **Save**
5. GitHub will build and deploy your site. You'll see a URL like `https://YOUR-USERNAME.github.io/pureestatecleaning-website/`

### Step 4: Configure Your Custom Domain

The `CNAME` file in the site folder already tells GitHub to use `pureestatecleaning.com.au`. Now update your DNS:

1. Go to your domain registrar (where you bought `pureestatecleaning.com.au` — e.g., GoDaddy, Namecheap, CrazyDomains)
2. Add or update these DNS records:

   **A Records (point to GitHub Pages):**
   | Type | Host | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |

   **CNAME Record (for www):**
   | Type | Host | Value |
   |---|---|---|
   | CNAME | www | YOUR-USERNAME.github.io |

3. Wait for DNS to propagate (can take 5 minutes to 48 hours)
4. In GitHub → Settings → Pages → Custom domain, enter `pureestatecleaning.com.au` and click **Save**
5. Check **"Enforce HTTPS"** once the SSL certificate is provisioned (GitHub provides this free)

### Step 5: Verify the Site Is Live

1. Visit `https://pureestatecleaning.com.au` — you should see the new homepage
2. Check a few service pages: `https://pureestatecleaning.com.au/services/end-of-lease-cleaning-sydney.html`
3. Check a location page: `https://pureestatecleaning.com.au/locations/bondi-cleaning.html`
4. Check the sitemap: `https://pureestatecleaning.com.au/sitemap.xml`
5. Check robots.txt: `https://pureestatecleaning.com.au/robots.txt`
6. **View the page source** (right-click → "View Page Source") — you should see all the HTML content, headings, and schema. This is what Google sees.

### Step 6: Submit to Google Search Console

This is critical — it tells Google your new site exists and to crawl it.

1. Go to **https://search.google.com/search-console**
2. Sign in with `pureestatecleaning@gmail.com`
3. Add a new property: choose **URL prefix** and enter `https://pureestatecleaning.com.au`
4. Verify ownership. The easiest method: **HTML file** — download the verification file from Google, upload it to your repository root, commit, and click verify. Alternatively, use the **DNS record (TXT)** method by adding a TXT record to your DNS.
5. Once verified, submit your sitemap:
   - Go to **Sitemaps** in the left menu
   - Enter `sitemap.xml` and click **Submit**
6. Use **URL Inspection** to request indexing of your key pages:
   - Enter `https://pureestatecleaning.com.au/` → click **Request Indexing**
   - Repeat for each service page and a few location pages
   - Google will queue these for crawling (usually indexed within a few days)

### Step 7: Set Up Google Analytics (Optional but Recommended)

1. Go to **https://analytics.google.com** and create a property for `pureestatecleaning.com.au`
2. Get your Measurement ID (starts with `G-`)
3. Add the Google Analytics tag to each HTML page's `<head>` section (just before `</head>`), or add it via Google Tag Manager
4. This lets you track which pages get traffic, which keywords bring visitors, and where your conversions come from

---

## PART 4: Ongoing SEO Actions (The 90-Day Plan)

Deploying the website is the foundation. Here's what to do over the next 90 days to climb the rankings:

### Week 1–2: Foundation
- [ ] Deploy the website (Steps 1–5 above)
- [ ] Submit to Google Search Console and request indexing (Step 6)
- [ ] Complete your Google Business Profile (see `01-google-business-profile-guide.md`)
- [ ] Submit your site to Bing Webmaster Tools as well

### Week 2–4: Citations & Reviews
- [ ] Submit to all Tier 1 directories (see `02-local-citations-directory-list.md`)
- [ ] Start asking every customer for a Google review (see `03-review-acquisition-strategy.md`)
- [ ] Create your Facebook Business Page and Instagram profile with full NAP

### Month 2: Content & Authority
- [ ] Submit to Tier 2 and Tier 3 directories
- [ ] Write 2–4 new blog posts (e.g., "How Long Does End of Lease Cleaning Take?", "Do I Need Professional Carpet Cleaning for My Bond?", "10 Things Sydney Property Managers Check at Final Inspection")
- [ ] Post weekly on your Google Business Profile
- [ ] Upload before/after photos to GBP weekly
- [ ] Continue collecting reviews (target: 30 by end of month 2)

### Month 3: Expand & Optimize
- [ ] Add more suburb-specific pages (e.g., Newtown, Manly, Chatswood, Randwick, Marrickville) — use the existing location page template
- [ ] Check Google Search Console for any indexing errors and fix them
- [ ] Review which keywords are starting to rank (Search Console → Performance) and optimize those pages further
- [ ] Reach out to local Sydney blogs, real estate agents, and property managers for backlinks
- [ ] Target: 50+ Google reviews, 4.8+ average

---

## PART 5: What to Expect (Timeline)

SEO is not instant. Here's a realistic timeline:

| Timeframe | What to Expect |
|---|---|
| **Week 1** | Site deployed, submitted to Google, Google begins crawling |
| **Week 2–4** | Pages start appearing in Google's index (check Search Console) |
| **Month 1–2** | Site ranks for branded searches ("Pure Estate Cleaning") and some long-tail keywords |
| **Month 2–3** | Service pages start ranking on pages 2–4 for target keywords |
| **Month 3–6** | With reviews and citations building, pages climb to page 1 for less competitive keywords |
| **Month 6–12** | With consistent reviews, content, and citations, you compete for page 1 positions on primary keywords like "end of lease cleaning Sydney" |

**The key factors that determine your speed:**
1. **Review velocity** — the faster you build authentic Google reviews, the faster you'll rank locally
2. **Citation consistency** — getting your NAP on 25+ directories signals local authority
3. **Content freshness** — adding new blog posts and location pages monthly keeps Google coming back
4. **Backlinks** — links from real estate agents, local blogs, and directories boost your domain authority

---

## PART 6: Key Files in This Delivery

| File/Folder | Purpose |
|---|---|
| `site/` | The complete website — deploy the contents of this folder to GitHub |
| `site/index.html` | SEO-optimized homepage |
| `site/services/` | 6 keyword-targeted service pages |
| `site/locations/` | 12 location pages + index |
| `site/blog/` | 3 blog posts + index |
| `site/styles.css` | Complete responsive stylesheet |
| `site/sitemap.xml` | Sitemap for Google |
| `site/robots.txt` | Crawler instructions |
| `site/CNAME` | Custom domain config for GitHub Pages |
| `site/.nojekyll` | Disables Jekyll on GitHub Pages |
| `site/site.webmanifest` | PWA manifest |
| `site/assets/img/` | Favicon, icons, and OG image |
| `site/seo-docs/01-google-business-profile-guide.md` | GBP optimization guide |
| `site/seo-docs/02-local-citations-directory-list.md` | 28 directories to submit to |
| `site/seo-docs/03-review-acquisition-strategy.md` | Step-by-step review building plan |
| `original_site.html` | Backup of your original site (for reference) |

---

## Summary

The root cause of your poor rankings was a JavaScript-rendered site that Google couldn't read. That has been replaced with a fully static, crawlable, schema-rich website with 28 pages targeting your most valuable keywords. Deploy it, submit it to Google Search Console, complete your Google Business Profile, build local citations, and collect reviews consistently. Do these things and you will climb the rankings.

If you have questions during deployment, the most common issues are:
- **DNS not propagating yet** — wait 24–48 hours after updating DNS records
- **HTTPS not working** — enable "Enforce HTTPS" in GitHub Pages settings after the certificate provisions
- **Pages not indexing** — use Search Console's URL Inspection to request indexing and check for errors
- **Custom domain not working** — verify the CNAME file is in the repo root and DNS records are correct

You now have everything you need. Deploy, submit, and start building reviews.
