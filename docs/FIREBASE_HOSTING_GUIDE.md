# Firebase Setup & Hosting Guide

This guide covers the initial configuration and deployment of the Commonwealth Newspaper website on Google Firebase. It is written to be followed by student editors or maintainers without prior experience in cloud operations or JavaScript.

---

## Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Prerequisites](#2-prerequisites)
3. [Step 1: Firebase Project Setup](#step-1-firebase-project-setup)
   - [1.1 Create the Project](#11-create-the-project)
   - [1.2 Upgrade to Blaze Plan & Set Budget Alerts](#12-upgrade-to-blaze-plan--set-budget-alerts)
   - [1.3 Configure Authentication](#13-configure-authentication)
   - [1.4 Create Firestore Database](#14-create-firestore-database)
   - [1.5 Create Cloud Storage Bucket](#15-create-cloud-storage-bucket)
   - [1.6 Enable Hosting](#16-enable-hosting)
   - [1.7 Register Web Application](#17-register-web-application)
4. [Step 2: Local Project Configuration](#step-2-local-project-configuration)
   - [2.1 Install Dependencies](#21-install-dependencies)
   - [2.2 Configure Environment Variables (`.env.local`)](#22-configure-environment-variables-envlocal)
   - [2.3 Set Target Project in `.firebaserc`](#23-set-target-project-in-firebaserc)
5. [Step 3: Initial Database Records (Admin Setup)](#step-3-initial-database-records-admin-setup)
   - [3.1 Configure `adminEmails`](#31-configure-adminemails)
   - [3.2 (Optional) Configure `whitelistedEmails`](#32-optional-configure-whitelistedemails)
6. [Step 4: Deploying Security Rules & Application](#step-4-deploying-security-rules--application)
   - [4.1 Authenticate Firebase CLI](#41-authenticate-firebase-cli)
   - [4.2 Deploy Rules](#42-deploy-rules)
   - [4.3 Deploy Next.js to Firebase Hosting](#43-deploy-nextjs-to-firebase-hosting)
7. [Step 5: Verification & Initial Login](#step-5-verification--initial-login)
8. [Step 6: Custom Domain Setup](#step-6-custom-domain-setup)
9. [Step 7: Deployment Routine for Updates](#step-7-deployment-routine-for-updates)
10. [Troubleshooting](#troubleshooting)
11. [Reference & Terminology](#reference--terminology)

---

## 1. Architecture Overview

The system consists of a Next.js web application deployed to Google Firebase services:

```
+------------------------------------------------------------------------+
|                              Web Browser                               |
|                  (Readers, Authors, and Editors)                       |
+-----------------------------------+------------------------------------+
                                    |
                                    v
+------------------------------------------------------------------------+
|                            Firebase Hosting                            |
|     Next.js application running via Cloud Functions (SSR & static)     |
+-------------------+--------------------+-------------------------------+
                    |                    |
                    v                    v
+-----------------------+  +-------------------+  +----------------------+
|     Firebase Auth     |  |  Cloud Firestore  |  |    Cloud Storage     |
| Google Sign-In for    |  | Database for      |  | Asset storage for    |
| @commschool.org users |  | articles, roles   |  | cover photos, images |
+-----------------------+  +-------------------+  +----------------------+
```

- **Firebase Hosting**: Serves public static files and routes dynamic requests through Cloud Functions backend (`us-central1`).
- **Cloud Firestore**: Document database storing article content, metadata, and role permissions.
- **Cloud Storage**: Object storage bucket for article cover images and uploaded photos.
- **Firebase Authentication**: Google OAuth provider configured to allow users under `@commschool.org` (or explicitly whitelisted external addresses).

---

## 2. Prerequisites

### Tools Required
Verify the required software is installed locally:

```bash
node -v
npm -v
git --version
```

- **Node.js**: Minimum version `v20.x` or `v22.x` LTS. If missing, download from [nodejs.org](https://nodejs.org/).
- **Git**: Required for revision control. If missing, download from [git-scm.com](https://git-scm.com/).
- **Google Account**: An account with administrative access to the Firebase project (preferably a shared school organization account rather than an individual student account).

---

## Step 1: Firebase Project Setup

### 1.1 Create the Project
1. Navigate to the [Firebase Console](https://console.firebase.google.com/).
2. Click **Add project** (or **Create a project**).
3. Enter a project name (e.g., `cws-newspaper`). Note the auto-generated **Project ID** beneath the field (e.g., `cws-paper-12345`).
4. Google Analytics may be enabled or disabled according to school preference. Click **Create project** and continue to the dashboard.

### 1.2 Upgrade to Blaze Plan & Set Budget Alerts
Next.js server-side features deploy via Cloud Functions, which requires the Blaze (Pay-as-you-go) billing plan.

1. Click **Upgrade** in the lower-left corner of the console and select **Blaze**.
2. Associate a Google Cloud billing account.

#### Setting a Safety Budget Alert
To monitor usage and avoid unexpected charges:
1. Open the [Google Cloud Billing Console](https://console.cloud.google.com/billing/).
2. Select the billing account and navigate to **Budgets & alerts** -> **Create budget**.
3. Set the target budget to **$5.00**.
4. Configure email threshold notifications at 50%, 90%, and 100%.

### 1.3 Configure Authentication
1. In the Firebase Console left menu, navigate to **Build** -> **Authentication**.
2. Click **Get started**.
3. Under the **Sign-in method** tab, select **Google**.
4. Enable the provider, configure the public project name (e.g., `Commonwealth Newspaper`), select a support email, and click **Save**.

### 1.4 Create Firestore Database
1. Navigate to **Build** -> **Firestore Database**.
2. Click **Create database**.
3. Retain the database ID as `(default)`.
4. Choose a region (e.g., `us-central1` or `nam5`).
5. Under security rules, choose **Start in production mode**. Click **Create**.

### 1.5 Create Cloud Storage Bucket
1. Navigate to **Build** -> **Storage**.
2. Click **Get started**.
3. Choose **Start in production mode** and accept the default location matching your Firestore database. Click **Done**.
4. Note the bucket name shown near the top of the Storage screen (e.g., `your-project-id.firebasestorage.app`).

### 1.6 Enable Hosting
1. Navigate to **Build** -> **Hosting**.
2. Click **Get started**.
3. Complete the initialization prompt. No commands need to be executed at this screen.

### 1.7 Register Web Application
1. Click the gear icon next to **Project Overview** in the left sidebar and select **Project settings**.
2. Under the **General** tab, scroll to the **Your apps** section and click the Web icon (`</>`).
3. Enter an app nickname (e.g., `web-client`) and click **Register app**.
4. Copy the values in `firebaseConfig`:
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
From the repository root, install dependencies:
```bash
npm install
```

### 2.2 Configure Environment Variables (`.env.local`)
Create `.env.local` by copying the template:
```bash
cp .env.example .env.local
```

Open `.env.local` and populate the values using the credentials from step 1.7:
```bash
NEXT_PUBLIC_FIREBASE_API_KEY=AIzaSy...
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your-project-id.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your-project-id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your-project-id.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=123456789012
NEXT_PUBLIC_FIREBASE_APP_ID=1:123456789012:web:...
```

Note: Do not surround values with quotes or include spaces around the `=` character.

### 2.3 Set Target Project in `.firebaserc`
Edit `.firebaserc` in the project root:
```json
{
  "projects": {
    "default": "your-project-id"
  }
}
```
Replace `your-project-id` with your actual Firebase Project ID.

---

## Step 3: Initial Database Records (Admin Setup)

The application enforces role-based access:
- All users authenticating with `@commschool.org` are granted the basic `USER` role.
- The `ADMIN` role is required to write articles, upload images, and manage publications.
- Admin status is determined on login by matching the user's email against the `adminEmails` collection.

### 3.1 Configure `adminEmails`
Create the initial administrator record prior to deploying:

1. Open **Firestore Database** in the Firebase Console.
2. In the Collections pane, click **+ Start collection**.
3. Set **Collection ID** to `adminEmails`.
4. Click **Next**.
5. Set **Document ID** to **Auto-ID**.
6. Add the following field:
   - **Field name**: `email`
   - **Type**: `string`
   - **Value**: `editor@commschool.org` (your administrative email address)
7. Click **Save**.

### 3.2 (Optional) Configure `whitelistedEmails`
Users attempting to sign in with an email outside `@commschool.org` will be rejected by default. To allow an external contributor:
1. In Firestore Database, click **+ Start collection**.
2. Set **Collection ID** to `whitelistedEmails`.
3. Set **Document ID** to **Auto-ID**.
4. Add field: `email` (string) = `contributor@external.org`.
5. Click **Save**.

---

## Step 4: Deploying Security Rules & Application

### 4.1 Authenticate Firebase CLI
Sign in to the Google account associated with the Firebase project:
```bash
npx firebase login
```
A browser window will open. Authorize the CLI and return to the terminal.

Verify the active project:
```bash
npx firebase use
```

### 4.2 Deploy Rules
Security rules must be deployed before the application is deployed. Otherwise, reads and writes from the client will fail.

```bash
npx firebase deploy --only firestore:rules,storage
```

Output:
```
✔ firestore: released rules firestore.rules to cloud.firestore
✔ storage: released rules storage.rules to firebase.storage
✔ Deploy complete!
```

### 4.3 Deploy Next.js to Firebase Hosting
Deploy the Next.js application:
```bash
npx firebase deploy --only hosting
```

The CLI will:
1. Execute `next build` to compile pages and server components.
2. Package the SSR backend into Cloud Functions (`us-central1`).
3. Upload static assets to Firebase Hosting.

If prompted to enable Google APIs (such as Cloud Functions API, Cloud Build API, or Artifact Registry), enter `y` to confirm.

When complete, the terminal outputs the live URL:
```
Hosting URL: https://your-project-id.web.app
```

---

## Step 5: Verification & Initial Login

1. Open the deployment URL in a browser.
2. Click **Sign In** and authenticate using the Google account added to `adminEmails`.
3. Navigate to `/admin` or click the **Admin** link in the navigation menu.
4. Verify that the editor dashboard loads.
5. Create a draft article, set a title, slug, and category, and click **Save Article**.
6. Switch the article status to published and verify it displays on the homepage.

---

## Step 6: Custom Domain Setup

1. In the Firebase Console, go to **Build** -> **Hosting**.
2. Click **Add custom domain**.
3. Enter the target domain (e.g., `newspaper.commschool.org`).
4. Firebase will display required DNS records (A and TXT records).
5. Forward the DNS record details to the school IT department or enter them into your DNS provider.
6. Once DNS propagates, Firebase will provision an SSL certificate automatically.

---

## Step 7: Deployment Routine for Updates

When source code changes are ready to go live:

1. Test the build locally:
   ```bash
   npm run build
   ```
2. Deploy to hosting:
   ```bash
   npx firebase deploy --only hosting
   ```

To deploy rule modifications:
```bash
npx firebase deploy --only firestore:rules,storage
```

---

## Troubleshooting

### Error: Billing account not configured
Cloud Functions requires a billing account. In Firebase Console, upgrade the project to the Blaze plan.

### Error: `auth/unauthorized-domain`
If hosting on a custom domain or custom staging URL:
1. Navigate to **Authentication** -> **Settings** tab.
2. Under **Authorized domains**, click **Add domain**.
3. Enter the hostname (e.g., `newspaper.commschool.org`) and save.

### "Unauthorized account. Must use @commschool.org or be whitelisted."
The signed-in user does not end in `@commschool.org` and has not been added to the `whitelistedEmails` collection in Firestore.

### Permission Denied on Firestore or Storage writes
1. Verify that security rules have been deployed:
   ```bash
   npx firebase deploy --only firestore:rules,storage
   ```
2. Check Firestore Console to ensure the user's email exists in `adminEmails`.
3. In `users/{uid}`, confirm that the document contains `role: "ADMIN"`.

### Missing CLI dependencies
If commands return `command not found: next`:
```bash
npm install
```
Always use `npx firebase` to use the project-local CLI binary.

---

## Reference & Terminology

- **`.env.local`**: Local configuration file containing client-side credentials. Never committed to version control.
- **`.firebaserc`**: Project configuration mapping CLI aliases to target Google Cloud project IDs.
- **`firebase.json`**: Deployment specifications for rules, hosting routes, and Cloud Functions runtime regions.
- **`adminEmails`**: Firestore collection where documents contain `{ email: string }`. On login, users matching this list are granted the `ADMIN` role.
- **`whitelistedEmails`**: Firestore collection allowing specified external Google accounts to bypass the `@commschool.org` domain restriction.
