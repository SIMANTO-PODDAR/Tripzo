# Gemini AI Integration

**Source:** `src/lib/gemini.ts`

---

## Overview

Tripzo integrates Google Generative AI (Gemini) for AI-powered content generation. The integration uses the `@google/generative-ai` npm package. All Gemini API calls are made server-side from within the `/api/ai` Next.js route handler — the Gemini API key is never exposed to the browser.

---

## Model

All AI operations use:

```
Model: gemini-3.5-flash
```

The `GoogleGenerativeAI` client is initialized in `src/lib/gemini.ts` using the `GEMINI_API_KEY` environment variable (server-only, no `NEXT_PUBLIC_` prefix).

---

## Exported Functions

### `generateTravelStory(imageUrl, prompt, storyLength)`

Generates a travel story from an image and a user prompt.

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `imageUrl` | `string` | Publicly accessible URL of a travel photo |
| `prompt` | `string` | User's description of their travel experience |
| `storyLength` | `string` | Word count range: `"100-200"`, `"200-300"`, or `"300-400"` |

**Process:**

1. Fetches the image from `imageUrl`.
2. Converts the response to an ArrayBuffer, then to base64.
3. Detects MIME type from the URL extension (`.png`, `.webp`, `.gif` or defaults to `image/jpeg`).
4. Constructs a multimodal prompt:

   ```
   You are a professional travel writer. Based on this travel image and the user's 
   experience description, write a compelling travel story.
   
   User's experience: <prompt>
   
   Guidelines:
   - Write approximately <N>-<M> words
   - Make it personal, engaging, and descriptive
   - Include sensory details and emotions
   - Structure it as a narrative story
   - Don't include any headings or bullet points
   - Write in first person
   ```

5. Calls `model.generateContent([textPart, imagePart])` where `imagePart` is the inline base64 image data.
6. Returns `result.response.text()`.

---

### `analyzeImage(imageUrl, prompt)`

Analyzes a travel photo and generates descriptive context.

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `imageUrl` | `string` | Publicly accessible URL of a travel photo |
| `prompt` | `string` | Analysis instructions (currently always a fixed system prompt from the client) |

**Process:**
Same image fetch and base64 conversion as `generateTravelStory`. The prompt passed is used directly (it is the `HIDDEN_PROMPT` constant from the AI Image Explorer page).

Returns `result.response.text()`.

---

### `generateTravelStoryFromText(prompt, storyLength)`

Generates a travel story from text alone, without an image.

**Status:** Present in `src/lib/gemini.ts` but **not connected** to any API route or UI page. Not currently accessible to users.

---

### `chatWithTravelAI(conversationHistory, question)`

Maintains a multi-turn conversational session with the Gemini model about travel topics.

**Status:** Present in `src/lib/gemini.ts` but **not connected** to any API route or UI page. Not currently accessible to users.

---

## Multimodal Request Structure

Both active functions construct a Gemini content request in this shape:

```javascript
const contents = [
  {
    role: "user",
    parts: [
      { text: "<constructed_prompt>" },
      {
        inlineData: {
          data: "<base64_image_string>",
          mimeType: "<image/jpeg | image/png | image/webp | image/gif>"
        }
      }
    ]
  }
];

const result = await model.generateContent({ contents });
return result.response.text();
```

---

## Story Length Mapping

The `storyLength` parameter controls how word count instructions are phrased in the prompt:

| `storyLength` value | Words in prompt |
| --- | --- |
| `"100-200"` | "approximately 100-200 words" |
| `"200-300"` | "approximately 200-300 words" |
| `"300-400"` | "approximately 300-400 words" |
| (any other) | "approximately 250-350 words" |

---

## Error Handling

Errors from the Gemini API (network failures, content policy blocks, empty responses) are caught by the `/api/ai` route handler, which logs the error and returns a 500 response:

```json
{
  "error": "AI service is temporarily unavailable. Please try again later."
}
```

---

## Environment Variable

| Variable | Location | Description |
|---|---|---|
| `GEMINI_API_KEY` | `.env.local` (server-only) | API key for the Google Generative AI service. Must not have a `NEXT_PUBLIC_` prefix. |

To obtain a Gemini API key: [Google AI Studio](https://aistudio.google.com/)

---

[Back to Data and Integrations](./README.md) | [Back to Documentation Root](../readme.md)
