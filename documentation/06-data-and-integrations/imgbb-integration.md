# ImgBB Integration

---

## Overview

Tripzo uses **ImgBB** as a third-party image hosting service. All story images and images uploaded for AI processing are stored on ImgBB. The resulting public image URLs are what get stored in Firestore and passed to the Gemini AI API.

ImgBB is not an officially supported Firebase service — it is a separate external service that provides free/commercial image hosting with a REST API.

---

## API Endpoint

```
POST https://api.imgbb.com/1/upload?key=<NEXT_PUBLIC_IMAGE_UPLOAD_API>
Content-Type: multipart/form-data
```

### Request Body (multipart/form-data)

| Field | Description |
|---|---|
| `image` | The image file to upload |

### Successful Response

ImgBB returns a JSON object. Only `data.url` is used by the application:

```json
{
  "data": {
    "url": "https://i.ibb.co.com/example/image.jpg",
    "display_url": "...",
    "delete_url": "...",
    ...
  },
  "success": true,
  "status": 200
}
```

The `data.url` value is stored as the `image` field in Firestore and passed as `imageUrl` to the AI API.

---

## Where Image Uploads Occur

Image uploads to ImgBB are performed **client-side** from two pages:

| Page | Route | Purpose |
| --- | --- | --- |
| Post Story | `/post-story` | Upload story cover image before Firestore write |
| AI Story Generator | `/ai-story-generator` | Upload image for Gemini story generation |
| AI Image Explorer | `/ai-image-explorer` | Upload image for Gemini image analysis |

---

## Upload Flow (all three pages)

The upload logic is consistent across all three pages:

```
1. User selects or drops an image file
2. Client validates:
   - file.type.startsWith("image/") → must be an image
   - file.size <= 5 * 1024 * 1024  → must be under 5MB
3. A local object URL is created (URL.createObjectURL) for immediate preview
4. FormData is constructed: { image: file }
5. fetch("https://api.imgbb.com/1/upload?key=<NEXT_PUBLIC_IMAGE_UPLOAD_API>", {
     method: "POST", body: formData
   })
6. On success: data.data.url is stored in component state as imageUrl
7. On failure: error toast is shown
8. Component unmount: URL.revokeObjectURL(localPreview) to prevent memory leak
```

---

## Image URL Domain

ImgBB serves images from the domain `i.ibb.co.com`. The Next.js `<Image>` component requires this domain to be declared in `next.config.ts`:

```typescript
images: {
  remotePatterns: [
    {
      hostname: "i.ibb.co.com",
      protocol: "https",
    }
  ],
}
```

If the ImgBB CDN domain changes in future, this configuration must be updated alongside it.

---

## API Key

The ImgBB API key is stored in the environment variable `NEXT_PUBLIC_IMAGE_UPLOAD_API`. It is prefixed with `NEXT_PUBLIC_` because image uploads happen from the browser (client-side), not from a server-side API route. This means the key is visible in the client-side JavaScript bundle.

---

## Image Validation Summary

| Check | Error |
| --- | --- |
| File is not an image type | "Please upload an image file" toast |
| File exceeds 5MB | "Image must be under 5MB" toast |
| Upload request fails | Error toast from ImgBB response or network failure |

---

[Back to Data and Integrations](./README.md) | [Back to Documentation Root](../readme.md)
