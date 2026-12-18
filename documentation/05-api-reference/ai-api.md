# AI API

**Source:** `src/app/api/ai/route.ts`

---

## `POST /api/ai`

Handles AI content generation requests. Supports two operation types: travel story generation from an image and text prompt, and image analysis. The operation is selected by the optional `type` field in the request body.

### Request Body

`Content-Type: application/json`

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `imageUrl` | string | **Yes** | A publicly accessible URL of the image to process. The server fetches this URL and converts the image to base64 before sending it to Gemini. |
| `prompt` | string | **Yes** | A non-empty text string. For story generation, this is the user's description of their experience. For image analysis, this is a fixed system prompt sent from the client. |
| `storyLength` | string | Conditional | Required when `type` is not `"image-analysis"`. Accepted values: `"100-200"`, `"200-300"`, `"300-400"`. |
| `type` | string | No | Pass `"image-analysis"` to run image analysis instead of story generation. Any other value or omission defaults to story generation. |

### Validation

| Check | Failure Response |
| --- | --- |
| `imageUrl` is missing or not a string | `400` `{ "error": "Invalid or missing image URL" }` |
| `prompt` is missing, not a string, or empty/whitespace | `400` `{ "error": "Invalid or missing prompt" }` |
| `GEMINI_API_KEY` environment variable is not set | `500` `{ "error": "AI service is temporarily unavailable. Please try again later." }` |
| `storyLength` is missing or not a string (story generation path only) | `400` `{ "error": "Invalid or missing story length" }` |

### Processing — Story Generation (default)

When `type` is omitted or any value other than `"image-analysis"`:

1. Calls `generateTravelStory(imageUrl, prompt, storyLength)` from `src/lib/gemini.ts`.
2. The function fetches the image from `imageUrl`, converts to base64, determines MIME type from the URL extension (defaults to `image/jpeg`; supports `.png`, `.webp`, `.gif`).
3. Constructs a Gemini prompt instructing the model to write a travel story with the specified length.
4. Calls `model.generateContent()` on the `gemini-3.5-flash` model with the image inline data and text prompt as a multimodal request.
5. Returns the generated story text.

### Processing — Image Analysis

When `type === "image-analysis"`:

1. Calls `analyzeImage(imageUrl, prompt)` from `src/lib/gemini.ts`.
2. Same image fetch and base64 conversion process.
3. Constructs a Gemini prompt instructing the model to provide a comprehensive 300-400 word analysis of scene, objects, mood, location hints, and travel insights.
4. Calls `model.generateContent()` on `gemini-3.5-flash`.
5. Returns the analysis text.

### Gemini Model

Both operations use the model identifier: **`gemini-3.5-flash`**

The API key is read from the `GEMINI_API_KEY` environment variable (server-only — no `NEXT_PUBLIC_` prefix).

### Story Length Instructions

The `storyLength` value maps to a word count instruction sent to the model:

| Value | Instruction sent to Gemini |
| --- | --- |
| `"100-200"` | Approximately 100-200 words |
| `"200-300"` | Approximately 200-300 words |
| `"300-400"` | Approximately 300-400 words |
| (any other) | Approximately 250-350 words |

### Successful Responses

**Story generation** — Status `200 OK`:

```json
{
  "story": "The train wound through the valley as the sun set behind the mountains..."
}
```

**Image analysis** — Status `200 OK`:

```json
{
  "analysis": "The photograph captures a bustling open-air market in what appears to be Southeast Asia..."
}
```

### Error Responses

| Status | Body | Condition |
| --- | --- | --- |
| `400` | `{ "error": "Invalid or missing image URL" }` | `imageUrl` validation failed |
| `400` | `{ "error": "Invalid or missing prompt" }` | `prompt` validation failed |
| `400` | `{ "error": "Invalid or missing story length" }` | `storyLength` validation failed (story path only) |
| `500` | `{ "error": "AI service is temporarily unavailable. Please try again later." }` | `GEMINI_API_KEY` not set, image fetch failed, Gemini API error, or empty response |

---

## Image Fetch Behavior

The server fetches the image from `imageUrl` using `fetch()`. MIME type is inferred from the URL:

| URL ending | MIME type used |
| --- | --- |
| `.png` | `image/png` |
| `.webp` | `image/webp` |
| `.gif` | `image/gif` |
| (all others) | `image/jpeg` (default) |

If the fetch fails (network error or non-2xx status), the API returns a 500 error.

---

## Functions Exported from `src/lib/gemini.ts`

The library exports four functions. Only two are called by the `/api/ai` route:

| Function | Called by `/api/ai`? | Description |
| --- | --- | --- |
| `generateTravelStory(imageUrl, prompt, storyLength)` | Yes | Multimodal story generation from image + text |
| `analyzeImage(imageUrl, prompt)` | Yes | Multimodal image analysis |
| `generateTravelStoryFromText(prompt, storyLength)` | No | Text-only story generation (not connected to a route or UI) |
| `chatWithTravelAI(conversationHistory, question)` | No | Conversational travel advice (not connected to a route or UI) |

---

[Back to API Reference](./README.md) | [Back to Documentation Root](../readme.md)
