# Community

**Route:** `/community`  
**Access:** Public  
**Rendering:** Server Component  
**Source:** `src/app/(pages)/community/page.tsx`

---

## Overview

The Community page is a static informational page that describes the Tripzo platform, lists social media channels, provides contact details, and states the community's values. It does not fetch dynamic data.

---

## Page Sections

### Hero

A full-width banner with a headline "Join the Tripzo Community" and two CTA buttons:

- **Explore Destinations** → `/explore`
- **Share Experience** → `/post-story`

### About Tripzo

A centered text section explaining the platform's mission. Below it, a four-card grid lists platform features:

| Feature | Description |
| --- | --- |
| Real Travel Stories | Authentic, unfiltered travel experiences |
| Share Your Journey | AI-powered story editor |
| Connect with Travelers | Meet like-minded adventurers |
| AI Powered Tools | Smart travel planning tools |

### Connect With Us

A grid of 12 social platform cards linking to the platform's social media profiles. Social platforms listed:

Instagram, Facebook, Twitter/X, YouTube, LinkedIn, TikTok, Threads, Reddit, WhatsApp, Telegram, Medium, Website.

All links are `target="_blank"` with `rel="noopener noreferrer"`.

### Contact Information

A card displaying:

- **Email:** <hello@tripzo.com> (mailto link)
- **Phone:** +880 1234-567890 (tel link)
- **Location:** Dhaka, Bangladesh

### Community Values

A four-card grid stating the community's guiding principles:

| Value | Summary |
| --- | --- |
| Authentic Experiences | Genuine, unfiltered stories |
| Respect Everyone | Inclusive and supportive space |
| Inspire Others | Share boldly, inspire freely |
| Explore Together | Travel is better when shared |

---

## Component Dependencies

| Component | Source |
| --- | --- |
| `Card`, `CardHeader`, `Button` | `@heroui/react` |
| `ExploreDestinationsBtn` | `src/components/share/ExploreDestinationsBtn.tsx` |
| `ShareExperienceBtn` | `src/components/share/ShareExperienceBtn.tsx` |

---

[Back to Features](./README.md) | [Back to Documentation Root](../readme.md)
