# Landing Page

**Route:** `/`  
**Access:** Public  
**Rendering:** Server Component  
**Source:** `src/app/page.tsx`

---

## Overview

The homepage is the primary marketing and discovery surface of the Tripzo platform. It is composed of six section components assembled in the root page file.

```tsx
// src/app/page.tsx
<Hero />
<PopularDestinations />
<AiFeatures />
<WhyShareYourJourney />
<Testimonials />
<Newsletter />
```

All section components are located in `src/sections/`. The Navbar and Footer are part of the root layout and appear on this page as on all other pages.

---

## Sections

### Hero

**Source:** `src/sections/Hero.tsx`

The hero section occupies the full viewport height (`min-h-[90vh]`). It consists of:

- A full-bleed background image (`public/hero-bg.jpg`) with a dark gradient overlay.
- A glassmorphism badge with the tagline "Explore • Share • Inspire".
- A headline: "Discover Your Next Unforgettable Journey" with the word "Unforgettable Journey" highlighted in the brand orange (`#E88429`).
- A sub-headline paragraph.
- Two CTA buttons: **Explore Destinations** (links to `/explore`) and **Share Experience** (links to `/post-story`).
- Three stat cards at the bottom: "10K+ Happy Travelers", "120+ Destinations", "4.9 Community Rating". These are static display values.
- A white SVG wave divider at the base to transition into the next section.

### Popular Destinations

**Source:** `src/sections/PopularDestinations.tsx`

Displays a curated showcase of popular travel destinations. Content is sourced from static data in `src/data/TravelData.ts`. This section is informational and does not query the Firestore database.

### AI Features

**Source:** `src/sections/AiFeatures.tsx`

Presents the two AI-powered features of the platform using a two-column card layout:

| Card | Title | Links to |
| --- | --- | --- |
| Card 1 | AI Story Generator | `/ai-story-generator` |
| Card 2 | AI Image Explorer | `/ai-image-explorer` |

Each card lists feature highlights and includes a "Try Now" link button to the corresponding protected page.

### Why Share Your Journey

**Source:** `src/sections/WhyShareYourJourney.tsx`

A value-proposition section explaining the benefits of sharing travel stories on the platform.

### Testimonials

**Source:** `src/sections/Testimonials.tsx`

Displays community testimonials in a visual card format. Data is static (not fetched from the database).

### Newsletter

**Source:** `src/sections/Newsletter.tsx`

A newsletter subscription call-to-action section. This section contains a UI form element but there is no active backend subscription handler connected to it. It serves as a visual placeholder.

---

## Shared CTA Buttons

Two reusable button components are used in the Hero and Community sections:

| Component | Source | Links to |
| --- | --- | --- |
| `ExploreDestinationsBtn` | `src/components/share/ExploreDestinationsBtn.tsx` | `/explore` |
| `ShareExperienceBtn` | `src/components/share/ShareExperienceBtn.tsx` | `/post-story` |

---

[Back to Features](./README.md) | [Back to Documentation Root](../readme.md)
