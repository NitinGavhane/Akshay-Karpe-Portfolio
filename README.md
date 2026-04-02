# 🏍️ Rider Portfolio Website — Structure & SEO Guide

> **Project:** Personal Portfolio for an Indian Solo Rider, Vlogger & Record-Breaker  
> **Vehicle:** Suzuki Access 125  
> **Theme:** Adventure · Records · Stories  
> **Tech Stack Suggestion:** HTML5 / React / Next.js · CSS3 · JavaScript

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Website Structure](#website-structure)
3. [Section-by-Section Breakdown](#section-by-section-breakdown)
4. [SEO Strategy](#seo-strategy)
5. [Meta Tags Reference](#meta-tags-reference)
6. [Page Speed & Technical SEO](#page-speed--technical-seo)
7. [Content SEO Guidelines](#content-seo-guidelines)
8. [Sponsorship Approach Strategy](#sponsorship-approach-strategy)
9. [File & Folder Structure](#file--folder-structure)

---

## 🗺️ Project Overview

This portfolio website showcases the journey of a solo Indian rider who travels across multiple cities on a **Suzuki Access 125**, vlogs every adventure, and recently broke the **official Suzuki Access record** — setting a new personal benchmark that is extremely difficult to beat.

**Goals of the website:**
- Establish a strong personal brand as a solo rider and content creator
- Display travel stories, media, and the record-breaking achievement
- Attract sponsorships from Suzuki India and other relevant brands
- Build an audience through blogging and video content
- Rank on Google for relevant travel and riding keywords (SEO)

---

## 🏗️ Website Structure

```
Homepage (Hero)
│
├── About Me
├── The Record (Featured Section)
├── Travel Map
├── Expeditions / Rides
├── Media Gallery
├── Vlog / YouTube
├── Blog
├── Stats & Numbers
├── Press & Features
├── Sponsorship / Collaborate
└── Contact
```

---

## 📄 Section-by-Section Breakdown

---

### 1. 🏠 Hero / Homepage — `/`

**Purpose:** Create instant impact. First impression for visitors and brand partners.

**Content to include:**
- Full-screen background — your best ride photo or a short looping video clip
- Your rider name / brand name in bold typography
- Tagline — e.g., *"Miles. Records. Stories."* or *"Solo Rider. Record Breaker. Storyteller."*
- CTA buttons — `View My Journey` · `Watch Vlogs` · `Contact for Sponsorship`
- Navigation bar — sticky on scroll, links to all sections

**SEO for this page:**
- `<title>` — `[Your Name] | Solo Rider, Vlogger & Record Breaker India`
- Meta description — `Indian solo rider traveling cities on Suzuki Access 125. Record breaker, vlogger, and adventure storyteller. Follow my journey across India.`
- H1 tag — Your name or tagline
- Alt text on hero image — `Solo rider on Suzuki Access 125 traveling across India`
- Canonical URL — `https://yourwebsite.com/`

---

### 2. 👤 About Me — `/about`

**Purpose:** Build personal connection. Tell your story authentically.

**Content to include:**
- Your photo (portrait or action shot on bike)
- Your name, hometown, and how your riding journey started
- Why you chose the Suzuki Access 125
- Your passion for solo travel, vlogging, and breaking limits
- Your mission statement — what drives you
- Social media links — Instagram, YouTube, Twitter/X

**SEO for this page:**
- `<title>` — `About [Your Name] | Indian Solo Rider & Travel Vlogger`
- H1 — `About Me`
- H2 — `My Riding Story`, `Why Access 125`, `My Mission`
- Include keywords naturally: *solo rider India, travel vlogger, Suzuki Access 125 rider, adventure travel India*
- Add Schema Markup — `Person` structured data with name, description, social links

---

### 3. 🏆 The Record — `/the-record`

**Purpose:** This is your biggest credibility asset. Dedicate a full page to it.

**Content to include:**
- Bold headline — `"I Broke the Suzuki Access 125 Record"`
- What the original record was (with source/reference)
- Your new record — distance / time / route / date
- Route map or visual infographic
- Embedded video proof — your vlog of the record attempt
- Photo gallery from the record-breaking ride
- GPS data screenshot or Strava/GPS tracker snapshot
- Timeline of the challenge — preparation, attempt, achievement
- Quotes from witnesses or your own journal entries
- Social proof — shares, comments, reactions from the riding community

**SEO for this page:**
- `<title>` — `Suzuki Access 125 Record Broken by [Your Name] | Official Proof`
- H1 — `Breaking the Suzuki Access 125 Record`
- H2s — `The Challenge`, `The Route`, `The Numbers`, `Video Proof`, `What It Took`
- Target keywords: *Suzuki Access 125 record, Access 125 longest ride, solo ride record India*
- Embed video with proper `<iframe>` title attributes for SEO
- Add `VideoObject` Schema Markup for the embedded proof video
- Add `Event` or `Achievement` structured data

---

### 4. 🗺️ Travel Map — `/travel-map`

**Purpose:** Visually show how much ground you've covered. Impressive for visitors and brands.

**Content to include:**
- Interactive map (Google Maps embed or Leaflet.js) showing all cities visited
- Each location as a pin — clickable to show a short story snippet
- Total distance counter displayed prominently
- List of states/cities covered
- "Next Destination" teaser if planned

**SEO for this page:**
- `<title>` — `[Your Name]'s India Travel Map | Cities Covered on Access 125`
- H1 — `My Rides Across India`
- Add alt text to any static map images
- Use structured data for geographic locations where applicable
- Include city names in page content for local SEO signals
- Target keywords: *India solo travel by bike, Access 125 road trip map, cities covered on scooter India*

---

### 5. 🛣️ Expeditions / Rides — `/rides`

**Purpose:** Detailed showcase of each major ride/trip. Acts like travel case studies.

**Content to include:**
- Grid of ride cards — each with: cover photo, ride name, route (City A → City B), date, distance
- Each card links to a full ride story page
- Filters — by state, distance, year, or type (city, highway, mountain)

**Individual Ride Story Page — `/rides/[ride-name]`:**
- Ride title and route in H1
- Summary stats — distance, duration, start/end point, fuel stops
- Full photo gallery
- Embedded vlog video
- Written narrative — challenges, highlights, surprises
- Gear used on the ride
- Tips for riders who want to do the same route
- Next/Previous ride navigation

**SEO for Rides section:**
- `<title>` — `[Ride Name] | [City A] to [City B] on Suzuki Access 125`
- Each ride page should have unique meta description referencing the specific route
- H1 — Ride title
- H2s — `Route Overview`, `Day by Day`, `Photos`, `Video`, `Rider Tips`
- Keyword examples: *Mumbai to Pune ride on scooter, Access 125 Goa trip, solo ride Rajasthan scooter*
- Add `BreadcrumbList` Schema Markup on each ride page
- Internal linking — link rides from the blog, map, and homepage

---

### 6. 📷 Media Gallery — `/gallery`

**Purpose:** Visual proof of your adventures. Builds trust with brands.

**Content to include:**
- Photo gallery — organized by ride/expedition
- Video highlights — short clips embedded from YouTube
- Behind-the-scenes photos — bike setup, gear, camp spots
- Drone shots if available
- Filter by: Photos, Videos, Rides

**SEO for this page:**
- `<title>` — `Photo & Video Gallery | [Your Name] Rider & Vlogger`
- Every image must have a descriptive `alt` attribute
  - Good example: `alt="Riding Suzuki Access 125 on NH48 highway at sunrise near Nashik"`
  - Bad example: `alt="image1.jpg"` ❌
- Use `loading="lazy"` on all images for performance
- Compress images — use WebP format (smaller size, faster load)
- Add `ImageObject` Schema Markup for key photos
- Name image files descriptively — `access-125-leh-ladakh-ride.webp` not `IMG_4821.jpg`

---

### 7. 🎥 Vlog / YouTube — `/vlogs`

**Purpose:** Show you are an active content creator. Critical for sponsorship pitches.

**Content to include:**
- Embedded YouTube playlist or latest videos grid
- Subscribe button / YouTube channel link
- Total subscriber count + total views badge
- Featured / most-watched video highlighted at top
- "Behind the Camera" section — your gear, camera setup

**SEO for this page:**
- `<title>` — `Vlogs | [Your Name] | Indian Riding & Travel Videos on YouTube`
- H1 — `Watch My Riding Stories`
- Add `VideoObject` Schema Markup for each embedded video
- Include video titles and descriptions as text on the page (Google reads text, not video content)
- Target keywords: *India travel vlog, scooter travel YouTube India, Access 125 vlog channel*

---

### 8. ✍️ Blog — `/blog`

**Purpose:** SEO powerhouse. Drives organic Google traffic. Shows depth and expertise.

**Recommended Blog Post Topics:**

| Post Title | Target Keyword |
|---|---|
| Top 10 Long Distance Rides You Can Do on Suzuki Access 125 | suzuki access 125 long ride |
| How I Broke the Access 125 Record — Full Story | access 125 record break |
| Solo Riding in India: What No One Tells You | solo riding india tips |
| Best Helmets for Long Distance Riding in India | best helmets india riders |
| Mumbai to Goa on a Scooter — Is It Possible? | mumbai goa scooter trip |
| Packing Light for Multi-Day Bike Trips | bike trip packing guide india |
| How to Plan a Solo Road Trip in India | solo road trip india planning |
| Best Cameras for Travel Vlogging on a Bike | best camera travel vlogging bike |

**Each blog post should include:**
- Unique `<title>` with target keyword
- Meta description (150–160 characters)
- H1 with primary keyword
- H2/H3 subheadings with secondary keywords
- 800–1500 words minimum
- At least 3–5 images with descriptive alt text
- Internal links to related rides, gallery, or other blog posts
- External links to reliable sources (Suzuki official page, route maps, etc.)
- Author byline with structured data
- Published date and last updated date

**SEO for Blog index page:**
- `<title>` — `Riding Blog | Tips, Stories & Routes by [Your Name]`
- Paginate blog posts — 10 per page
- Add `Blog` and `BlogPosting` Schema Markup

---

### 9. 📊 Stats & Numbers — (Section on Homepage or `/about`)

**Purpose:** Quick trust signals for visitors and potential sponsors.

**Content to include:**
- Total kilometers ridden
- Number of cities covered
- Number of states visited
- Videos published
- YouTube subscribers / Instagram followers
- Years of riding
- Number of records broken

**Display format:** Large animated counters with icons — visually impactful.

**SEO note:** Include these stats as real text (not just CSS animations) so Google can read and index the numbers.

---

### 10. 📰 Press & Features — `/press`

**Purpose:** Third-party credibility. Brands look for riders who have been noticed by others.

**Content to include:**
- Logos of any publications, communities, or pages that featured you
- Links to articles, posts, or news mentions
- Screenshots of viral posts or high-engagement moments
- Community shoutouts — riding clubs, Facebook groups, forums
- Testimonials from fellow riders

**SEO for this page:**
- `<title>` — `Press & Features | [Your Name] in Media`
- Each mention should link to the original source (external link with `rel="noopener"`)
- Add `mentions` property in your Person Schema Markup

---

### 11. 🤝 Sponsorship / Collaborate — `/sponsor`

**Purpose:** Your business pitch page. This is what brand managers will read.

**Content to include:**
- Your brand statement — who you are, what you represent
- Audience demographics — age group, location, interests of your followers
- Your content channels — YouTube, Instagram, Blog (with stats)
- What you offer brands:
  - Product reviews and demonstrations
  - Branded ride vlogs
  - Instagram reels and stories
  - Logo placement on bike/gear
  - Blog posts and SEO articles
  - Event participation
- Brands you've worked with (if any)
- A clear CTA — `Download My Media Kit` (link to PDF)
- Contact form — Name, Company, Budget Range, Message

**SEO for this page:**
- `<title>` — `Sponsorship & Collaboration | [Your Name] | Rider & Vlogger`
- H1 — `Partner With Me`
- Target keywords: *riding influencer sponsorship India, motorcycle brand ambassador India, travel vlogger sponsorship*
- This page doesn't need to rank — it's for warm leads. Keep form simple.

---

### 12. 📬 Contact — `/contact`

**Purpose:** Easy, direct access for fans, brands, and media.

**Content to include:**
- Contact form — Name, Email, Subject, Message
- Direct email address
- Instagram, YouTube, LinkedIn links
- Response time notice — `I typically respond within 48 hours`

**SEO for this page:**
- `<title>` — `Contact [Your Name] | Rider, Vlogger & Brand Collaborations`
- Add `ContactPage` Schema Markup
- Include your city/region as text for local SEO: *Based in Maharashtra, India*

---

## 🔍 SEO Strategy

### Primary Target Keywords

| Keyword | Intent | Page to Target |
|---|---|---|
| Suzuki Access 125 record | Informational | /the-record |
| Solo rider India | Informational | Homepage, About |
| Access 125 long distance ride | Informational | Blog, Rides |
| Travel vlogger India scooter | Informational | Vlogs, About |
| India solo road trip scooter | Informational | Blog, Travel Map |
| Solo bike trip India tips | Informational | Blog |
| Riding influencer India | Commercial | Sponsorship |
| Access 125 road trip guide | Informational | Blog, Rides |

### On-Page SEO Checklist (Per Page)

- [ ] Unique `<title>` tag (50–60 characters)
- [ ] Meta description (150–160 characters) with target keyword
- [ ] One H1 tag per page — contains primary keyword
- [ ] H2/H3 subheadings — contain secondary keywords
- [ ] Images have descriptive `alt` attributes
- [ ] Internal links to at least 2–3 related pages
- [ ] Page URL is clean and keyword-rich — `/rides/mumbai-to-goa-access-125`
- [ ] Content is minimum 300 words (500+ for blog posts)
- [ ] No duplicate content across pages
- [ ] Canonical tag set correctly

### URL Structure Guidelines

```
yourwebsite.com/                          → Homepage
yourwebsite.com/about                     → About Me
yourwebsite.com/the-record                → Record Page
yourwebsite.com/travel-map                → Travel Map
yourwebsite.com/rides                     → All Rides
yourwebsite.com/rides/mumbai-to-goa       → Individual Ride
yourwebsite.com/gallery                   → Media Gallery
yourwebsite.com/vlogs                     → YouTube/Vlogs
yourwebsite.com/blog                      → Blog Index
yourwebsite.com/blog/access-125-record    → Blog Post
yourwebsite.com/press                     → Press & Features
yourwebsite.com/sponsor                   → Sponsorship
yourwebsite.com/contact                   → Contact
```

---

## 🏷️ Meta Tags Reference

### Homepage Example

```html
<!-- Primary Meta Tags -->
<title>[Your Name] | Solo Rider, Vlogger & Record Breaker India</title>
<meta name="title" content="[Your Name] | Solo Rider, Vlogger & Record Breaker India">
<meta name="description" content="Indian solo rider traveling cities on Suzuki Access 125. I broke the official Access record. Follow my rides, vlogs, and stories from across India.">
<meta name="keywords" content="solo rider India, Suzuki Access 125, travel vlogger India, record breaker, solo bike trip India, Access 125 record">
<meta name="author" content="[Your Name]">
<meta name="robots" content="index, follow">
<link rel="canonical" href="https://yourwebsite.com/">

<!-- Open Graph / Facebook (for social sharing preview) -->
<meta property="og:type" content="website">
<meta property="og:url" content="https://yourwebsite.com/">
<meta property="og:title" content="[Your Name] | Solo Rider & Record Breaker India">
<meta property="og:description" content="Indian solo rider on Suzuki Access 125. Record breaker. Vlogger. Storyteller. Follow my journey across India.">
<meta property="og:image" content="https://yourwebsite.com/images/og-cover.jpg">

<!-- Twitter Card (for Twitter sharing preview) -->
<meta property="twitter:card" content="summary_large_image">
<meta property="twitter:url" content="https://yourwebsite.com/">
<meta property="twitter:title" content="[Your Name] | Solo Rider & Record Breaker India">
<meta property="twitter:description" content="Indian solo rider on Suzuki Access 125. Record breaker. Vlogger. Storyteller.">
<meta property="twitter:image" content="https://yourwebsite.com/images/twitter-cover.jpg">

<!-- Viewport (Mobile SEO) -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<!-- Language -->
<html lang="en-IN">
```

### Schema Markup — Person (About Page)

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "[Your Name]",
  "description": "Indian solo rider, travel vlogger and record-breaker riding Suzuki Access 125 across India.",
  "url": "https://yourwebsite.com",
  "image": "https://yourwebsite.com/images/profile.jpg",
  "sameAs": [
    "https://www.instagram.com/yourhandle",
    "https://www.youtube.com/yourchannel",
    "https://twitter.com/yourhandle"
  ],
  "address": {
    "@type": "PostalAddress",
    "addressRegion": "Maharashtra",
    "addressCountry": "IN"
  }
}
```

### Schema Markup — Blog Post

```json
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "How I Broke the Suzuki Access 125 Record",
  "image": "https://yourwebsite.com/images/record-ride-cover.jpg",
  "author": {
    "@type": "Person",
    "name": "[Your Name]"
  },
  "publisher": {
    "@type": "Organization",
    "name": "[Your Name] Rider",
    "logo": {
      "@type": "ImageObject",
      "url": "https://yourwebsite.com/images/logo.png"
    }
  },
  "datePublished": "2025-01-01",
  "dateModified": "2025-01-01",
  "description": "The full story of how I broke the official Suzuki Access 125 record.",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://yourwebsite.com/blog/access-125-record"
  }
}
```

### Schema Markup — Video (Record Proof Video)

```json
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "Breaking the Suzuki Access 125 Record — Full Ride Video",
  "description": "Complete documentation of my record-breaking ride on Suzuki Access 125 with GPS proof.",
  "thumbnailUrl": "https://yourwebsite.com/images/record-video-thumb.jpg",
  "uploadDate": "2025-01-01",
  "contentUrl": "https://www.youtube.com/watch?v=YOURVIDEOID",
  "embedUrl": "https://www.youtube.com/embed/YOURVIDEOID",
  "author": {
    "@type": "Person",
    "name": "[Your Name]"
  }
}
```

---

## ⚡ Page Speed & Technical SEO

### Image Optimization
- Convert all images to **WebP** format
- Compress images — target under 150KB per image
- Use `loading="lazy"` on all non-hero images
- Always set `width` and `height` attributes on `<img>` tags to prevent layout shift
- Use a CDN (Cloudflare free tier works) for faster global delivery

### Performance Targets (Google Core Web Vitals)
| Metric | Target |
|---|---|
| LCP (Largest Contentful Paint) | Under 2.5 seconds |
| FID / INP (Interaction to Next Paint) | Under 200ms |
| CLS (Cumulative Layout Shift) | Under 0.1 |
| Mobile PageSpeed Score | 80+ |
| Desktop PageSpeed Score | 90+ |

### Technical Checklist
- [ ] SSL certificate installed (HTTPS) — required for SEO
- [ ] `sitemap.xml` created and submitted to Google Search Console
- [ ] `robots.txt` file configured correctly
- [ ] 404 error page designed (branded, with navigation back to homepage)
- [ ] All broken links fixed
- [ ] Mobile responsive on all screen sizes
- [ ] Google Analytics or Plausible Analytics installed
- [ ] Google Search Console verified and sitemap submitted
- [ ] Favicon set correctly (32x32 and 180x180 for Apple)
- [ ] Open Graph images sized at 1200x630px

### Sitemap Example (`sitemap.xml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url><loc>https://yourwebsite.com/</loc><priority>1.0</priority></url>
  <url><loc>https://yourwebsite.com/about</loc><priority>0.8</priority></url>
  <url><loc>https://yourwebsite.com/the-record</loc><priority>1.0</priority></url>
  <url><loc>https://yourwebsite.com/rides</loc><priority>0.9</priority></url>
  <url><loc>https://yourwebsite.com/gallery</loc><priority>0.7</priority></url>
  <url><loc>https://yourwebsite.com/vlogs</loc><priority>0.8</priority></url>
  <url><loc>https://yourwebsite.com/blog</loc><priority>0.9</priority></url>
  <url><loc>https://yourwebsite.com/sponsor</loc><priority>0.6</priority></url>
  <url><loc>https://yourwebsite.com/contact</loc><priority>0.5</priority></url>
</urlset>
```

---

## 📝 Content SEO Guidelines

### Writing for SEO (Blog & Ride Pages)

1. **Use your target keyword in the first 100 words** of every page
2. **Keyword density** — aim for 1–2% (don't stuff keywords, write naturally)
3. **Write for humans first, Google second** — authentic stories rank better than keyword-heavy fake content
4. **Use headings logically** — H1 → H2 → H3, never skip levels
5. **Add internal links** — every blog post should link to at least 2 other pages on your site
6. **Update old content** — refresh ride pages and blog posts with new info regularly (Google rewards freshness)
7. **Use location names naturally** — mentioning city names, highway numbers, landmarks helps with local/regional SEO

### Image Alt Text Examples

| ❌ Bad Alt Text | ✅ Good Alt Text |
|---|---|
| `image1.jpg` | `Solo rider on Suzuki Access 125 at Lonavala viewpoint` |
| `photo` | `Riding through desert highway in Rajasthan on scooter` |
| `bike pic` | `Suzuki Access 125 parked at India Gate New Delhi during solo trip` |
| `me` | `[Your Name] wearing helmet at the start of Mumbai to Chennai solo ride` |

---

## 🤝 Sponsorship Approach Strategy

### Step 1 — Polish Your Online Presence First
Before approaching any brand, make sure your website and social media are live and looking professional. Brands Google you before responding.

### Step 2 — Build a Media Kit PDF
Create a 4–6 page PDF containing:
- Your photo and bio
- Your riding story and the record you broke
- Your content channels with stats (followers, views, engagement rate)
- What content you create (vlogs, reels, blog posts)
- What you offer sponsors (mentions, branded videos, gear display, events)
- Contact information

### Step 3 — Approach Suzuki India
**Official channels:**
- Website: `suzukimotorcycle.co.in` — use their contact/corporate form
- Email: Look for PR or Marketing department contact
- LinkedIn: Search `Suzuki Motorcycle India marketing manager`

**Social approach:**
- Tag `@SuzukiMotorcycleIndia` consistently on Instagram with your ride content
- Use hashtags: `#Access125 #SuzukiIndia #SoloRider #AccessRider`
- Create a dedicated video — *"Why I chose Access 125 and why it's record-worthy"*
- Send a DM with your media kit + website link

### Step 4 — Other Brands to Approach
| Brand Category | Example Brands |
|---|---|
| Helmets | Steelbird, Studds, SMK, Royal Enfield Helmets |
| Riding Gear | Rynox, Cramster, Mototech |
| Lubricants | Castrol, Shell, Motul |
| Action Cameras | GoPro India, Insta360 India |
| Travel / Stays | OYO, Zostel, FabHotels |
| Fuel Cards / Petrol | HPCL XtraRewards, BPCL PetroCard |
| Insurance | Acko, Digit Insurance |
| Navigation / Maps | MapmyIndia, Google Maps India |

### Step 5 — What to Say in Your Pitch Email

**Subject:** `Brand Partnership Proposal — [Your Name] | Suzuki Access 125 Record Holder | [X]K Reach`

**Body structure:**
1. One-line intro — who you are and what you broke
2. Your reach — followers, views, engagement
3. Your record — proof link (your website)
4. What you offer them specifically
5. Attach media kit
6. Clear CTA — *"I'd love to explore a collaboration. Can we schedule a 15-minute call?"*

---

## 📁 File & Folder Structure

```
/
├── public/
│   ├── favicon.ico
│   ├── og-cover.jpg          (1200x630px for social sharing)
│   ├── sitemap.xml
│   └── robots.txt
│
├── images/
│   ├── hero/
│   ├── rides/
│   ├── gallery/
│   └── profile/
│
├── pages/  (or src/app/ for Next.js)
│   ├── index.html            → Homepage
│   ├── about.html
│   ├── the-record.html
│   ├── travel-map.html
│   ├── rides/
│   │   ├── index.html        → All rides
│   │   └── [ride-name].html  → Individual ride
│   ├── gallery.html
│   ├── vlogs.html
│   ├── blog/
│   │   ├── index.html        → Blog index
│   │   └── [post-slug].html  → Blog post
│   ├── press.html
│   ├── sponsor.html
│   └── contact.html
│
├── css/
│   └── styles.css
│
├── js/
│   └── main.js
│
└── README.md                 ← This file
```

---

## 🚀 Quick Launch Checklist

- [ ] Domain registered (preferably `yourname.com` or `ridername.in`)
- [ ] Hosting set up (Hostinger, Vercel, Netlify)
- [ ] SSL certificate active (HTTPS)
- [ ] All sections built and content added
- [ ] All images compressed and alt text added
- [ ] Meta tags on every page
- [ ] Schema markup added to key pages
- [ ] Google Analytics installed
- [ ] Google Search Console verified + sitemap submitted
- [ ] Site tested on mobile and desktop
- [ ] Sponsorship / Collaborate page + Media Kit PDF ready
- [ ] Social media links connected

---

*Built with passion for the road. Every kilometer tells a story.*

> **"Miles. Records. Stories."**