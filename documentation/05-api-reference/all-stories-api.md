# All Stories API

**Source files:**

- `src/app/api/all-stories/route.ts` — handles `GET /api/all-stories`
- `src/app/api/all-stories/[id]/route.ts` — handles `GET /api/all-stories/[id]`

---

## `GET /api/all-stories`

Retrieves a paginated, filtered, and sorted list of all published travel stories from the Firestore `allStories` collection.

### Query Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `search` | string | `""` | Keyword to match against story `title`, `location[0]` (city), or `location[1]` (country). Case-insensitive substring match. |
| `travelType` | string | `""` | Exact match against `travelType` (case-insensitive). Pass empty string or omit to return all types. |
| `last7Days` | string | `""` | Pass `"true"` to filter stories whose `travelDate` falls within the past 7 calendar days (based on server time). Any other value or omission disables this filter. |
| `sort` | string | `"oldest"` | Sorting direction. Accepted values: `"newest"` (descending by `createdAt`) or `"oldest"` (ascending by `createdAt`). |
| `page` | integer | `1` | Page number (1-indexed). Clamped to valid range. |
| `limit` | integer | `8` | Number of stories per page. |
| `excludeId` | string | `""` | A Firestore document ID to exclude from results. Used by the Discover More Stories section to exclude the currently-viewed story. |

### Processing Order

1. **Fetch all documents** — Retrieves all documents from `allStories` ordered by `createdAt` descending from Firestore.
2. **Apply search filter** — Client-side substring match on title, city, country.
3. **Apply travel type filter** — Case-insensitive equality match.
4. **Apply last 7 days filter** — Parses `travelDate` as a `Date` object and checks the range.
5. **Apply sort** — Re-sorts the in-memory result by `createdAt.seconds`. `"newest"` is descending; `"oldest"` is ascending.
6. **Apply `excludeId`** — Removes the specified document from the result set.
7. **Paginate** — Computes `totalStories`, `totalPages`, slices the array.
8. **Serialize timestamps** — Converts Firestore `Timestamp` objects to ISO strings before returning.

> **Note:** All filtering and sorting is performed in-memory on the server after fetching all documents from Firestore. There is no server-side Firestore query for search, travel type, or date range — only the initial `orderBy("createdAt", "desc")` query is sent to Firestore.

### Successful Response

**Status:** `200 OK`

```json
{
  "stories": [
    {
      "id": "abc123",
      "title": "Adventure Across Swiss Alps",
      "description": "...",
      "location": ["Zermatt", "Switzerland"],
      "travelDate": "2026-05-11",
      "travelType": "Mountain Trek",
      "image": "https://i.ibb.co.com/...",
      "userId": "uid123",
      "userName": "Sarah Johnson",
      "userEmail": "sarah.j@example.com",
      "createdAt": "2026-10-15T12:34:56.000Z"
    }
  ],
  "totalStories": 42,
  "totalPages": 6,
  "currentPage": 1
}
```

### Error Response

**Status:** `500 Internal Server Error`

```json
{
  "message": "Failed to fetch food"
}
```

> Note: The error message text is a leftover string from the original implementation and does not reflect the actual failure reason.

---

## `GET /api/all-stories/[id]`

Retrieves a single travel story document from Firestore by its document ID.

### Path Parameters

| Parameter | Type | Description |
|---|---|---|
| `id` | string | The Firestore document ID of the story to retrieve. |

### Successful Response

**Status:** `200 OK`

Returns the Firestore document data merged with its document ID:

```json
{
  "id": "abc123",
  "title": "Adventure Across Swiss Alps",
  "description": "...",
  "location": ["Zermatt", "Switzerland"],
  "travelDate": "2026-05-11",
  "travelType": "Mountain Trek",
  "image": "https://i.ibb.co.com/...",
  "userId": "uid123",
  "userName": "Sarah Johnson",
  "userEmail": "sarah.j@example.com",
  "createdAt": { "seconds": 1728987296, "nanoseconds": 0 }
}
```

> Note: The `createdAt` field in the single-story response is returned as a raw Firestore Timestamp object, not serialized to ISO string. This differs from the list endpoint where timestamps are serialized.

### Error Responses

| Status | Body | Condition |
| --- | --- | --- |
| `404 Not Found` | `{ "message": "Not found" }` | No document with the given ID exists in `allStories`. |
| `500 Internal Server Error` | `{ "message": "Failed to fetch" }` | Unexpected error reading from Firestore. |

---

[Back to API Reference](./README.md) | [Back to Documentation Root](../readme.md)
