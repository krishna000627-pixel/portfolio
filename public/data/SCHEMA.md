# `apps.json` Schema (Krishna Store ↔ Portfolio Website)

Both [`https://krishna000627-pixel.github.io/portfolio/`](https://krishna000627-pixel.github.io/portfolio/) and the **Krishna Store** Android app read from `public/data/apps.json`.

To add a project (via AI chat, **Krishna Store** app, or direct commit):

1. Put any images in `public/assets/uploads/<project-id>/` (e.g., `cover.jpg`, `screen-1.jpg`).
2. Append or prepend an object to `projects[]` in `public/data/apps.json`:

```json
{
  "id": "my-new-app",
  "flagship": false,
  "isNew": true,
  "title": "My New App",
  "tagline": "One-sentence hook shown on cards.",
  "category": "Android Utilities",
  "visibility": "public",
  "stats": "v1.0.0 · 24 Kotlin files",
  "repoUrl": "https://github.com/krishna000627-pixel/my-new-app",
  "stack": ["Kotlin", "Compose", "Room"],
  "summary": "2–3 sentence overview shown on the App Store detail page.",
  "howItWorks": [
    "Step 1 explaining architecture or pipeline.",
    "Step 2 explaining key feature.",
    "Step 3 explaining storage, privacy, or CI."
  ],
  "photos": [
    {
      "url": "./assets/uploads/my-new-app/cover.jpg",
      "cap": "My New App — Home",
      "wide": true
    }
  ]
}
```

Valid `category` values: `Flagships`, `AI & Research`, `Android Utilities`, `Web & Studios`, `Private Vault`.
Valid `visibility` values: `public`, `private`.

Push to `main` — GitHub Actions (`pages.yml`) redeploys the site automatically, and **Krishna Store** refreshes straight from the same JSON.
