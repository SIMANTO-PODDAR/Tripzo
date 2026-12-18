# API Reference

This section documents every Next.js API Route Handler in the Tripzo application. All routes run server-side only. Request and response shapes are verified against the route handler source code.

## Documents in this section

| Document | Endpoint(s) | Description |
| --- | --- | --- |
| [all-stories-api.md](./all-stories-api.md) | `GET /api/all-stories` and `GET /api/all-stories/[id]` | Fetch all stories with filtering, sorting, and pagination; fetch a single story by ID |
| [my-stories-api.md](./my-stories-api.md) | `GET /api/my-stories` | Fetch stories belonging to a specific user |
| [ai-api.md](./ai-api.md) | `POST /api/ai` | Dispatch to Gemini AI for story generation or image analysis |

---

[Back to Documentation Root](../readme.md)
