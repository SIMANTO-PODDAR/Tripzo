# Post a Story

**Route:** `/post-story`  
**Access:** Protected (authenticated users only)  
**Rendering:** Client Component  
**Source:** `src/app/(protected-pages)/post-story/page.tsx`

---

## Overview

The Post Story page allows authenticated users to create and publish a new travel story. The form collects story metadata, accepts an image upload via ImgBB, and writes the complete story document to Firestore on submission.

---

## Form Fields

The form is organized into four sections separated by horizontal rules:

### Story Details

| Field | Type | Validation |
| --- | --- | --- |
| **Story Title** | Text input | Required. Minimum 3 characters. Maximum 50 characters. A character counter is shown below the field. |
| **Story Description** | Textarea | Required. Maximum 2000 characters. A character counter is shown. |

### Location

| Field | Type | Validation |
| --- | --- | --- |
| **City** | Text input | Required. |
| **Country** | Text input | Required. |

### Travel Details

| Field | Type | Validation |
| --- | --- | --- |
| **Travel Date** | Date input | Required. `max` attribute set to today's date. An additional server-side check prevents future dates. |
| **Travel Type** | Select dropdown | Required. Options: Solo Travel, Adventure, Cultural, Family Trip, Couple Trip, Mountain Trek, Wildlife Safari. Default: "Solo Travel". |

### Story Image

| Field | Type | Validation |
|---|---|---|
| **Image** | File upload (drag-and-drop or browse) | Required. Must be an image file (`file.type.startsWith("image/")`). Maximum 5MB. |

### Your Information (read-only)

Displays the authenticated user's `displayName` and `email` from the Firebase `user` object. These are read-only fields shown for confirmation; they are not editable through this form.

---

## Image Upload Flow

1. User drops a file onto the drop zone or clicks "browse" to open a file picker.
2. Client-side validation checks the file type and size (must be image, must be under 5MB).
3. If valid, the file is uploaded via `fetch` to the ImgBB API:

   ```
   POST https://api.imgbb.com/1/upload?key=<NEXT_PUBLIC_IMAGE_UPLOAD_API>
   Content-Type: multipart/form-data
   body: { image: <file> }
   ```

4. On success, `data.data.url` is stored as `imageUrl` in component state.
5. The drop zone is replaced by a preview showing a thumbnail of the uploaded image and a green "Ready" indicator.

The upload state is managed by a boolean `uploading` flag. While uploading, the drop zone is dimmed and non-interactive, and the submit button is disabled.

---

## Form Submission

On form submit:

1. The `user` object from `useAuth()` is checked. If absent, an error toast is shown.
2. All field validations are performed client-side (title length, description length, city, country, date, travel type, image URL).
3. A future date check ensures `travelDate <= today`.
4. If all checks pass, a story document is written to Firestore:

```typescript
const storyData = {
    title: title.trim(),
    description: storyDescription.trim(),
    location: [city.trim(), country.trim()],  // [string, string] tuple
    travelDate,                               // ISO date string "YYYY-MM-DD"
    travelType,
    image: imageUrl,                          // ImgBB URL
    userId: user.uid,                         // Firebase Auth UID
    userName: user.displayName,
    userEmail: user.email,
    createdAt: Timestamp.now(),               // Firestore server timestamp
};

await addDoc(collection(db, "allStories"), storyData);
```

1. On success, a "Story shared successfully!" toast is shown and all form fields are reset to their initial values.
2. On failure, an error toast is shown.

---

## Validation Summary

| Condition | Error Message |
| --- | --- |
| User not authenticated | "You must be logged in to share a story." |
| Title < 3 or > 50 chars | "Story title must be between 3 and 50 characters." |
| Description > 2000 chars | "Description must be under 2000 characters." |
| City empty | "City is required." |
| Country empty | "Country is required." |
| No travel date | "Travel date is required." |
| Travel date in the future | "Travel date cannot be in the future." |
| No travel type | "Please select a travel type." |
| No image uploaded | "A story image is required." |
| Image > 5MB | "Image must be under 5MB." |
| Non-image file | "Please upload an image file." |

---

## Firestore Collection

Stories are written to the `allStories` collection. For the data schema, see [Data Models](../06-data-and-integrations/data-models.md).

---

[Back to Features](./README.md) | [Back to Documentation Root](../readme.md)
