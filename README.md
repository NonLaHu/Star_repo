# Star_repo (Cosmic-Git)

[![Three.js](https://img.shields.io/badge/Three.js-WebGL-000000?logo=threedotjs&style=flat-square)](https://threejs.org/)
[![Vite](https://img.shields.io/badge/Vite-8.x-646CFF?logo=vite&logoColor=white&style=flat-square)](https://vitejs.dev/)
[![Docker](https://img.shields.io/badge/Docker-Nginx-2496ED?logo=docker&logoColor=white&style=flat-square)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

An interactive 3D cosmology visualization of Git repository history — mapping commits, branches, and contributors into stars, constellations, and galaxies rendered in WebGL with **Three.js**.

---

## Features

- **Cosmological Commit Mapping:** Transforms Git commit metadata (hash, author, branch, timestamp, additions/deletions) into 3D stars, starfields, constellations, and spiral galaxy structures (`src/features/galaxy/`).
- **Interactive 3D Exploration:** Smooth camera orbit/navigation controls paired with raycasting hover & selection (`Raycaster.js`, `StarInteraction.js`).
- **Heads-Up Display:** Real-time HUD, interactive commit tooltips, branch/author legend, and repository statistics (`src/ui/`).
- **Production-Ready Packaging:** Includes a multi-stage `Dockerfile` (Node 22 build → Nginx Alpine static serving) and GitHub Actions CI.

---

## Quick Start

### Prerequisites
- Node.js 20+ (Node 22 recommended)
- Modern WebGL-capable browser

### Local Development
```bash
git clone https://github.com/NonLaHu/Star_repo.git
cd Star_repo
npm install
npm run dev
```

### Production Build
```bash
npm run build
npm run preview
```

### Run with Docker
```bash
docker build -t star-repo .
docker run -p 8080:80 star-repo
```

---

## Project Structure

```text
Star_repo/
├── Dockerfile                    # Multi-stage Node 22 + Nginx Alpine image
├── package.json                  # Vite & Three.js configuration
├── vite.config.js
└── src/
    ├── index.html                # App entrypoint (Cosmic-Git)
    ├── main.js                   # Bootstrap & initialization
    ├── data.js                   # Sample commit dataset
    ├── core/                     # App, Camera, Controls, Renderer, SceneManager
    ├── features/galaxy/          # Star, StarField, Constellation, Galaxy, galaxyMapper
    ├── git/                      # Commit model & mock commit generator
    ├── interaction/              # Raycaster & StarInteraction handlers
    ├── ui/                       # HUD, Legend, Stats, Tooltip
    └── styles/                   # Application and HUD stylesheets
```

---

## License

This project is licensed under the [MIT License](LICENSE).
