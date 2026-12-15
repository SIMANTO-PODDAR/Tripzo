# Story Detail View

**Route:** `/explore/[id]`  
**Access:** Public  
**Rendering:** Server Component (async)  
**Source:** `src/app/(pages)/explore/[id]/page.tsx`

---

## Overview

Each travel story has a dedicated detail page accessible to all visitors. The page fetches the full story document from the API, renders the story content, and shows related stories in the same travel category.

---

## Data Fetching

The page is an async Server Component. It calls an internal helper `getStory(id)` which:

1. Reads the `host` and `x-forwarded-proto` headers to construct the base URL dynamically.
2. Fetches `${baseUrl}/api/all-stories/${id}` with `cache: "no-store"`.
3. If the response status is 404, calls Next.js `notFound()` which renders the custom 404 page.
4. If the response is not OK for any other reason, throws an error which is caught by the error boundary.

---

## Page Layout

The page is divided into two main areas:

### Hero Area (two-column grid)

- **Left column:** The story's cover image in a 4:3 aspect ratio, rounded corners, full-width within the column, `loading="lazy"`.
- **Right column:** Story metadata:
  - Travel type badge (brand orange, pill shape)
  - Story title (`h1`, responsive font sizing)
  - Location (city and country joined by a comma, map pin icon)
  - Travel date (formatted as full date: "Month DD, YYYY")
  - Author name
  - "Back to Explore" button linking to `/explore`

### Story Description Section

A white card with a rounded border showing the story's full `description` text as a paragraph.

### Journey Information Section

A structured data display (`dl` with `dt`/`dd` elements) in a three-column grid showing:

- Travel Type
- Travel Date (formatted)
- Location (city and country)

### Discover More Stories Section

**Source:** `src/sections/DiscoverMoreStories.tsx`

A server-side async section component rendered below the story content. It fetches up to 6 related stories from `/api/all-stories` using the current story's `travelType` as a filter and `excludeId` to exclude the current story. The stories are rendered using `ExploreCard` with `page="discoverMoreStories"`, which suppresses the delete button.

If no related stories are found, this section is omitted entirely.

---

## Loading State

**Source:** `src/app/(pages)/explore/[id]/loading.tsx`

While the Server Component is fetching data, Next.js streams the loading skeleton to the browser. The skeleton mirrors the page layout with animated pulse placeholders for the image, title, metadata fields, and story text area.

---

## Not Found Handling

If the story ID does not correspond to a document in the `allStories` Firestore collection, the API returns HTTP 404. The `getStory` helper calls `notFound()` which triggers the `src/app/not-found.tsx` page.

---

[Back to Features](./README.md) | [Back to Documentation Root](../readme.md)
