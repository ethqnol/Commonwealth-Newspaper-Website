# Firebase Setup & Hosting Guide

## Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Account Options: Official School Account vs. Personal Free Account](#2-account-options-official-school-account-vs-personal-free-account)
3. [Prerequisites](#3-prerequisites)
4. [Step 1: Firebase Project Setup](#step-1-firebase-project-setup)
   - [1.1 Create the Project](#11-create-the-project)
   - [1.2 Billing Plan (Blaze vs. Spark Free Tier)](#12-billing-plan-blaze-vs-spark-free-tier)
   - [1.3 Configure Authentication](#13-configure-authentication)
   - [1.4 Create Firestore Database](#14-create-firestore-database)
   - [1.5 Create Cloud Storage Bucket (Blaze Only)](#15-create-cloud-storage-bucket-blaze-only)
   - [1.6 Enable Hosting](#16-enable-hosting)
   - [1.7 Register Web Application](#17-register-web-application)
5. [Step 2: Local Project Configuration](#step-2-local-project-configuration)
   - [2.1 Install Dependencies](#21-install-dependencies)
   - [2.2 Configure Environment Variables (`.env.local`)](#22-configure-environment-variables-envlocal)
   - [2.3 Set Target Project in `.firebaserc`](#23-set-target-project-in-firebaserc)
6. [Step 3: Disabling Image Hosting (Personal / No-Billing Setup)](#step-3-disabling-image-hosting-personal--no-billing-setup)
7. [Step 4: Initial Database Records (Admin & Whitelist Setup)](#step-4-initial-database-records-admin--whitelist-setup)
   - [4.1 Configure `adminEmails`](#41-configure-adminemails)
   - [4.2 Configure `whitelistedEmails` (Optional)](#42-configure-whitelistedemails-optional)
8. [Step 5: Deploying Security Rules & Application](#step-5-deploying-security-rules--application)
   - [5.1 Authenticate Firebase CLI](#51-authenticate-firebase-cli)
   - [5.2 Deploy Security Rules](#52-deploy-security-rules)
   - [5.3 Deploy Next.js to Firebase Hosting](#53-deploy-nextjs-to-firebase-hosting)
9. [Step 6: Verification & Initial Login](#step-6-verification--initial-login)
10. [Step 7: Custom Domain Setup](#step-7-custom-domain-setup)
11. [Step 8: Deployment Routine for Updates](#step-8-deployment-routine-for-updates)
12. [Troubleshooting](#troubleshooting)
13. [Q&A (Frequently Asked Questions)](#qa-frequently-asked-questions)
14. [Reference & Terminology](#reference--terminology)

---

## 1. Architecture Overview

The application is a Next.js web app backed by Google Firebase services (yes, we outsourced our entire backend to a DBaaS so we could spend more time arguing with TypeScript):

```
+------------------------------------------------------------------------+
|                              Web Browser                               |
|                  (Readers, Authors, and Editors)                       |
+-----------------------------------+------------------------------------+
                                    |
                                    v
+------------------------------------------------------------------------+
|                            Firebase Hosting                            |
|     Next.js application (frameworksBackend in us-central1)             |
+-------------------+--------------------+-------------------------------+
                    |                    |
                    v                    v
+-----------------------+  +-------------------+  +----------------------+
|     Firebase Auth     |  |  Cloud Firestore  |  |    Cloud Storage     |
| Google Sign-In for    |  | Database for      |  | Asset storage for    |
| @commschool.org users |  | articles, roles   |  | cover photos, images |
+-----------------------+  +-------------------+  +----------------------+
```

- **Firebase Hosting**: Serves static assets and routes Next.js requests through `frameworksBackend` (`us-central1` in `firebase.json`).
- **Cloud Firestore**: NoSQL document database storing `articles`, `users`, `adminEmails`, and `whitelistedEmails`.
- **Cloud Storage**: Object storage bucket (`articles/{slug}/...`) for cover photos and inline article images. *(Requires Blaze billing plan; can be disabled for free-tier personal setups.)*
- **Firebase Authentication**: Google OAuth provider restricted by default to `@commschool.org` accounts (plus any addresses explicitly listed in `whitelistedEmails`).

---

## 2. Account Options: Official School Account vs. Personal Free Account

Before touching the Firebase Console, decide which setup path you are using:

### Option A: Official School Account (Full Features, Billing Enabled)
- **Who has the keys:** **Adam Hinterlang** holds the account credentials for billing and setting up the project on a dedicated school Gmail account. **Ask Sol Shin** about coordinating with Adam if you need access or need billing/project changes made on the official account.
- **Plan:** Blaze (Pay-as-you-go) with a safety budget alert.
- **What works:** Everything: Firebase Hosting with `frameworksBackend` (Cloud Functions), Authentication, Firestore, and Cloud Storage (cover photos + inline image uploads).

### Option B: Personal Account Without Billing Information (Free Spark Plan)
- **Who this is for:** Anyone testing, developing, or hosting their own copy of the site on a personal Google account **without** attaching a credit card or billing account.
- **Plan:** Spark (Free).
- **What works:**
  - **Firebase Hosting (`frameworksBackend`)**: Next.js hosting via `frameworksBackend` works on the free Spark tier with no billing info.
  - **Firebase Authentication** (Google Sign-In): free.
  - **Cloud Firestore** (articles, users, admin/whitelist collections): free within generous Spark daily quotas, though the database is technically owned by Google and your queries are billed in vibes and read units.
- **What does NOT work without billing:**
  - **Firebase Cloud Storage:** Google requires a Blaze billing account to create or use a Storage bucket. Authentication, hosting, and a NoSQL database are $0, while storing a single 40KB JPEG requires a credit card because Google decided bytes in a bucket are a fucking luxury good. **Image hosting must be disabled** (see [Step 3](#step-3-disabling-image-hosting-personal--no-billing-setup)).

---

## 3. Prerequisites

### Local Tools
Verify these are installed on your machine:

```bash
node -v
npm -v
git --version
```

- **Node.js**: `v20.x` or `v22.x` LTS recommended ([nodejs.org](https://nodejs.org/)). Avoid odd-numbered releases unless you enjoy watching a C++ addon from 2017 refuse to compile.
- **Git**: Required for cloning and version control ([git-scm.com](https://git-scm.com/)).
- **Firebase CLI**: Included in `devDependencies` as `firebase-tools` (`^15.8.0`). Always invoke it with `npx firebase ...` so you use the project-pinned version rather than a stale global install.

---

## Step 1: Firebase Project Setup

### 1.1 Create the Project
1. Go to the [Firebase Console](https://console.firebase.google.com/).
2. Click **Add project** (or **Create a project**).
3. Enter a project name (e.g., `cws-paper` or `cws-newspaper-dev`).
4. Note the auto-generated **Project ID** underneath the name field (e.g., `cws-paper-12345`). Google appends a random suffix if someone else already claimed `cws-paper` for an abandoned hackathon in 2019. You will need this exact ID for `.firebaserc` and `.env.local`.
5. Google Analytics is optional; disabling it keeps setup simpler.
6. Click **Create project** and wait for provisioning to finish.

### 1.2 Billing Plan (Blaze vs. Spark Free Tier)

#### If using the Official School Account (Blaze Plan)
Cloud Storage (image hosting) requires the **Blaze (Pay-as-you-go)** plan.
1. In the Firebase Console, click **Upgrade** in the lower-left sidebar and select **Blaze**.
2. Link the school's Google Cloud billing account (managed via Adam Hinterlang; ask Sol Shin).
3. **Set a Budget Alert immediately** so you never get surprised by traffic spikes or runaway loops:
   1. Open the [Google Cloud Billing Console](https://console.cloud.google.com/billing/).
   2. Select the billing account -> **Budgets & alerts** -> **Create budget**.
   3. Scope it to your Firebase project and set the target amount to **$5.00** (for a school newspaper's traffic, normal usage stays near $0/month within free-tier allowances).
   4. Configure email alerts at **50%**, **90%**, and **100%**.

#### If using a Personal Account Without Billing (Spark Plan)
Leave the project on the **Spark (Free)** plan. Do **not** add a payment method. Skip Step 1.5 (Cloud Storage) and follow [Step 3](#step-3-disabling-image-hosting-personal--no-billing-setup) to disable image hosting.

### 1.3 Configure Authentication
1. In the left sidebar, go to **Build** -> **Authentication**.
2. Click **Get started**.
3. Under the **Sign-in method** tab, click **Google**.
4. Toggle **Enable** on.
5. Set the **Public-facing name** (e.g., `Commonwealth Newspaper`) and choose a **Support email**.
6. Click **Save**.

> **Important for Personal Accounts:** The app checks `auth` emails on login. Unless your email ends in `@commschool.org`, you must add your personal email to `whitelistedEmails` (and `adminEmails` if you want admin access) in [Step 4](#step-4-initial-database-records-admin--whitelist-setup).

### 1.4 Create Firestore Database
1. Go to **Build** -> **Firestore Database**.
2. Click **Create database**.
3. Keep the Database ID as `(default)`.
4. Select a location close to your users (e.g., `us-central1` or `nam5`; matching `us-central1` in `firebase.json` minimizes latency).
5. Choose **Start in production mode** (we will deploy the actual `firestore.rules` in Step 5). In Firebase terminology, "test mode" means "let anyone read and write everything for 30 days," and "production mode" means "reject every request until you deploy a custom rules file."
6. Click **Create**.

### 1.5 Create Cloud Storage Bucket (Blaze Only)
> **Skip this step** if you are on a personal account without billing.

1. Go to **Build** -> **Storage**.
2. Click **Get started**.
3. Choose **Start in production mode** and accept the default location matching your Firestore database.
4. Click **Done**.
5. Note the bucket name displayed at the top of the Storage tab (e.g., `your-project-id.firebasestorage.app`).

### 1.6 Enable Hosting
1. Go to **Build** -> **Hosting**.
2. Click **Get started** and click through the setup wizard (no need to run the CLI commands shown in the wizard, as this repo already has `firebase.json`).

### 1.7 Register Web Application
1. Click the gear icon next to **Project Overview** -> **Project settings**.
2. Under the **General** tab, scroll to **Your apps** and click the Web icon (`</>`).
3. Give it a nickname (e.g., `web-client`). You do not need to check "Also set up Firebase Hosting" here since `firebase.json` is already configured.
4. Click **Register app**.
5. Copy the values from the `firebaseConfig` object shown on screen:
   ```javascript
   const firebaseConfig = {
     apiKey: "...",
     authDomain: "...",
     projectId: "...",
     storageBucket: "...",
     messagingSenderId: "...",
     appId: "..."
   };
   ```

---

## Step 2: Local Project Configuration

### 2.1 Install Dependencies
From the repository root (watch as `npm install` downloads half the internet into `node_modules` just so React can render a fucking `<p>` tag):
```bash
npm install
```

### 2.2 Configure Environment Variables (`.env.local`)
Copy the example file:
```bash
cp .env.example .env.local
```

Open `.env.local` and fill in the values from Step 1.7:
```bash
NEXT_PUBLIC_FIREBASE_API_KEY=AIzaSy...
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your-project-id.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your-project-id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your-project-id.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=123456789012
NEXT_PUBLIC_FIREBASE_APP_ID=1:123456789012:web:...
```

Rules for `.env.local`:
- **No quotes** around values and **no spaces** around `=`.
- **Never commit `.env.local`** to Git (it is gitignored).
- If you are disabling image hosting (no-billing setup), leave `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=` empty or delete that line.
- Note that `NEXT_PUBLIC_*` variables are embedded at **build time** by Next.js, because JavaScript tooling enjoys making you rebuild an entire application to change a single string. If you change `.env.local`, restart `npm run dev` or re-run `npm run build` / `npx firebase deploy` for changes to take effect.

### 2.3 Set Target Project in `.firebaserc`
Open `.firebaserc` in the repository root and set `"default"` to your Firebase Project ID:
```json
{
  "projects": {
    "default": "your-project-id"
  }
}
```

---

## Step 3: Disabling Image Hosting (Personal / No-Billing Setup)

If you are setting up the site on a personal Firebase account **without billing info**, Cloud Storage is unavailable. Without disabling image hosting, the admin dashboard will try to initialize `getStorage()` and fail whenever an editor uploads a cover photo, pastes an image, or opens the Media tab.

Follow these steps to cleanly disable image hosting on the website:

### 1. Omit Storage Configuration
- In `.env.local`, leave `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` blank (or remove it).
- In `firebase.json`, remove the `"storage"` block so Firebase CLI does not try to deploy `storage.rules` to a non-existent bucket:
  ```json
  {
    "firestore": {
      "rules": "firestore.rules"
    },
    "hosting": {
      "source": ".",
      "ignore": [
        "firebase.json",
        "**/.*",
        "**/node_modules/**"
      ],
      "frameworksBackend": {
        "region": "us-central1"
      }
    }
  }
  ```

### 2. Disable Storage Initialization in `src/lib/firebase/config.ts`
In `src/lib/firebase/config.ts`, `getStorage(app)` is called inside the `try` block. Remove or comment out the `firebase/storage` import and `getStorage(app)` call, and export `storage` as `null`. Line 30 of that file literally has the comment `// triple cast because typescript and js type system cant agree on shit` above `_auth as unknown as ReturnType<typeof getAuth>`. JavaScript will also happily tell you `typeof null === "object"` if you ask it.
```ts
// import { getStorage } from "firebase/storage";
...
// _storage = getStorage(app);
export const storage = null;
```

### 3. Disable Image Upload & Media Browser Calls in `src/app/admin/page.tsx`
All image upload and Storage browsing logic lives in `src/app/admin/page.tsx`:
1. **Disable `handleImageUpload`**: Have `handleImageUpload` immediately alert `"Image hosting is disabled on this deployment."` and return `null` instead of calling `getStorage()`, `uploadBytesResumable()`, and `getDownloadURL()`.
2. **Disable `loadArticleImages` and Media tab fetches**: Return early in `loadArticleImages` instead of calling `listAll(ref(storage, ...))`, and disable or hide the **Uploaded Images / Media** tab's `listAll` / `deleteObject` calls.
3. **Hide or disable the upload UI**:
   - Remove or hide the **Cover Photo** upload dropzone (`Click to upload cover photo`) and the **Article Images** collapsible panel in the article editor.
   - In `handlePaste`, skip the clipboard image upload branch (which already carries the comment `// js clipboard api sucks who designed this garbage`; pasting an image in a browser still works roughly the same way it did in 2009).

### 4. How Articles Render Without Image Hosting
- Both `src/app/page.tsx` and `src/app/article/[slug]/page.tsx` already check `{article.coverImageUrl && (...)}` before rendering cover images, so articles without a cover photo render cleanly with no broken image icons.
- If you still want images inside an article without paying for Cloud Storage, editors can host an image elsewhere (e.g., Imgur, GitHub, or `public/images/` in the repo) and embed it directly in the article Markdown using standard syntax: `![Alt text](https://example.com/image.png)`.

---

## Step 4: Initial Database Records (Admin & Whitelist Setup)

The app enforces two-tier access control via `src/contexts/AuthContext.tsx` and `firestore.rules`:
- **Domain rule:** Users signing in with `@commschool.org` are allowed by default and assigned the `USER` role.
- **External accounts:** Non-`@commschool.org` accounts are rejected on sign-in unless their email exists in `whitelistedEmails`.
- **Admin access:** On sign-in, if the user's email exists in `adminEmails`, their `users/{uid}` document is given `role: "ADMIN"`, which is required by `firestore.rules` and `storage.rules` to create/edit/delete articles and upload images.

### 4.1 Configure `adminEmails`
1. Open **Firestore Database** in the Firebase Console.
2. Click **+ Start collection**.
3. Set **Collection ID** to `adminEmails` (exact spelling, case-sensitive).
4. Click **Next**.
5. Set **Document ID** to **Auto-ID**.
6. Add field:
   - **Field**: `email`
   - **Type**: `string`
   - **Value**: your admin Google email (e.g., `editor@commschool.org` or your personal Gmail if testing)
7. Click **Save**.

### 4.2 Configure `whitelistedEmails` (Optional)
Required if you are signing in with a personal Gmail (or any email not ending in `@commschool.org`):
1. In Firestore Database, click **+ Start collection**.
2. Set **Collection ID** to `whitelistedEmails` (exact spelling, case-sensitive).
3. Click **Next**.
4. Set **Document ID** to **Auto-ID**.
5. Add field:
   - **Field**: `email`
   - **Type**: `string`
   - **Value**: `your.personal@gmail.com`
6. Click **Save**.

> **Note:** Once at least one admin can log in, you can add/remove additional `adminEmails` and `whitelistedEmails` directly from the `/admin` dashboard UI without opening the Firebase Console.

---

## Step 5: Deploying Security Rules & Application

### 5.1 Authenticate Firebase CLI
Log in with the Google account that owns/has Editor/Owner permissions on the Firebase project:
```bash
npx firebase login
```
Verify the active project matches `.firebaserc`:
```bash
npx firebase use
```

### 5.2 Deploy Security Rules
Deploy security rules **before** using the app, otherwise client reads and writes will fail with permission errors. Firestore Security Rules is a bullshit custom DSL where you have to write `allow read: if true;` on three separate collections just so the login screen knows who is allowed to log in. If you forget to run this command, Firestore will return `Missing or insufficient permissions` with zero useful context.

- **With Cloud Storage enabled (Blaze):**
  ```bash
  npx firebase deploy --only firestore:rules,storage
  ```
- **With Image Hosting disabled (Spark / no billing):**
  ```bash
  npx firebase deploy --only firestore:rules
  ```

Expected output:
```text
✔ firestore: released rules firestore.rules to cloud.firestore
✔ storage: released rules storage.rules to firebase.storage
✔ Deploy complete!
```

### 5.3 Deploy Next.js to Firebase Hosting
```bash
npx firebase deploy --only hosting
```

`frameworksBackend` works on both Blaze and the free Spark plan. The CLI runs `next build` and deploys the Next.js app to Firebase Hosting. If prompted to enable Google Cloud APIs, type `y` and press Enter. Three enterprise Google Cloud APIs and a serverless container are involved in serving a school newspaper with a Sudoku page, which is completely insane.

When finished, the CLI prints your live URL:
```text
Hosting URL: https://your-project-id.web.app
```

---

## Step 6: Verification & Initial Login

1. Open your live URL (`https://your-project-id.web.app` or `http://localhost:3000`).
2. Click **Sign In** and log in with the Google account you added to `adminEmails` (and `whitelistedEmails` if non-`@commschool.org`).
3. Navigate to `/admin`.
4. Confirm the admin editor loads without permission errors.
5. Create a test article (title, slug, category, content), save it, publish it, and verify it appears on `/`.
6. *(Blaze only)* Upload a cover photo to verify Cloud Storage permissions and `storage.rules`.

---

## Step 7: Custom Domain Setup

1. In Firebase Console, go to **Build** -> **Hosting**.
2. Click **Add custom domain**.
3. Enter your domain (e.g., `newspaper.commschool.org`).
4. Firebase will provide DNS verification records (`TXT` and `A` records).
5. Send those records to school IT (or add them in your DNS registrar).
6. Once DNS propagates, Firebase automatically provisions and renews the SSL certificate.
7. **Don't forget Auth:** Go to **Authentication** -> **Settings** -> **Authorized domains** -> **Add domain** and add `newspaper.commschool.org`. Without this, Google Sign-In will fail with `auth/unauthorized-domain`.

---

## Step 8: Deployment Routine for Updates

Whenever code changes are ready to ship:

1. Verify the production build locally first so you catch TypeScript/Next.js errors before waiting on Cloud Build:
   ```bash
   npm run build
   ```
2. Deploy the app:
   ```bash
   npx firebase deploy --only hosting
   ```
3. If you modified `firestore.rules` or `storage.rules`, deploy rules too:
   ```bash
   npx firebase deploy --only firestore:rules,storage
   ```
   *(Or `--only firestore:rules` if image hosting is disabled.)*

---

## Troubleshooting

### `Error: Billing account not configured` / Storage fails
- You are trying to create a Cloud Storage bucket or deploy `storage.rules` on a Spark (no-billing) project.
- Either coordinate with **Adam Hinterlang** (ask **Sol Shin**) to use the official billing-enabled school account, attach a billing account, or follow [Step 3](#step-3-disabling-image-hosting-personal--no-billing-setup) to disable image hosting.

### `auth/unauthorized-domain` on Sign-In
- The domain you are visiting (e.g., a custom domain, Vercel preview URL, or `web.app` alias) is not in Firebase Auth's allowlist.
- Fix: **Firebase Console -> Authentication -> Settings -> Authorized domains -> Add domain**.

### `"Unauthorized account. Must use @commschool.org or be whitelisted."`
- Your email does not end in `@commschool.org` and is not in the `whitelistedEmails` Firestore collection.
- Fix: Add a document `{ email: "your-email@gmail.com" }` to `whitelistedEmails` in Firestore.

### `Missing or insufficient permissions` on Firestore or Storage writes
1. Verify rules were actually deployed: `npx firebase deploy --only firestore:rules` (or `firestore:rules,storage`).
2. Check that your email is in `adminEmails` in Firestore (exact lowercase match).
3. Check your user document at `users/{your-uid}` in Firestore and confirm `role` is `"ADMIN"`. (If you logged in *before* adding your email to `adminEmails`, your `users/{uid}` doc may still say `"USER"`. Sign out and sign back in, or manually change `role` to `"ADMIN"` in the Firestore Console.)

### `command not found: next` or `firebase`
- Run `npm install` in the project root.
- Always run `npx firebase ...` instead of bare `firebase ...`.

---

## Q&A (Frequently Asked Questions)

### Who has the official school Firebase account and billing credentials?
**Adam Hinterlang** has the account credentials for billing and setting up the project on the dedicated school Gmail. **Ask Sol Shin** if you need to coordinate with him.

## Why are websites built on top of shitty javscript?
I don't fucking know. The person who decided that was probably psychotic and I hope they stub their toe.

### Can I set up and run this project on a personal Google account without a credit card?
**Yes.** Firebase Hosting (`frameworksBackend`), Firebase Authentication, and Cloud Firestore all work on the free Spark plan with zero billing information. However, you **must disable image hosting** because Cloud Storage requires Blaze. See [Step 3](#step-3-disabling-image-hosting-personal--no-billing-setup).

### How much does hosting on the Blaze plan actually cost?
For a school newspaper's traffic, usually **$0.00/month** (or a few cents) because Blaze still includes the free-tier monthly quotas for Cloud Functions invocations, Firestore reads/writes, Auth, and Storage. Setting a **$5.00 budget alert** (Step 1.2) ensures you get emailed if anything unusual ever happens.

### Do I need to redeploy (`firebase deploy`) when an editor publishes or edits an article?
**No.** Articles live in Cloud Firestore, not in the Git repository. Publishing, editing, or deleting articles in `/admin` updates the live site immediately without touching the terminal. You only need to redeploy when you change **source code**, **environment variables**, or **security rules**.

### Why can't I sign in with my personal Gmail on a fresh setup?
By design, the site restricts sign-in to `@commschool.org` accounts. To allow a personal Gmail, add `{ email: "you@gmail.com" }` to the `whitelistedEmails` collection in Firestore (and to `adminEmails` if you need `/admin` access).

### I added my email to `adminEmails` in Firestore, why am I still not an admin?
Your `users/{uid}` document is only synced with `adminEmails` when you sign in (or if it was created earlier with `role: "USER"`). Sign out and sign back in, or open `users/{your-uid}` in Firestore Console and set `role` to `"ADMIN"`.

### Can I run the site locally against the production database?
You *can* by putting the production `.env.local` values on your machine, **but be careful**: any article edits or deletions you make locally will affect the live database. For development or testing new features, it's much safer to create a separate personal Spark Firebase project (with image hosting disabled if you don't have billing).

### What if I accidentally delete `.env.local`?
Nothing in Firebase is lost. Go to **Firebase Console -> Project Settings -> General -> Your apps -> Web app**, copy the `firebaseConfig` values, and recreate `.env.local` from `.env.example`.

### How do I roll back a broken deploy?
In **Firebase Console -> Build -> Hosting**, you can see previous release versions and click **Rollback** on the last working release. (For code, `git revert` and redeploy.)

### Why do I have to run `npm run build` before `npx firebase deploy`?
`npx firebase deploy --only hosting` runs `next build` automatically, so running `npm run build` locally first just catches TypeScript/React build errors in 10 seconds on your machine instead of 3 minutes into a Firebase deploy.

### What happens to `NEXT_PUBLIC_*` environment variables? Are they secret?
No. Anything prefixed with `NEXT_PUBLIC_` is bundled into client-side JavaScript so the browser can talk to Firebase. Every reader who opens DevTools can inspect your Firebase project ID and API key, which is apparently fine; actual security is enforced by `firestore.rules`, `storage.rules`, and Firebase Auth.

---

## Reference & Terminology

- **`.env.local`**: Local environment file holding your Firebase Web SDK keys. Gitignored; never committed.
- **`.env.example`**: Template showing required `NEXT_PUBLIC_FIREBASE_*` keys.
- **`.firebaserc`**: Maps the `default` CLI alias to your Firebase Project ID.
- **`firebase.json`**: Configures `firestore.rules`, `storage.rules`, and Next.js `frameworksBackend` (`us-central1`).
- **`firestore.rules` / `storage.rules`**: Server-side authorization rules enforced by Firebase.
- **`adminEmails`**: Firestore collection of `{ email: string }` documents that grant `ADMIN` role on login.
- **`whitelistedEmails`**: Firestore collection of `{ email: string }` documents allowing non-`@commschool.org` Google accounts to sign in.
