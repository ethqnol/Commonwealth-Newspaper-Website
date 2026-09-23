# Documentation

This directory contains technical guides and operational documentation for the Commonwealth Newspaper website.

---

## Index

| Document | Description |
| :--- | :--- |
| **[index.html](index.html)** | Standalone documentation website for local serving and browser reading. |
| **[FIREBASE_HOSTING_GUIDE.md](FIREBASE_HOSTING_GUIDE.md)** | Step-by-step setup guide covering Firebase Console setup, `.env.local`, Firestore permissions, security rules, and deployment. |
| **[CHEATSHEET.md](CHEATSHEET.md)** | Common terminal commands and quick reference for routine tasks. |
| **[../MIGRATION.md](../MIGRATION.md)** | Data migration procedures for moving between Firebase accounts. |

---

## Serving the HTML Documentation

To serve the HTML version locally:

Using `npx serve`:
```bash
npx serve docs
```

Using Python 3:
```bash
python3 -m http.server 8080 --directory docs
```

Or open `docs/index.html` directly in any web browser.
