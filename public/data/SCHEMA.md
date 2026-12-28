# `apps.json` Schema (Atelier ↔ Portfolio Website)

Both [`https://krishna000627-pixel.github.io/portfolio/`](https://krishna000627-pixel.github.io/portfolio/) and the **Atelier** Android app read from `public/data/apps.json`.

To add a project (via AI chat, **Atelier Studio** ZIP import, or direct commit):

1. Put any images in `public/assets/uploads/<project-id>/` (e.g., `banner.jpg`, `screen-1.jpg`).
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
  "bannerUrl": "./assets/uploads/my-new-app/banner.jpg",
  "stack": ["Kotlin", "Compose", "Room"],
  "summary": "2–3 sentence overview shown on the App Store detail page.",
  "howItWorks": [
    "Step 1 explaining architecture or pipeline.",
    "Step 2 explaining key feature.",
    "Step 3 explaining storage, privacy, or CI."
  ],
  "photos": [
    {
      "url": "./assets/uploads/my-new-app/screen-1.jpg",
      "cap": "My New App — Home",
      "wide": false
    }
  ]
}
```

- `bannerUrl` *(optional)*: 16:9 editorial cover art used ONLY as card/spotlight/hero banner in **Atelier** — never shown inside the screenshot review gallery or lightbox.
- `photos[]`: **Real app screenshots only** (no generated banners).
- **Atelier ZIP Convention**: Drop `app.json` + optional `banner.jpg`/`cover.jpg` (16:9 banner) + `screen-1.jpg`, `screen-2.jpg`, ... into one `.zip` and pick it in the Studio tab.

Valid `category` values: `Flagships`, `AI & Research`, `Android Utilities`, `Web & Studios`, `Private Vault`.
Valid `visibility` values: `public`, `private`.

Push to `main` — GitHub Actions (`pages.yml`) redeploys the site automatically, and **Atelier** refreshes straight from the same JSON.
