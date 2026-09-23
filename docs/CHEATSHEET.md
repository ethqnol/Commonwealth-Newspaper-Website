# Firebase Quick Reference

Reference for routine commands and ongoing maintenance tasks. For initial setup, refer to [FIREBASE_HOSTING_GUIDE.md](FIREBASE_HOSTING_GUIDE.md).

---

## Common Commands

### Local Development
Start the local Next.js development server:
```bash
npm run dev
```
Accessible at `http://localhost:3000`. Stop with `Ctrl + C`.

---

### Deploy Website Updates
Compile Next.js and push code updates to Firebase Hosting:
```bash
npm run build
npx firebase deploy --only hosting
```

---

### Deploy Security Rules
Update Firestore and Storage security rules:
```bash
npx firebase deploy --only firestore:rules,storage
```

---

### Full Deployment
Deploy security rules, storage configuration, and hosting together:
```bash
npx firebase deploy
```

---

## User Management

### Add an Administrator
1. Open the [Firebase Console](https://console.firebase.google.com/) and navigate to **Firestore Database**.
2. Select the `adminEmails` collection.
3. Click **Add document**.
4. Add field: `email` (string) = `user@commschool.org`.
5. On their next sign-in, the user will receive admin access to `/admin`.

### Whitelist an External Contributor
For contributors who do not possess a `@commschool.org` address:
1. Navigate to **Firestore Database** in the Firebase Console.
2. Select the `whitelistedEmails` collection.
3. Click **Add document**.
4. Add field: `email` (string) = `external-contributor@example.com`.

---

## Project Verification

### Check Active Project
```bash
npx firebase use
```

### Switch Active Project
```bash
npx firebase use <project-id>
```

### View Function Logs
```bash
npx firebase functions:log
```
Logs are also accessible in the Google Cloud Logs Explorer at `https://console.cloud.google.com/logs`.

---

## Authentication Issues

If the Firebase CLI reports expired tokens or auth errors:
```bash
npx firebase logout
npx firebase login
```
