<div align="center">

# Krishna Tiwari — Portfolio

**Android Systems · Non-Root Automation · Independent AI Safety Research**

Built and shipped entirely from a phone via **Termux + GitHub Actions CI**.

### [Live Portfolio → krishna000627-pixel.github.io/portfolio](https://krishna000627-pixel.github.io/portfolio/)

</div>

---

## Visual Preview

| Vellum Journal | CalmRead | FlowNode | TileDeck |
| :---: | :---: | :---: | :---: |
| ![Vellum Journal](public/assets/covers/vellum-hero.jpg) | ![CalmRead](public/assets/covers/calmread.jpg) | ![FlowNode](public/assets/covers/flownode.jpg) | ![TileDeck](public/assets/covers/tiledeck.jpg) |

| SwarKatha | Offline Humanizer v10 | Focus Brick | Gemini Live |
| :---: | :---: | :---: | :---: |
| ![SwarKatha](public/assets/covers/swarkatha.jpg) | ![Offline Humanizer](public/assets/covers/humanizer.jpg) | ![Focus Brick](public/assets/covers/focus-brick.jpg) | ![Gemini Live](public/assets/covers/gemini-live.jpg) |

---

## Featured Projects (Dec 2026)

- **Vellum Journal** *(New · v1.2.0)* — Tactile Kotlin + Compose journal with 3 switchable themes, 12 procedural Canvas paper textures, rich block editor, 56 prompts, Mood Orbs & 12-week Constellation, Polaroid photos & voice memos.
- **CalmRead** *(New · v1.2.4)* — Anti-algorithm RSS & bilingual (`EN ↔ HI`) Android news reader with Story Timelines, swipe Quick Take / Save, high-contrast E-Ink reader mode, and native `.epub` export.
- **QuestBlock** *(300c · 49k+ LOC)* — Gamified RPG focus ecosystem with Accessibility blocker, YouTube study gate, 30+ themes, built-in SmarterPhone launcher & Walkman player.
- **Safe in Isolation, Unsafe in Composition** *(Preprint v3.5)* — Independent LLM safety research (`DOI: 10.5281/zenodo.25164032`) showing monolithic refusal drops from **93.3%** (`112/120`) to **0.0%** (`0/100`) at decomposition depth `n = 3`.
- **FlowNode** *(110 nodes)* — Non-root Tasker/n8n-style Android automation builder using `NotificationListenerService`, `RemoteInput`, SMS triggers, and webhooks.
- **TileDeck** *(141 QS tiles)* — Modular Quick Settings power-user deck with `EssentialsEngine` and optional `WRITE_SECURE_SETTINGS` tier.
- Plus **App Hub**, **Aria Reply**, **SwarKatha**, **Offline Humanizer v10**, **Focus Brick**, **Gemini Live Voice Assistant**, **Sentinel**, **AppBoundary**, **BgBrowser (Tor)**, **GScholar**, **VideoWall**, **Notallyrevamp**, **NovelBox**, **ChargeMeter**, **LocalLift Studio**, **Kestrel Studio**, **TrustBridge Finance**, **Myne**, and a 16-project archive index.

## Built-In Features

- **Editorial Dark Obsidian UI** — `Newsreader`, `Inter`, and `JetBrains Mono` typography with responsive phone-trio and landscape gallery frames.
- **Case-Study Modals & Fullscreen Lightbox** — Architecture breakdown, keyboard-navigable gallery (`Esc`, `←`, `→`), live search, and category filter pills.
- **In-Browser Photo Studio** — Upload your own profile portrait or extra app screenshots (`localStorage`-persisted, auto-compressed, JSON export).
- **100% Self-Contained Assets** — All screenshots, research figures, and custom cover art are served directly from `public/assets/`.

## Deployment

Pushes to `main` automatically deploy `public/` to **GitHub Pages** via [`.github/workflows/pages.yml`](.github/workflows/pages.yml).

```
public/
├── index.html          # Main Editorial Dark Obsidian portfolio app
├── .nojekyll
└── assets/
    ├── *.webp          # Real Android app screenshots (QuestBlock, App Hub, Aria, etc.)
    ├── covers/         # Editorial covers & Vellum Journal hero/icon art
    └── showcase/       # QuestBlock showcases, LLM safety figures & LocalLift demos
```
