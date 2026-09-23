# Commonwealth Newspaper Website

The official online student newspaper publication for Commonwealth School. Built with Next.js, React, Tailwind CSS, and Firebase.

---

## Hosting & Deployment Documentation

Documentation for hosting, deploying, and maintaining this project on Firebase is located in the [`docs/`](docs/) directory:

- [Setup & Hosting Guide](docs/FIREBASE_HOSTING_GUIDE.md): Step-by-step setup instructions for configuring Firebase services, security rules, and hosting.
- [Cheatsheet](docs/CHEATSHEET.md): Reference commands for deploys and user management.
- [Migration Guide](MIGRATION.md): Technical details for transferring data and storage assets between Firebase projects.
- [HTML Documentation Site](docs/index.html): Standalone HTML version of the documentation that can be served locally.

---

## Local Development

### 1. Install dependencies
```bash
npm install
```

### 2. Configure environment variables
Copy `.env.example` to `.env.local` and add your Firebase configuration values:
```bash
cp .env.example .env.local
```

### 3. Start local server
```bash
npm run dev
```

The site will be available at `http://localhost:3000`.
