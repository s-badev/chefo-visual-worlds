# 📸 CHEFO — Visual Worlds · Real Places. Endless Worlds.

<p>
  <a href="https://chefo-visual-worlds.vercel.app/">
    <img src="https://img.shields.io/badge/Live%20Demo-Open%20Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
  </a>
</p>

[![TanStack Start](https://img.shields.io/badge/TanStack%20Start-SSR-1B2832)](#-technology-stack)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](#-technology-stack)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?logo=typescript&logoColor=white)](#-technology-stack)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)](#-technology-stack)
[![Vite](https://img.shields.io/badge/Vite-Build-646CFF?logo=vite&logoColor=white)](#-technology-stack)
[![Vitest](https://img.shields.io/badge/Vitest-699%20tests%20passing-6E9F18?logo=vitest&logoColor=white)](#-tests-and-verification)
[![Languages](https://img.shields.io/badge/Languages-BG%20%2F%20EN-34514C)](#-site-map)
[![Vercel](https://img.shields.io/badge/Vercel-Deployed-000000?logo=vercel&logoColor=white)](#-deployment)
[![AI Assisted](https://img.shields.io/badge/AI-Assisted%20Development-7C3AED)](#-ai-assisted-workflow)
[![Status](https://img.shields.io/badge/Status-Live-brightgreen)](#-project-status)

**CHEFO — Visual Worlds** is the personal portfolio of **Stefan Badev (Chefo)**. It brings together **original travel photography** and **AI-generated visual stories** in a bilingual, server-rendered web application.

The photography archive documents places Stefan has visited, from the Bulgarian Black Sea coast to Paris and Istanbul. In the AI collections he steps into the frame as the recurring subject, taking on different characters across historical eras, professions, cinematic scenes and destinations around the world.

![Panoramic collage of Sofia, Paris, Burgas, Sunny Beach, Bodrum and Tunisia](public/covers/photography-journey-cover-1200.webp)

*The Photography cover combines six destinations in one panoramic collage.*

The site is bilingual (Bulgarian and English); the code and this documentation are English-friendly for technical review.

---

## 🌐 Live Demo

| Page              | Bulgarian                                              | English                                                   |
| ----------------- | ------------------------------------------------------ | --------------------------------------------------------- |
| Home              | https://chefo-visual-worlds.vercel.app/                | https://chefo-visual-worlds.vercel.app/en/                |
| Photography       | https://chefo-visual-worlds.vercel.app/photography/    | https://chefo-visual-worlds.vercel.app/en/photography/    |
| AI Worlds         | https://chefo-visual-worlds.vercel.app/ai-worlds/      | https://chefo-visual-worlds.vercel.app/en/ai-worlds/      |
| About             | https://chefo-visual-worlds.vercel.app/about           | https://chefo-visual-worlds.vercel.app/en/about           |

---

## 🖼️ Preview

### Sunny Beach · Today and 100 years later

![Sunny Beach at dusk, with today’s coastline on the left and an AI interpretation a century later on the right](docs/previews/sunny-beach.webp)

[Sunny Beach today · phone photograph](public/hero/sunny-beach-real-hero.webp) · [Sunny Beach, 100 years later · AI interpretation](public/hero/sunny-beach-ai-future-hero-v2.webp)

### ↔️ Same Place, Another Time

![Sofia’s Largo today on the left and reimagined around 2200 on the right](docs/previews/sofia-largo.webp)

[Sofia · Largo today](public/worlds/sofia-real.webp) · [Sofia · Largo around 2200](public/worlds/sofia-ai.webp)

### Istanbul and Paris · AI interpretations

![Constantinople around 1450 on the left and Paris during the 1900 World’s Fair on the right](docs/previews/istanbul-paris.webp)

[Istanbul · Constantinople around 1450](public/worlds/istanbul-ai.webp) · [Paris · World’s Fair, 1900](public/worlds/paris-ai.webp)

---

## ✨ Highlights

* 📷 **13 travel albums** with individual covers, curated photo sequences and dedicated album pages — more than 400 photographs.
* 🗺️ **Interactive travel passport** with album previews and destination stamps.
* 🎭 **64 AI artworks in four collections of 16**, with collection pages and individual artwork pages.
* ↔️ **Same Place, Another Time** — a draggable comparison between a photograph of a real place and an AI interpretation of it in another era.
* 🏖️ **Hero: Sunny Beach 2025 vs 2126** — Stefan’s own phone photograph next to an AI vision of the same view a century later.
* 🔍 **Shared lightbox** for photographs and artworks, with zoom, pan, keyboard navigation, swipe and pinch gestures.
* 🌐 **Bulgarian and English** across navigation, routes and editorial content.
* 🌗 **Adaptive header** that probes the background beneath it and keeps contrast correct on dark and light sections.
* 📱 **Responsive layouts** with large touch targets, a mobile menu and support for reduced motion.
* 🛡️ **Editorial validation** that checks the source and the production build for forbidden working-tool wording.

---

## 🧭 Site Map

```mermaid
flowchart TD
  A[Home] --> B[Photography]
  A --> C[AI Worlds]
  A --> D[About]
  B --> E[Travel passport]
  B --> F[13 destination albums]
  B --> G[All Photos + theme filters]
  F --> H[Album page: all photos in one scroll]
  C --> I[Same Place, Another Time slider]
  C --> J[Collections]
  C --> K[All Works + collection filter]
  J --> L[Artwork page + adjacent works]
  H --> M[Lightbox]
  L --> M
  D --> N[Photo and AI portrait switch]
```

| Section         | Bulgarian       | English            | What you can explore                                                                  |
| --------------- | --------------- | ------------------ | ------------------------------------------------------------------------------------- |
| **Home**        | `/`             | `/en/`             | The opening hero, selected photo albums, featured AI works and an introduction to the creator. |
| **Photography** | `/photography/` | `/en/photography/` | Travel albums, the interactive passport and a filterable All Photos gallery.          |
| **AI Worlds**   | `/ai-worlds/`   | `/en/ai-worlds/`   | The real/AI comparison, four curated collections and the All Works gallery.           |
| **About**       | `/about`        | `/en/about`        | The story behind the project and a portrait switch between a photograph and an AI version. |

---

## 📋 Project Description

**CHEFO — Visual Worlds** answers one question: *what if the same person could walk through real places and through imagined worlds?*

The Photography section is a travel archive built from Stefan’s own photographs. The AI Worlds section keeps the same recognizable protagonist and changes everything around him: clothing, era, profession, light and place. Between the two, **Same Place, Another Time** lets a visitor drag from a real photograph to an AI interpretation of the very same location.

The design goal is a calm, cinematic digital gallery rather than a generic template: deep navy, warm cream and muted gold, editorial serif headings and photographs presented like exhibits, with photography and AI work framed in different styles.

---

## 📷 Photography

The archive is organized by destination. Each album has a cover and a curated sequence of photographs shown in one continuous scroll, with a large “next album” card and a pill-shaped back link for phones. The main Photography page offers two ways to browse:

* **Albums** — choose a destination, preview photographs from that album and open its dedicated page. As you explore destinations, the travel passport collects their stamps.
* **All Photos** — browse photographs across the archive and narrow the gallery by theme.

| Country      | Albums                                                          |
| ------------ | --------------------------------------------------------------- |
| **Bulgaria** | Sofia, Sunny Beach, Sveti Vlas, Nessebar, Burgas, Plovdiv, Rila |
| **France**   | Paris, Lyon                                                     |
| **Türkiye**  | Istanbul, Edirne, Bodrum                                        |
| **Tunisia**  | Tunisia                                                         |

---

## 🎭 AI Worlds

The AI gallery is organized into **four collections of 16 works each**. A recognizable protagonist connects the series; wardrobe, setting, lighting and composition change with the role or place.

| Collection                   | Focus                                                                                  |
| ---------------------------- | -------------------------------------------------------------------------------------- |
| **Historical Eras & Rulers** | Portraits inspired by historical figures, period clothing and symbols of power.        |
| **Professions & Roles**      | Character studies shaped by the tools, clothing and environments of different occupations. |
| **Cinema Archetypes**        | Film-inspired scenes that use light, movement and composition to suggest a larger story. |
| **Around the World**         | Portraits set across destinations, drawing on local architecture, clothing and atmosphere. |

Visitors can explore a collection in its curated order or switch to **All Works** and filter by collection. Each artwork page provides editorial context, the prompt with a copy button, and navigation to adjacent works.

---

## ↔️ Same Place, Another Time

A draggable divider reveals a real scene on one side and an AI interpretation on the other. It works with a mouse, touch or keyboard.

| Location     | Photographic scene                   | AI interpretation                                      |
| ------------ | ------------------------------------ | ------------------------------------------------------ |
| **Sofia**    | Largo Square                         | The same square reimagined in 2200.                    |
| **Istanbul** | Ortaköy on the Bosphorus             | An interpretation of Constantinople around 1450.       |
| **Paris**    | The Eiffel Tower seen from Trocadéro | Paris during the 1900 World’s Fair.                    |

In every pair the buildings and the place stay recognizable; only the era, the surroundings and the clothing change.

---

## 🖼️ Image Viewing

Photographs and artworks use a shared lightbox. Visitors can move between images, zoom in and pan around the enlarged frame. Touch controls support swiping between images and pinching to zoom; keyboard controls support browsing and closing the viewer.

The hero and the Photography cover are delivered in responsive AVIF and WebP sizes.

---

## 🏗️ Architecture

TanStack Start renders the application on the server. File-based routes connect the Bulgarian and English URLs to shared React views. Typed content modules define albums, photographs, collections and artwork records, so a future database can replace them without changing the views. Shared components provide navigation, the lightbox and the interactive comparison.

```text
chefo-visual-worlds/
|-- public/
|   |-- photos/          # Photography archive, one folder per destination
|   |-- covers/          # Responsive Photography cover images
|   |-- hero/            # Responsive hero images (AVIF + WebP)
|   |-- worlds/          # Paired images for the real/AI comparison
|   `-- background/      # AI collection backgrounds
|-- scripts/             # Development guard, editorial validation, browser checks
|-- docs/                # Album management and AI portrait guides
|-- src/
|   |-- components/      # Shared UI, galleries, lightbox, comparison controls
|   |-- content/         # Typed albums, photographs, collections and artworks
|   |-- i18n/            # Bulgarian and English messages and localized links
|   |-- routes/          # File-based routes and page metadata
|   |-- views/           # Shared page views
|   |-- test/            # Vitest suites
|   `-- server.ts        # Server entry and SSR error handling
`-- package.json
```

Key conventions:

* Bulgarian lives at root paths and English under `/en/*`; route files are thin wrappers over shared views.
* UI strings live in `src/i18n/messages.ts`; content translations live next to each item.
* Sections mark their background with `data-header-theme="dark|light"`, so the sticky header keeps correct contrast without per-page wiring.
* Albums and AI collections only reference completed items by slug.

More detail: [docs/album-management.md](docs/album-management.md) · [docs/ai-portraits.md](docs/ai-portraits.md)

---

## 🧰 Technology Stack

| Layer                          | Technology                                                  |
| ------------------------------ | ----------------------------------------------------------- |
| Web framework and routing      | TanStack Start, TanStack Router                             |
| UI and types                   | React 19, TypeScript                                        |
| Styling and build tooling      | Tailwind CSS 4, Vite                                        |
| UI primitives                  | Radix UI, shadcn/ui                                         |
| Server rendering and packaging | Nitro                                                       |
| Hosting                        | Vercel                                                      |
| Automated testing              | Vitest, Testing Library                                     |
| Project-specific validation    | Editorial checks, mobile layout checks, section navigation checks |
| Development                    | Built first in Lovable, now developed locally with VS Code, OpenAI Codex and Claude Code |

---

## 🤖 AI-Assisted Workflow

| Step            | Who does what                                                                           |
| --------------- | --------------------------------------------------------------------------------------- |
| Photography     | Stefan takes and selects every photograph in the archive                                |
| AI imagery      | Stefan directs the scenes and prompts; AI image tools generate the portraits and worlds |
| Design          | Concepts and mockups are discussed and approved by Stefan before any code is written    |
| Code            | AI coding agents implement approved designs and features from precise prompts           |
| Review and merge | Stefan reviews the result; work is merged into `main` and deployed from there          |

---

## 🚀 Local Development

You’ll need **Git**, **Node.js** and **npm**.

```bash
git clone https://github.com/s-badev/chefo-visual-worlds.git
cd chefo-visual-worlds
npm ci
npm run dev
```

Open the address printed by Vite.

### Development checkout guard

In the primary checkout, `npm run dev` runs a Git guard before Vite starts. The guard requires `main` and attempts a fast-forward-only pull when the checkout is behind `origin/main`. Linked Git worktrees skip the guard. The guard can also be bypassed in CI or with `CHEFO_SKIP_GUARD=1`.

---

## 🧪 Tests and Verification

| Check                                                | Command                      |
| ---------------------------------------------------- | ---------------------------- |
| TypeScript                                           | `npx tsc --noEmit`           |
| Test suite and editorial source validation           | `npm test -- --maxWorkers=1` |
| Production build and post-build editorial validation | `npm run build`              |
| Mobile layout review                                 | `npm run check:mobile-layout` |
| Section navigation review                            | `npm run check:section-navigation` |
| Lint                                                 | `npm run lint`               |

The test script runs an editorial source check before Vitest, then **56 test files with 699 tests**. The production build runs a separate check on its output.

---

## 🌍 Deployment

| Setting           | Value                                         |
| ----------------- | --------------------------------------------- |
| Platform          | Vercel                                        |
| Live URL          | https://chefo-visual-worlds.vercel.app/       |
| Source            | GitHub `main` branch                          |
| Build command     | `npm run build`                               |
| Backend / database | none yet                                     |

Every merge into `main` is built and published by Vercel. Photographs and artworks are served from the repository itself.

---

## 🧪 Quick Review Guide

1. **Home** — follow both primary links and check that they lead to Photography and AI Worlds.
2. **Photography** — preview several albums and confirm that the active destination, image, caption and thumbnails agree. Switch to All Photos, apply a theme filter and open a photograph.
3. **AI Worlds** — try the comparison for Sofia, Istanbul and Paris. Open a collection, navigate between artworks and filter the All Works gallery.
4. **About** — switch between the photographic and AI portrait.
5. **Responsive and bilingual review** — repeat the main paths in Bulgarian and English. Check the mobile menu, touch gestures, keyboard focus and reduced-motion behavior.

---

## ✅ Project Status

| Item                                                 | Status      |
| ---------------------------------------------------- | ----------- |
| Photography archive — 13 destination albums          | Done        |
| Travel passport and album previews                   | Done        |
| AI collections — 64 works in four collections        | Done        |
| Individual artwork pages with prompts                | Done        |
| Same Place, Another Time — Sofia, Istanbul, Paris   | Done        |
| Hero: Sunny Beach 2025 vs 2126                       | Done        |
| Shared lightbox with zoom, pan and gestures          | Done        |
| Bulgarian and English routes                         | Done        |
| Mobile layout and navigation                         | Done        |
| Editorial validation of source and build             | Done        |
| 699 automated tests                                  | Done        |
| Vercel deployment                                    | Done        |
| Admin panel, database and image upload               | Planned     |
| More AI Worlds collections                           | Planned     |

---

## ⚠️ Notes

* All photographs and AI images are Stefan’s own work and all rights are reserved; the repository is public so the code can be read and reviewed.
* Content lives in typed local arrays under `src/content/`. A future admin interface and database are described in [docs/album-management.md](docs/album-management.md); none is built yet.
* The project was started in Lovable and is still connected to it, so published Git history is not rewritten.
* No site copy explains how the images were made or what changes between frames; the pairs are meant to be felt, not explained.

---

## 🎯 Conclusion

CHEFO — Visual Worlds is a bilingual, server-rendered portfolio that treats photography and AI imagery as one exhibition: real places on one side, imagined worlds on the other, and the same recognizable face in both.

The project demonstrates typed content architecture, full-stack rendering with TanStack Start, bilingual routing, an accessible custom lightbox and comparison slider, responsive and touch-first design, automated editorial validation and a disciplined AI-assisted workflow with human review and approval at every step.

## 👤 Author

**Stefan Badev (Chefo)** — photography, AI imagery and editorial direction.

[GitHub profile](https://github.com/s-badev) · [stefan.badev@yahoo.com](mailto:stefan.badev@yahoo.com)
