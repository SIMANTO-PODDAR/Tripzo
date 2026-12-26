# Deployment

---

## Live Deployment

Tripzo is deployed on **Vercel** and accessible at:

**<https://tripzo-by-simanto.vercel.app>**

---

## Platform: Vercel

Vercel is the recommended deployment platform for Next.js applications. It natively supports all Next.js features used in Tripzo including:

- App Router with Server Components
- Next.js API Route Handlers (run as serverless functions)
- Image optimization via `next/image`
- Streaming and Suspense
- Automatic CI/CD from a connected Git repository

---

## Deployment Process

### Automatic Deployment (Recommended)

1. Connect the GitHub repository to a Vercel project.
2. Vercel automatically detects Next.js and sets the build command to `next build` and the output directory to `.next`.
3. Every push to the `main` branch triggers an automatic production deployment.
4. Pull requests create preview deployments at unique URLs.

### Manual Production Build (Local)

```bash
npm run build
npm run start
```

`npm run build` runs `next build`, which:

- Type-checks the TypeScript source.
- Compiles and bundles all pages.
- Runs the React Compiler (enabled via `reactCompiler: true` in `next.config.ts`).
- Generates static pages where applicable.
- Outputs to `.next/`.

`npm run start` runs `next start`, which starts a local production server serving the `.next/` bundle. This requires the build to have completed successfully.

---

## Environment Variables in Production

All environment variables in `.env.local` must be added to the Vercel project's Environment Variables configuration (Settings > Environment Variables in the Vercel dashboard).

| Variable | Environment |
| --- | --- |
| `NEXT_PUBLIC_FIREBASE_API_KEY` | Production, Preview, Development |
| `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN` | Production, Preview, Development |
| `NEXT_PUBLIC_FIREBASE_PROJECT_ID` | Production, Preview, Development |
| `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` | Production, Preview, Development |
| `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID` | Production, Preview, Development |
| `NEXT_PUBLIC_FIREBASE_APP_ID` | Production, Preview, Development |
| `GEMINI_API_KEY` | Production, Preview, Development |
| `NEXT_PUBLIC_IMAGE_UPLOAD_API` | Production, Preview, Development |

Variables prefixed with `NEXT_PUBLIC_` are inlined into the client bundle at build time by Vercel. Server-only variables (like `GEMINI_API_KEY`) remain on the server.

> **Important:** If environment variables are added or changed after a deployment, Vercel requires a redeployment for the changes to take effect.

---

## Build Verification

Before deploying to production, run the build locally to catch any type errors or build failures:

```bash
npm run build
```

A successful build output will show:

```
✓ Compiled successfully
✓ Linting and checking validity of types
✓ Collecting page data
✓ Generating static pages
✓ Finalizing page optimization
```

---

## Serverless Function Constraints

API routes are deployed as Vercel serverless functions. Be aware of the following:

- **Cold start latency:** The first request to an API route after a period of inactivity may experience a cold start delay.
- **Execution timeout:** Vercel's default function timeout is 10 seconds on the Hobby plan. Gemini AI calls may approach this limit for large images or long prompts.
- **Memory:** Default is 1024 MB. The image fetch + base64 conversion in the AI route increases memory usage proportionally to image size.

---

## Firebase Authorized Domains

After deploying to a new domain, the domain must be added to Firebase Authentication's authorized domains list:

1. Go to Firebase Console → Authentication → Settings → Authorized domains.
2. Add the Vercel deployment domain (e.g., `tripzo-by-simanto.vercel.app`).
3. Add any custom domains if applicable.

Without this step, Google OAuth sign-in will fail with an `auth/unauthorized-domain` error.

---

[Back to Deployment](./README.md) | [Back to Documentation Root](../readme.md)
