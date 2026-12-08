# Setup and Configuration

## Prerequisites

| Requirement | Minimum Version |
| --- | --- |
| Node.js | >= 18 |
| npm | >= 9 |

You also need accounts and API keys for the following external services:

- **Firebase project** (Authentication + Firestore enabled)
- **Google Gemini API key** (via Google AI Studio or Google Cloud)
- **ImgBB API key** (for image hosting)

---

## Installation

```bash
# 1. Clone the repository
git clone https://github.com/SIMANTO-PODDAR/Tripzo.git
cd Tripzo

# 2. Install dependencies
npm install
```

---

## Environment Variables

Create a file named `.env.local` in the project root (same level as `package.json`). This file is excluded from version control by `.gitignore`.

```env
# Firebase — Client-side (safe to expose to the browser)
NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_firebase_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id

# Google Gemini AI — Server-side only (never exposed to the browser)
GEMINI_API_KEY=your_gemini_api_key

# ImgBB Image Hosting — Client-side
NEXT_PUBLIC_IMAGE_UPLOAD_API=your_imgbb_api_key
```

### Environment Variable Reference

| Variable | Exposure | Service | Description |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_FIREBASE_API_KEY` | Browser | Firebase | Firebase project API key |
| `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN` | Browser | Firebase | Firebase Auth domain (e.g. `project.firebaseapp.com`) |
| `NEXT_PUBLIC_FIREBASE_PROJECT_ID` | Browser | Firebase | Firebase project ID |
| `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` | Browser | Firebase | Firebase Storage bucket URL |
| `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID` | Browser | Firebase | Firebase Cloud Messaging sender ID |
| `NEXT_PUBLIC_FIREBASE_APP_ID` | Browser | Firebase | Firebase app ID |
| `GEMINI_API_KEY` | Server only | Google Gemini | API key for the Google Generative AI SDK. Not prefixed with `NEXT_PUBLIC_` so it is never sent to the browser. Used exclusively in `src/lib/gemini.ts` and `/api/ai`. |
| `NEXT_PUBLIC_IMAGE_UPLOAD_API` | Browser | ImgBB | ImgBB API key used for image uploads from the client. |

> **Security note:** Variables prefixed with `NEXT_PUBLIC_` are embedded in the client-side JavaScript bundle and are visible to anyone who inspects the page source. Do not use this prefix for `GEMINI_API_KEY` or any other secret that should remain server-only.

---

## Firebase Project Setup

Before running the application, the Firebase project must be configured:

1. In the Firebase Console, enable **Authentication** and set up the following sign-in providers:
   - Email/Password
   - Google

2. Enable **Firestore Database** and create a collection named `allStories`. The application uses this single collection for all story documents.

3. Copy the Firebase project configuration values (available in Project Settings > Your apps) into the corresponding `NEXT_PUBLIC_FIREBASE_*` variables.

---

## Development Server

```bash
npm run dev
```

The application starts on `http://localhost:3000` by default.

---

## Available npm Scripts

| Script | Command | Description |
| --- | --- | --- |
| `dev` | `next dev` | Starts the Next.js development server with hot module replacement |
| `build` | `next build` | Builds the application for production |
| `start` | `next start` | Starts the Next.js production server (requires a prior `build`) |
| `lint` | `eslint` | Runs ESLint across the project |

---

## Production Build

```bash
# Build the production bundle
npm run build

# Start the production server
npm run start
```

The production build applies optimizations including minification, static page generation where applicable, and image optimization through the Next.js Image component.

---

## Next.js Configuration Notes

From `next.config.ts`:

- **React Compiler** is enabled (`reactCompiler: true`). This requires the `babel-plugin-react-compiler` dev dependency.
- **Remote image patterns** allow the Next.js `<Image>` component to optimize images from `https://i.ibb.co.com`. If images from other hostnames are added in future, update the `remotePatterns` array in `next.config.ts` accordingly.
- **Image quality presets** are `[75, 90]`.

---

[Back to Setup and Configuration](./README.md) | [Back to Documentation Root](../readme.md)
