# My Stories

**Route:** `/my-stories`  
**Access:** Protected (authenticated users only)  
**Rendering:** Client Component (wrapped in `<Suspense>`)  
**Source:** `src/app/(protected-pages)/my-stories/page.tsx`

---

## Overview

The My Stories page allows authenticated users to view and manage the travel stories they have published. It displays only the stories belonging to the currently authenticated user, fetched from the `/api/my-stories` endpoint by passing the user's UID.

---

## Data Fetching

Fetching is managed by a `useReducer` with three action types:

| Action | Effect |
| --- | --- |
| `FETCH_START` | Sets `loading: true`, clears any previous error |
| `FETCH_SUCCESS` | Sets `loading: false`, updates `stories`, `totalPages`, `totalStories` |
| `FETCH_ERROR` | Sets `loading: false`, stores the error message |

A `useEffect` triggers a fetch whenever `user.uid` or `page` changes. The fetch is aborted via a `cancelled` flag if the component unmounts before the response arrives.

API call:

```
GET /api/my-stories?uid=<user.uid>&page=<page>&limit=6
```

The page limit on the My Stories page is **6 stories per page** (distinct from the 8-per-page limit on the Explore page).

---

## Story Grid

Stories are displayed in a 3-column responsive grid (1 col on mobile, 2 on `sm`, 3 on `lg`) using `ExploreCard` with `page="myStories"`. This activates the delete button on each card.

---

## Story Deletion

**Source:** `src/components/explore/ExploreDeleteBtn.tsx`

When `page="myStories"` is passed to `ExploreCard`, the `ExploreDeleteBtn` component is rendered on each card. The delete flow:

1. The "Delete" button opens an HeroUI `AlertDialog` confirmation modal.
2. The modal displays the story title and warns that deletion is permanent and irreversible.
3. On confirmation, the component:
   - Verifies `user.uid === story.userId`. If the IDs do not match, an "Unauthorized user" toast is shown and the operation is cancelled.
   - Calls `deleteDoc(doc(db, "allStories", storyId))` directly via the Firestore client SDK.
   - On success, shows a "Story deleted successfully!" toast and calls `window.location.reload()` to refresh the page.

The delete button is not rendered on the public Explore page (`page="explore"`) or the Discover More Stories section (`page="discoverMoreStories"`).

---

## Loading State

While `authLoading` is true or `user` is absent, skeleton placeholders are rendered. During a data fetch, skeleton cards are shown in place of the story grid.

---

## Empty State

If the user has no stories, a centered empty state is shown with:

- A book icon
- "You haven't added any stories yet."
- A "Share Your First Story" button linking to `/post-story`.

---

## Error State

If the API fetch fails, a red-bordered message is shown: "Failed to load stories. Please try again later."

---

## Pagination

Pagination controls appear below the grid when `totalPages > 1`. Changing the page scrolls the window to the top.

---

[Back to Features](./README.md) | [Back to Documentation Root](../readme.md)
