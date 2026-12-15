# AI Story Generator

**Route:** `/ai-story-generator`  
**Access:** Protected (authenticated users only)  
**Rendering:** Client Component  
**Source:** `src/app/(protected-pages)/ai-story-generator/page.tsx`

---

## Overview

The AI Story Generator allows authenticated users to generate a written travel story by providing a travel photo, a text prompt describing their experience, and a desired story length. The result is displayed in a chat-like interface, and users can copy or regenerate the output.

---

## Interface Design

The page uses a chat-bubble pattern. Each generation request is tracked as a `ChatMessage` record with a type of `"user"` or `"ai"`. The chat container auto-scrolls to the latest message using a `useEffect` and `scrollTo({ behavior: "smooth" })`.

---

## Workflow

### Step 1: Upload a Travel Photo

The image upload area supports:

- **Drag-and-drop** — drag a file onto the upload zone.
- **Browse** — click to open a file picker.

Validation:

- File must be an image (`file.type.startsWith("image/")`).
- File must be under 5MB.

Upload process:

1. A local object URL is created immediately for the preview thumbnail (`URL.createObjectURL`).
2. The file is uploaded to ImgBB (`POST https://api.imgbb.com/1/upload?key=<NEXT_PUBLIC_IMAGE_UPLOAD_API>`).
3. On success, the returned `data.data.url` is stored as the `imageUrl` for use in the API call.
4. The local object URL is revoked on component unmount to prevent memory leaks.

### Step 2: Enter a Prompt

A text input accepts the user's description of their travel experience. The field displays a placeholder ("Describe your travel experience...") and a character counter.

### Step 3: Select Story Length

A dropdown allows the user to choose the approximate story length:

| Option | Word Range |
| --- | --- |
| 100-200 words | Short |
| 200-300 words | Medium |
| 300-400 words | Long |

The selected value is passed to the API as `storyLength`.

### Step 4: Generate

Clicking the "Generate Story" button (or "Regenerate" on subsequent requests):

1. A user message is appended to the chat with the image preview, prompt text, and selected story length.
2. An AI message placeholder with `loading: true` is appended.
3. A `POST /api/ai` request is made with `{ imageUrl, prompt, storyLength }` (no `type` field, so the API defaults to story generation).
4. On success, the AI message placeholder is updated with `story` and `loading: false`.
5. On error, the AI message placeholder is updated with `error` and `loading: false`.

---

## API Call

```
POST /api/ai
Content-Type: application/json

{
  "imageUrl": "https://i.ibb.co.com/...",
  "prompt": "User's description of their experience",
  "storyLength": "200-300"
}
```

Response on success:

```json
{
  "story": "Generated travel story text..."
}
```

See [AI API Reference](../05-api-reference/ai-api.md) for full details.

---

## AI Message Rendering

Each AI message bubble displays:

- A Bot icon header.
- The generated story text as a paragraph.
- Action buttons:
  - **Copy** — copies the story text to the clipboard. The icon switches to a check mark for 2 seconds as confirmation.
  - **Regenerate** — re-uses the same `imageUrl`, `prompt`, and `storyLength` from the preceding user message to generate a new story.

---

## Loading Indicator

While the API call is in progress, the AI message bubble shows a `LoaderCircle` spinner with the text "Generating your story...".

---

## Error Display

If the API call fails, the AI message bubble shows an error icon and the error message from the response or a fallback message.

---

## Types

Key types used in this feature (defined in `src/types/shared/ai.ts`):

| Type | Description |
| --- | --- |
| `ChatMessage` | `{ id, type: "user" \| "ai", content: { imageUrl?, prompt?, storyLength?, story?, analysis?, loading?, error? } }` |
| `StoryLengthOption` | `"100-200" \| "200-300" \| "300-400"` |

---

[Back to Features](./README.md) | [Back to Documentation Root](../readme.md)
