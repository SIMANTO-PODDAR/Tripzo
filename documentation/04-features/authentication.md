# Authentication

**Route:** `/authentication`  
**Access:** Public  
**Rendering:** Client Component  
**Source:** `src/app/(auth)/authentication/page.tsx`

---

## Overview

The authentication page handles both user registration and sign-in within a single two-column layout. Users can switch between modes using a segmented toggle. The page uses Framer Motion (`motion` package) for animated panel transitions between login and registration views.

---

## Page Layout

The page presents a two-column card:

- **Left/Right column (form side):** Renders either the `SignInForm` or `SignUpForm` based on the current `mode` state. The column position swaps based on mode using CSS ordering (`order-1`/`order-2`).
- **Right/Left column (showcase side):** Renders `AuthShowcase`, a decorative panel.

The columns animate via `motion.div` with `layout` prop and a spring transition (`stiffness: 350, damping: 32`) when the mode switches.

---

## Mode Toggle

**Source:** `src/components/auth/AuthModeToggle.tsx`

A segmented button toggle switches between `"login"` and `"register"` modes. The `AuthMode` type (`"login" | "register"`) is defined in `src/components/auth/types.ts`.

---

## Sign-In (`SignInForm`)

**Source:** `src/components/auth/SignInForm.tsx`

### Fields

- **Email** — Required. `type="email"`. Autocomplete set to `"email"`.
- **Password** — Required. Toggle visibility button (eye icon from `lucide-react` and `react-icons/bs`). Autocomplete set to `"current-password"`.

### Actions

| Action | Behavior |
| --- | --- |
| **Log In** | Calls `signInWithEmailAndPassword(auth, email, password)`. On success, shows a toast and navigates to `/profile`. On failure, shows a generic error toast. |
| **Demo login** | Pre-fills email and password with `John1@example.com` / `John1@example.com` and shows a "Demo credentials loaded!" toast. The user must still click "Log In" to authenticate. |
| **Sign in with Google** | Delegates to `GoogleSignInBtn` with `redirectTo="/profile"`. |
| **Create one** link | Switches the page mode to `"register"`. |

### Animation

The form animates in/out using `motion.div` with `AnimatePresence mode="wait"` for a smooth cross-fade and slide effect.

---

## Registration (`SignUpForm`)

**Source:** `src/components/auth/SignUpForm.tsx`

### Fields and Validation

HeroUI `TextField` components with inline `validate` callbacks are used for validation:

| Field | Rules |
| --- | --- |
| **Full Name** | Required. Minimum 3 characters. Autocomplete: `"name"`. |
| **Email** | Required. Must match regex `/^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i`. Autocomplete: `"username"`. |
| **Password** | Required. Minimum 8 characters. Must contain at least one uppercase letter, one lowercase letter, and one number. Autocomplete: `"new-password"`. |

Validation errors are displayed inline via HeroUI's `FieldError` component.

### Actions

| Action | Behavior |
| --- | --- |
| **Register** | Calls `createUserWithEmailAndPassword(auth, email, password)`. If successful, calls `updateProfile(auth.currentUser, { displayName: name })` to set the display name, shows a welcome toast, and navigates to `/`. |
| **Sign in with Google** | Delegates to `GoogleSignInBtn` with `redirectTo="/"`. |
| **Log in** link | Switches the page mode to `"login"`. |

### Firebase Error Mapping

| Firebase Error Code | User Message |
| --- | --- |
| `auth/email-already-in-use` | "This email is already registered." |
| `auth/weak-password` | "Password is too weak. Please use a stronger password." |
| `auth/invalid-email` | "Please enter a valid email address." |
| `auth/network-request-failed` | "Network error. Please check your connection." |
| (other) | "Something went wrong. Please try again." |

---

## Google OAuth (`GoogleSignInBtn`)

**Source:** `src/components/share/GoogleSignInBtn.tsx`

- Uses `signInWithPopup(auth, new GoogleAuthProvider())`.
- A loading state prevents duplicate clicks during the popup.
- `redirectTo` prop controls the post-auth navigation target (defaults to `/profile`).

### Firebase Error Mapping

| Firebase Error Code | User Message |
| --- | --- |
| `auth/popup-closed-by-user` | "Sign-in was cancelled." |
| `auth/popup-blocked` | "Popup was blocked. Please allow popups for this site." |
| `auth/account-exists-with-different-credential` | "An account already exists with the same email address." |
| `auth/network-request-failed` | "Network error. Please check your connection." |
| (other) | "Google sign-in failed. Please try again." |

---

## Sign-Out

**Source:** `src/sections/Navbar.tsx`

The "Logout" button in the Navbar calls `signOut(auth)`, shows a success toast, and redirects to `/`.

---

## Post-Authentication Behavior

After successful authentication the user is redirected based on the flow:

| Flow | Redirect Destination |
| --- | --- |
| Email/password sign-in | `/profile` |
| Google sign-in (from login form) | `/profile` |
| Registration | `/` (homepage) |
| Google sign-in (from registration form) | `/` |

---

[Back to Features](./README.md) | [Back to Documentation Root](../readme.md)
