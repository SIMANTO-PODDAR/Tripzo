# Firebase Integration

**Source:** `src/lib/firebase.ts`

---

## Overview

Tripzo uses two Firebase services:

- **Firebase Authentication** — manages user identity, sessions, and sign-in providers.
- **Cloud Firestore** — stores all travel story documents.

Firebase Storage is not used. Image hosting is handled externally by ImgBB.

---

## Initialization

The Firebase application is initialized in `src/lib/firebase.ts` using six environment variables:

```typescript
import { initializeApp } from 'firebase/app'
import { getAuth } from 'firebase/auth'
import { getFirestore } from 'firebase/firestore'

const firebaseConfig = {
    apiKey: process.env.NEXT_PUBLIC_FIREBASE_API_KEY,
    authDomain: process.env.NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN,
    projectId: process.env.NEXT_PUBLIC_FIREBASE_PROJECT_ID,
    storageBucket: process.env.NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET,
    messagingSenderId: process.env.NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID,
    appId: process.env.NEXT_PUBLIC_FIREBASE_APP_ID,
}

export const firebaseApp = initializeApp(firebaseConfig);
export const auth = getAuth(firebaseApp);
export const db = getFirestore(firebaseApp);
```

All six configuration variables are prefixed with `NEXT_PUBLIC_` and are available in both browser and server environments.

---

## Exported Instances

| Export | Type | Used in |
| --- | --- | --- |
| `firebaseApp` | `FirebaseApp` | Indirectly — base for `auth` and `db` |
| `auth` | `Auth` | `AuthContext`, `SignInForm`, `SignUpForm`, `GoogleSignInBtn`, `Navbar`, `ExploreDeleteBtn` |
| `db` | `Firestore` | `PostStoryPage` (write), `ExploreDeleteBtn` (delete), all API route handlers (read) |

---

## Firebase Authentication

### Sign-In Providers

Two sign-in providers are used:

- **Email/Password** — enabled via `signInWithEmailAndPassword` and `createUserWithEmailAndPassword`.
- **Google** — enabled via `signInWithPopup` with `GoogleAuthProvider`.

### Session Management

Firebase Authentication uses browser-native `IndexedDB` for persistence by default. Sessions survive page refreshes and browser restarts until the user explicitly signs out.

The `AuthProvider` component (`src/context/AuthContext.tsx`) calls `onAuthStateChanged(auth, callback)` to listen for session changes. The listener fires immediately with the current user (or `null`) and again whenever the auth state changes.

### Auth Functions Used

| Function | Import | Used in |
| --- | --- | --- |
| `onAuthStateChanged` | `firebase/auth` | `AuthContext` |
| `signInWithEmailAndPassword` | `firebase/auth` | `SignInForm` |
| `createUserWithEmailAndPassword` | `firebase/auth` | `SignUpForm` |
| `updateProfile` | `firebase/auth` | `SignUpForm` (sets display name after registration) |
| `signInWithPopup` | `firebase/auth` | `GoogleSignInBtn` |
| `GoogleAuthProvider` | `firebase/auth` | `GoogleSignInBtn` |
| `signOut` | `firebase/auth` | `Navbar` |

---

## Cloud Firestore

### Collection Structure

Tripzo uses a single Firestore collection:

| Collection | Purpose |
|---|---|
| `allStories` | Stores all published travel story documents |

No subcollections or additional collections are used.

### Firestore Operations by Location

| Location | Operation | Firestore Function |
| --- | --- | --- |
| `POST /api/all-stories` (story creation in `post-story` page) | Write | `addDoc(collection(db, "allStories"), data)` |
| `ExploreDeleteBtn` | Delete | `deleteDoc(doc(db, "allStories", storyId))` |
| `GET /api/all-stories` (route handler) | Read all | `getDocs(query(collection(db, "allStories"), orderBy("createdAt", "desc")))` |
| `GET /api/all-stories/[id]` (route handler) | Read one | `getDoc(doc(db, "allStories", id))` |
| `GET /api/my-stories` (route handler) | Read filtered | `getDocs(query(collection(db, "allStories"), where("userId", "==", uid)))` |

### Firestore Access Pattern

All read operations in API routes use the Firebase Client SDK on the server side (not the Firebase Admin SDK). The client SDK is initialized with the public configuration values, which are appropriate for server-side use within Next.js API routes because the API routes run in a Node.js environment on the server, not in the browser.

### Timestamps

Stories are written with `createdAt: Timestamp.now()` using the Firestore `Timestamp` class. When reading from the list endpoint (`/api/all-stories`), Firestore Timestamp objects are serialized to ISO strings before being returned. The single-document endpoint (`/api/all-stories/[id]`) does not perform this serialization.

---

## Required Firebase Console Configuration

To use Tripzo with a Firebase project, the following must be enabled in the Firebase Console:

1. **Authentication** → Sign-in methods:
   - Email/Password: Enabled
   - Google: Enabled (requires configuring the OAuth consent screen)

2. **Firestore Database**:
   - Create in any region.
   - Create the `allStories` collection (can be created by writing the first document).
   - Set security rules appropriate for your use case. At minimum, allow reads to all and writes/deletes only to authenticated users.

---

[Back to Data and Integrations](./README.md) | [Back to Documentation Root](../readme.md)
