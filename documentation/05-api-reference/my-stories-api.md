# My Stories API

**Source:** `src/app/api/my-stories/route.ts`

---

## `GET /api/my-stories`

Retrieves a paginated list of travel stories belonging to a specific user, identified by their Firebase Auth UID.

### Query Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `uid` | string | — | **Yes** | The Firebase Authentication UID of the user whose stories should be returned. |
| `page` | integer | `1` | No | Page number (1-indexed). |
| `limit` | integer | `8` | No | Number of stories per page. |

> **Note on `limit` default:** The route handler defaults `limit` to `8` when no value is provided, but the My Stories page (`src/app/(protected-pages)/my-stories/page.tsx`) always sends `limit=6` explicitly.

### Processing

1. Validates that `uid` is present. Returns 400 if missing.
2. Queries Firestore `allStories` collection using `where("userId", "==", uid)`.
3. All matching documents are fetched; no server-side ordering is applied in this query.
4. Pagination is applied in-memory: `stories.slice(startIndex, endIndex)`.
5. Returns the paginated result with pagination metadata.

### Successful Response

**Status:** `200 OK`

```json
{
  "success": true,
  "stories": [
    {
      "id": "abc123",
      "title": "Solo Journey Through Iceland",
      "description": "...",
      "location": ["Reykjavik", "Iceland"],
      "travelDate": "2026-01-15",
      "travelType": "Solo Travel",
      "image": "https://i.ibb.co.com/...",
      "userId": "mno345pqr901",
      "userName": "Jessica Lee",
      "userEmail": "jessica.lee@example.com",
      "createdAt": { "seconds": 1728987296, "nanoseconds": 0 }
    }
  ],
  "totalStories": 3,
  "totalPages": 1,
  "currentPage": 1
}
```

### Error Responses

| Status | Body | Condition |
| --- | --- | --- |
| `400 Bad Request` | `{ "success": false, "message": "User ID is required." }` | The `uid` query parameter was not provided. |
| `500 Internal Server Error` | `{ "success": false, "message": "Something went wrong." }` | Unexpected error reading from Firestore. |

---

## Authorization Note

This endpoint does not verify Firebase ID tokens. Any caller who knows a valid Firebase UID can retrieve that user's stories. Access restriction is enforced only at the UI layer: the My Stories page is a protected route that requires authentication, and it always passes the currently authenticated user's UID.

---

[Back to API Reference](./README.md) | [Back to Documentation Root](../readme.md)
