# Profile

**Route:** `/profile`  
**Access:** Protected (authenticated users only)  
**Rendering:** Client Component  
**Source:** `src/app/(protected-pages)/profile/page.tsx`

---

## Overview

The Profile page displays the authenticated user's account information and provides quick navigation buttons to other key areas of the platform.

---

## Displayed Information

The page reads from the Firebase `user` object provided by `useAuth()`.

| Information | Firebase Property | Fallback |
| --- | --- | --- |
| Display Name (heading) | `user.displayName` | `"Traveler"` |
| Name (info row) | `user.displayName` | `"Not added"` |
| Email | `user.email` | None (field is always present for authenticated users) |
| Profile picture | Static URL: `https://i.ibb.co.com/xSqx1TWR/User-Avatar.png` | — |

The profile picture is a fixed static image; it does not read `user.photoURL` (which would show the Google profile photo for OAuth users). This means all users see the same default avatar regardless of authentication method.

---

## Navigation Buttons

Four quick-action buttons are displayed below the profile information in a 2-column responsive grid:

| Button | Destination |
| --- | --- |
| Post Story | `/post-story` |
| My Stories | `/my-stories` |
| AI Story Generator | `/ai-story-generator` |
| AI Image Explorer | `/ai-image-explorer` |

---

## Authentication Guard

If the component renders with `user` as `null` (before the protected layout redirects), it shows a simple "Please login to view profile" message. In practice, this is a fallback — the protected layout would have already redirected an unauthenticated user before this point.

---

[Back to Features](./README.md) | [Back to Documentation Root](../readme.md)
