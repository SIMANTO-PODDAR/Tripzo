# Explore Stories

**Route:** `/explore`  
**Access:** Public  
**Rendering:** Client Component (wrapped in `<Suspense>`)  
**Source:** `src/app/(pages)/explore/page.tsx`

---

## Overview

The Explore page is the main story discovery interface. It fetches all published travel stories from the `/api/all-stories` endpoint and displays them in a responsive card grid. Users can search, filter by travel type, filter by recent date, sort, and paginate the results. All active filters are persisted in the URL query string, making the state bookmarkable and shareable.

---

## Suspense Boundary

The page's interactive content component (`ExploreContent`) is wrapped in a `<Suspense>` boundary. The fallback renders a skeleton grid while the component initializes.

---

## Filter and Sort Controls

**Source:** `src/components/explore/ExploreFilters.tsx`

The filter bar provides four controls rendered in a `bg-gray-50/50` rounded panel above the story grid:

| Control | Type | Behavior |
| --- | --- | --- |
| **Search** | Text input | Filters by story title, city name, or country name. Applied with a **350ms debounce** to reduce unnecessary API calls while the user is typing. |
| **Travel Type** | Dropdown select | Filters to a specific travel type. Selecting "All Travel Types" (empty value) clears the filter. |
| **Last 7 Days Only** | Checkbox | When checked, filters stories whose `travelDate` falls within the past 7 days. |
| **Sort** | Dropdown select | `"Newest Stories"` (value: `"newest"`) or `"Oldest Stories"` (value: `"oldest"`). Default is `"oldest"`. |

Any change to Travel Type, Last 7 Days, or Sort immediately resets the page to 1. Search changes also reset to page 1 but are debounced.

---

## Travel Type Options

The filter dropdown contains the following options, matching the `TravelType` union type:

- Solo Travel
- Adventure
- Cultural
- Family Trip
- Couple Trip
- Mountain Trek
- Wildlife Safari

---

## URL State Synchronization

The Explore page reads initial state from `useSearchParams()` on mount and writes back to the URL using `router.replace()` on every filter or page change. This allows users to share or bookmark a specific filtered view.

Supported query parameters:

- `search`
- `travelType`
- `last7Days` (value `"true"` or omitted)
- `sort` (`"newest"` or `"oldest"`)
- `page` (omitted when page 1)

---

## Data Fetching

On every relevant filter or page change, the page calls:

```
GET /api/all-stories?search=...&travelType=...&last7Days=...&sort=...&page=...&limit=8
```

The default page limit is **8 stories per page**.

Response shape:

```json
{
  "stories": [...],
  "totalStories": 42,
  "totalPages": 6,
  "currentPage": 1
}
```

---

## Story Grid

Results are displayed in a responsive CSS grid:

- 1 column on mobile
- 2 columns on `sm` breakpoint
- 3 columns on `lg` breakpoint
- 4 columns on `xl` breakpoint

Each story is rendered by the `ExploreCard` component.

---

## Story Card (`ExploreCard`)

**Source:** `src/components/explore/ExploreCard.tsx`

Each card displays:

- Story cover image (with a hover zoom effect)
- Travel type badge (top-right overlay)
- Location (city, country) with a pin icon
- Story title (truncated to 1 line)
- Description (truncated to 2 lines)
- Author name (derived from `userName` or email prefix if no display name)
- Travel date (formatted as "DD Mon YYYY")
- A "Read Story" button linking to `/explore/[id]`

The `page` prop is set to `"explore"` when the card is used on this page, which causes `ExploreDeleteBtn` to render nothing (delete is not available on the public explore page).

---

## Pagination

**Source:** `src/components/explore/ExplorePagination.tsx`

Pagination controls are shown below the grid when `totalPages > 1`. The component receives `currentPage`, `totalPages`, and an `onPageChange` callback. Changing the page scrolls the window to the top.

---

## Loading State

While a fetch is in progress, the story grid is replaced by `ExploreCardSkeleton` components (one for each expected story slot). The skeleton component (`src/components/explore/ExploreCardSkeleton.tsx`) renders an animated pulse placeholder matching the card dimensions.

---

## Empty and Error States

| State | Display |
|---|---|
| No stories matching filters | A centered empty state with a compass icon, "No stories found" heading, and a "Clear all filters" button linking to `/explore` (resets all filters). |
| API fetch error | A red-bordered card: "Failed to load stories. Please check your internet connection or try again later." |

---

[Back to Features](./README.md) | [Back to Documentation Root](../readme.md)
