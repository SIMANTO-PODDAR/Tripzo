# AI Image Explorer

**Route:** `/ai-image-explorer`  
**Access:** Protected (authenticated users only)  
**Rendering:** Client Component  
**Source:** `src/app/(protected-pages)/ai-image-explorer/page.tsx`

---

## Overview

The AI Image Explorer allows authenticated users to upload a travel photo and receive an automatic AI-generated analysis of the image. Unlike the AI Story Generator, this feature does not require a user-supplied prompt or story length — the analysis prompt and length are fixed internally on the page and not exposed to the user.

---

## Fixed Internal Constants

The page defines two hidden constants that are sent to the API:

| Constant | Value |
| --- | --- |
| `HIDDEN_PROMPT` | `"Analyze this travel image and provide useful context including scene description, important objects, mood, location hints, and travel insights."` |
| `HIDDEN_STORY_LENGTH` | `"300-400"` |

These constants are injected as the `prompt` and `storyLength` values in the API request body along with `type: "image-analysis"`. The user does not configure them.

---

## Workflow

### Step 1: Upload a Travel Photo

The image upload area supports:

- **Drag-and-drop** — drag a file onto the upload zone.
- **Browse** — click to open a file picker.

Validation:

- File must be an image (`file.type.startsWith("image/")`).
- File must be under 5MB.

Upload process (same as AI Story Generator):

1. A local object URL is created for the preview thumbnail.
2. The file is uploaded to ImgBB.
3. On success, the returned `data.data.url` is stored as `imageUrl`.

### Step 2: Analyze

After a photo is uploaded, the user presses the "Analyze Image" button:

1. A user message is added to the chat showing the image preview.
2. An AI message placeholder with `loading: true` is appended.
3. A `POST /api/ai` request is sent with `type: "image-analysis"`:

   ```json
   {
     "imageUrl": "https://i.ibb.co.com/...",
     "prompt": "<HIDDEN_PROMPT>",
     "storyLength": "300-400",
     "type": "image-analysis"
   }
   ```

4. On success, the placeholder is updated with `analysis` text.
5. On error, the placeholder is updated with `error`.

---

## API Call

```
POST /api/ai
Content-Type: application/json

{
  "imageUrl": "https://i.ibb.co.com/...",
  "prompt": "Analyze this travel image and provide useful context...",
  "storyLength": "300-400",
  "type": "image-analysis"
}
```

Response on success:

```json
{
  "analysis": "Comprehensive image analysis text..."
}
```

See [AI API Reference](../05-api-reference/ai-api.md) for full details.

---

## Analysis Content

The Gemini model is prompted to produce a 300-400 word analysis including:

- Scene description and setting
- Important objects and elements
- Mood and atmosphere
- Location hints and context
- Travel insights and observations

---

## AI Message Rendering

Each AI analysis bubble displays:

- A Sparkles icon header.
- The analysis text as a paragraph.
- Action buttons:
  - **Copy** — copies the analysis text. Check mark confirmation for 2 seconds.
  - **Analyze Again** — reuses the same `imageUrl` to generate a new analysis.

---

## Chat Interface

The same chat pattern is used as the AI Story Generator. The chat auto-scrolls on new messages. Multiple analyses of the same or different images accumulate in the chat history.

---

## Difference from AI Story Generator

| Aspect | AI Story Generator | AI Image Explorer |
| --- | --- | --- |
| User prompt | Yes, user provides | No, fixed internally |
| Story length | Yes, user chooses | Fixed at 300-400 words |
| API `type` field | Omitted (defaults to story) | `"image-analysis"` |
| AI returns | `story` field | `analysis` field |
| Use case | Generate shareable narrative | Understand the content of a photo |

---

[Back to Features](./README.md) | [Back to Documentation Root](../readme.md)
