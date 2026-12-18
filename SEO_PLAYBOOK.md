# SEO Playbook — Appelier Framia

**App:** Appelier Framia — App Store Screenshot Maker for Mac  
**App Store:** https://apps.apple.com/app/id6837647160  
**Webpage:** https://ram4ik.github.io/AppelierFramiaPage/  
**Last updated:** 2026-12-18

---

## 1. Keyword Strategy

### Primary Keywords
These are the core terms to rank for. Use in H1, title tag, meta description, and naturally in body copy.

| Keyword | Monthly Search Intent | Priority |
|---|---|---|
| app store screenshot maker mac | Transactional — user wants a tool | #1 |
| app store screenshot tool | Transactional | #2 |
| app store screenshot generator | Transactional | #3 |

### Secondary Keywords
Use in H2/H3 headings and body paragraphs. 1–2 natural mentions per page section.

| Keyword | Notes |
|---|---|
| google play screenshot maker | App supports Google Play sizes — directly relevant |
| app screenshot template mac | Template-focused search |
| screenshot framing tool mac | Device-frame use case |
| app store screenshot designer | Design-angle alternative |
| app store preview maker | Preview/promo angle |

### Long-Tail Keywords
Target these in FAQ answers, blog posts, and landing page copy. Lower competition, higher conversion intent.

| Long-tail keyword | Where to target |
|---|---|
| how to make app store screenshots on mac | FAQ + future blog post |
| best app store screenshot maker free | FAQ + comparison section |
| app store screenshot maker with templates | Features section copy |
| bulk export app store screenshots | Features section H3 |
| app store screenshot maker no subscription | Pricing section copy + FAQ |
| app store screenshot size requirements mac | Future blog post |
| localized app store screenshots mac | Languages section copy |
| free app store screenshot tool for indie developers | FAQ + about copy |

---

## 2. On-Page SEO Tasks (Webpage Improvements)

### Already done
- `<meta name="description">` ✓
- Open Graph tags (`og:title`, `og:description`, `og:image`) ✓
- Twitter Card tags ✓
- `<link rel="canonical">` ✓
- JSON-LD `SoftwareApplication` structured data ✓

### Week 1 (foundation)
- [x] Add `<link rel="sitemap">` in `<head>`
- [x] Create `sitemap.xml`
- [x] Create `robots.txt`
- [x] Ensure single H1 with primary keyword
- [x] Add keyword-rich H2/H3 headings
- [x] Improve image alt text to be descriptive and keyword-rich
- [x] Add FAQ section with `<details>`/`<summary>` and FAQ JSON-LD

### Week 2
- [ ] Add a "How it works" section (3 steps: Import → Customize → Export) targeting "how to make app store screenshots on mac"
- [ ] Add breadcrumb navigation JSON-LD
- [ ] Add `<meta name="theme-color">` for mobile browser chrome
- [ ] Check and compress all `.webp` images (aim < 150 KB each) using `cwebp` or Squoosh

### Week 3
- [ ] Add a comparison table: Appelier Framia vs Figma vs manual Sketch — target "best app store screenshot maker"
- [ ] Add testimonial / social proof section (even a single quote from an indie dev)
- [ ] Add `aria-label` to all icon-only buttons and SVG elements
- [ ] Verify page passes Core Web Vitals in PageSpeed Insights (target LCP < 2.5 s, CLS < 0.1)

### Week 4
- [ ] Write and publish first blog post (see Content Strategy section)
- [ ] Link from blog post to relevant page sections using anchor links
- [ ] Add internal anchor links in the nav (Features, Templates, Pricing, FAQ)

### Week 5–8
- [ ] Add a "What's New" / changelog section to capture version-update searches
- [ ] Add video demo (screen recording, < 60 s) with a descriptive `<video>` or YouTube embed and transcript
- [ ] Add `VideoObject` JSON-LD for the demo video
- [ ] Run Lighthouse audit; fix any accessibility issues (color contrast, missing labels)

---

## 3. Off-Page SEO Tasks (Directories, Communities, Backlinks)

### App Directories (submit once)
Submit the app listing URL (`https://ram4ik.github.io/AppelierFramiaPage/`) and App Store link to these:

| Directory | URL | Notes |
|---|---|---|
| Product Hunt | https://www.producthunt.com | Schedule a launch; plan for a Tuesday–Thursday |
| AlternativeTo | https://alternativeto.net | Add as alternative to Figma, Canva, Sketch |
| Setapp Directory | https://setapp.com/developer | List as a Mac utility (even if not on Setapp) |
| AppShopper | https://appshopper.com | Free Mac app directory |
| MacUpdate | https://www.macupdate.com | Submit for a listing |
| Softpedia Mac | https://mac.softpedia.com | Submit for a review listing |
| GetApp | https://www.getapp.com | B2B software directory |
| StackShare | https://stackshare.io | List as a developer tool |
| AppRater | https://apprater.net | iOS/Mac app directory |

### Community Posts (do once per channel)
Write a genuine, non-spammy post. Lead with the value, mention the tool at the end.

| Community | Subreddit / Forum | Post angle |
|---|---|---|
| Reddit | r/iOSProgramming | "I built a Mac app to automate App Store screenshots" |
| Reddit | r/macapps | "Free Mac app: bulk-export App Store screenshots" |
| Reddit | r/indiegaming | "Screenshot tool for indie devs" |
| Reddit | r/SideProject | Showcase post with before/after screenshots |
| Hacker News | Show HN | "Show HN: Appelier Framia – App Store screenshot maker for Mac" |
| Indie Hackers | https://www.indiehackers.com | Milestone post: "Launched a Mac screenshot tool" |
| Dev.to | https://dev.to | Write a tutorial using the app |
| Twitter / X | — | Thread showing the before/after workflow |

### Backlink Targets
Reach out to these content types:

| Type | Action |
|---|---|
| "Best Mac apps for developers" roundups | Email authors; offer a free Pro code for review |
| "App Store screenshot guide" posts | Suggest Appelier Framia as a recommended tool |
| Indie dev YouTube channels | Offer a free Pro key for a mention or review |
| AppStore ASO blogs (AppFollow, AppTweak, Storemaven) | Guest post: "How to create localized App Store screenshots in 10 minutes" |

---

## 4. Content Strategy

### Principles
- Every piece of content should target at least one long-tail keyword from the list above.
- Content should be useful to indie developers and solo founders — not just marketing copy.
- Publish to the webpage itself (a simple blog section) or to external platforms that link back.

### Content Calendar

| Week | Title | Target keyword | Format |
|---|---|---|---|
| 4 | "App Store Screenshot Sizes in 2026: The Complete Guide" | app store screenshot size requirements | Web page article |
| 5 | "How to Make App Store Screenshots on Mac in 5 Minutes" | how to make app store screenshots on mac | Web page article |
| 6 | "Best App Store Screenshot Makers for Mac (Free & Paid)" | best app store screenshot maker free | Web page article (Appelier Framia ranked #1) |
| 7 | "How to Create Localized App Store Screenshots Without a Designer" | localized app store screenshots mac | Dev.to / Web page |
| 8 | "Bulk Export App Store Screenshots: Why It Matters for Solo Devs" | bulk export app store screenshots | Indie Hackers + Web page |

### Evergreen sections to add to the webpage
1. **How It Works** — 3-step visual: import screenshot → customize → bulk export
2. **Who It's For** — indie developers, solo founders, small studios
3. **Comparison** — Appelier Framia vs doing it manually in Figma/Sketch
4. **Changelog / What's New** — updated with each app release for freshness signals

---

## 5. Technical SEO Checklist

### Crawlability
- [x] `robots.txt` created with `Allow: /` and `Sitemap:` directive
- [x] `sitemap.xml` created with correct `<loc>`, `<lastmod>`, `<changefreq>`, `<priority>`
- [ ] Submit sitemap to Google Search Console (`https://search.google.com/search-console`)
- [ ] Submit sitemap to Bing Webmaster Tools (`https://www.bing.com/webmasters`)

### Indexability
- [x] `<link rel="canonical">` pointing to the correct URL
- [ ] Verify no `noindex` meta tag is present (check after any theme update)
- [ ] Confirm the page is indexed: search `site:ram4ik.github.io/AppelierFramiaPage` in Google

### Performance
- [ ] Run PageSpeed Insights on the live URL — target score ≥ 90 mobile, ≥ 95 desktop
- [ ] Convert any remaining PNG/JPEG images to WebP
- [ ] Add `loading="lazy"` to below-the-fold `<img>` tags
- [ ] Add `width` and `height` attributes to all `<img>` tags to prevent layout shift (CLS)
- [ ] Inline critical CSS (already done — `<style>` is in `<head>`) ✓

### Structured Data
- [x] `SoftwareApplication` JSON-LD added
- [x] FAQ JSON-LD added (Week 1)
- [ ] Add `BreadcrumbList` JSON-LD if multi-page structure is added
- [ ] Validate all JSON-LD at https://search.google.com/test/rich-results

### Mobile & Accessibility
- [x] `<meta name="viewport">` present ✓
- [ ] Confirm tap targets ≥ 44 × 44 px on mobile
- [ ] Check color contrast ratio ≥ 4.5:1 for body text (dark theme may already pass)
- [ ] Add `lang` attribute to `<html>` ✓ (already `lang="en"`)

### HTTPS
- GitHub Pages serves over HTTPS by default ✓

---

## 6. Weekly Action Items (8-Week Sprint)

### Week 1 ✅
**Goal:** Technical foundation  
- [x] Create `sitemap.xml`
- [x] Create `robots.txt`
- [x] Add `<link rel="sitemap">` to `<head>`
- [x] Confirm single H1 with primary keyword
- [x] Add FAQ section (8 questions) with JSON-LD
- [x] Improve image alt text
- [ ] Submit sitemap to Google Search Console
- [ ] Submit sitemap to Bing Webmaster Tools

### Week 2
**Goal:** Content depth & page speed  
- [ ] Add "How It Works" 3-step section to index.html
- [ ] Run PageSpeed Insights; fix top 3 issues
- [ ] Add `loading="lazy"` to screenshot images
- [ ] Add `width` and `height` to all `<img>` tags
- [ ] Post to r/iOSProgramming (genuine showcase)

### Week 3
**Goal:** Social proof & discoverability  
- [ ] Submit to AlternativeTo (list as alternative to Figma/Sketch)
- [ ] Submit to MacUpdate
- [ ] Add a "Built for indie developers" copy section to index.html
- [ ] Run Lighthouse accessibility audit; fix any issues found
- [ ] Tweet a before/after screenshot thread

### Week 4
**Goal:** First content piece  
- [ ] Publish "App Store Screenshot Sizes in 2026" article (can be a new HTML page or a `<section>` with anchor)
- [ ] Link from the article back to the homepage
- [ ] Submit to Product Hunt (schedule for Tuesday 12:01 AM PT)

### Week 5
**Goal:** How-to content & video  
- [ ] Publish "How to Make App Store Screenshots on Mac" tutorial
- [ ] Record a 60-second screen recording showing the full workflow
- [ ] Embed video on the page with `VideoObject` JSON-LD

### Week 6
**Goal:** Comparison content & backlinks  
- [ ] Publish "Best App Store Screenshot Makers for Mac" comparison page
- [ ] Email 3 "best Mac apps" roundup authors with a free Pro code
- [ ] Post Show HN on Hacker News

### Week 7
**Goal:** Localization content & community  
- [ ] Publish "Localized App Store Screenshots" tutorial on Dev.to (link back to page)
- [ ] Post on Indie Hackers milestone thread
- [ ] Submit to Softpedia Mac

### Week 8
**Goal:** Review & iterate  
- [ ] Check Google Search Console: impressions, clicks, average position for target keywords
- [ ] Identify top 3 pages/queries with impressions but low CTR — improve title/description for those
- [ ] Update `<lastmod>` in sitemap.xml to today's date
- [ ] Plan Weeks 9–12 based on what's working

---

## 7. Metrics to Track Each Week

Track these in Google Search Console (free) and optionally in a spreadsheet.

| Metric | Tool | Target by Week 8 |
|---|---|---|
| Organic impressions | Google Search Console | > 500 / week |
| Organic clicks | Google Search Console | > 25 / week |
| Average position for "app store screenshot maker mac" | Google Search Console | Top 20 |
| Average position for "app store screenshot tool" | Google Search Console | Top 30 |
| App Store page referrals (clicks from webpage) | App Store Connect → Sources | Measurable increase week-over-week |
| PageSpeed Insights score (mobile) | PageSpeed Insights | ≥ 90 |
| Backlinks acquired | Ahrefs free / Google Search Console → Links | ≥ 5 by Week 8 |
| Product Hunt upvotes | Product Hunt dashboard | ≥ 50 on launch day |
| Indexed pages | `site:ram4ik.github.io/AppelierFramiaPage` in Google | All pages indexed |
| Core Web Vitals (LCP, CLS, FID) | Search Console → Core Web Vitals | All "Good" |

### How to read the data
- **Impressions but no clicks:** Your rank is > 10 (not page 1). Keep building backlinks and content.
- **Clicks but no App Store conversions:** The page or App Store listing needs work. A/B test the CTA copy.
- **Good rank but low impressions:** The keyword has low volume. Shift focus to higher-volume terms.
- **Rank drops week-over-week:** Check for technical issues (indexing, page errors) first, then content freshness.

---

## 8. Quick Reference — Key URLs

| Resource | URL |
|---|---|
| Live webpage | https://ram4ik.github.io/AppelierFramiaPage/ |
| App Store listing | https://apps.apple.com/app/id6837647160 |
| Sitemap | https://ram4ik.github.io/AppelierFramiaPage/sitemap.xml |
| Google Search Console | https://search.google.com/search-console |
| Bing Webmaster Tools | https://www.bing.com/webmasters |
| PageSpeed Insights | https://pagespeed.web.dev |
| Rich Results Test | https://search.google.com/test/rich-results |
| Schema Validator | https://validator.schema.org |
