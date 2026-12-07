# Haikus for Codespaces

![Node.js](https://img.shields.io/badge/Node.js-JavaScript-339933)
![Express](https://img.shields.io/badge/Express-4.x-000000)
![EJS](https://img.shields.io/badge/EJS-3.x-B4CA65)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A minimal Node.js and Express web application template for demoing **GitHub Codespaces**. It serves a gallery of five Octocat-themed haikus loaded from JSON and rendered server-side with **EJS**, bundled with static assets and live-reload tooling.

> **Archived repository (2022).** Personal template copy of Microsoft's **"Haikus for Codespaces"** sample, itself derived from [Azure-Samples/nodejs-docs-hello-world](https://github.com/Azure-Samples/nodejs-docs-hello-world) ([MIT License](LICENSE) © Microsoft Corporation). Preserved as an archive from GitHub Codespaces experimentation.

## Overview

This repository captures Microsoft's lightweight Node.js starter app designed to demonstrate launching, editing, and previewing a web server inside GitHub Codespaces.

- On startup, `index.js` loads five haiku entries from `haikus.json` and exposes a single `GET /` route on `process.env.PORT` (default `3000`).
- Requests to `/` render `views/index.ejs`, displaying each haiku alongside its matching Octocat illustration served from `public/images/` and styled by `public/css/main.css`.
- No custom `.devcontainer/` definition is included, so GitHub Codespaces launches the repository with its default universal dev container image (Node.js and npm preinstalled). Upstream hosting files (`process.json` for PM2 and `web.config` for IIS / `iisnode`) remain from the Azure App Service sample.

## Features

- **Server-side EJS rendering**: `index.js` binds EJS as the view engine and passes the `haikus.json` array to `views/index.ejs` on `GET /`.
- **Static asset hosting**: Serves CSS (`public/css/main.css`) and five Octocat images (`public/images/`) via `express.static('public')`.
- **Data-driven content**: Haiku text and image filenames live in `haikus.json`, separated from HTML markup.
- **Live-reload development server**: `npm run dev` launches `nodemon` to restart the server automatically on code changes.
- **Image optimization task**: `gulpfile.js` defines a default Gulp task using `gulp-imagemin` to compress images from `raw_images/` into `public/images/`.
- **Upstream deployment descriptors**: Retains `process.json` (PM2 single-instance worker config) and `web.config` (IIS / `iisnode` URL rewrite rules).

## Architecture

```mermaid
flowchart LR
    DC["Default dev container<br/>(Node.js + npm)"] --> CS["GitHub Codespace<br/>(or local shell)"]
    CS -->|"npm start / npm run dev"| SRV["Node.js / Express server<br/>(index.js, PORT or 3000)"]
    DATA["haikus.json<br/>(5 haiku entries)"] --> SRV
    SRV -->|"res.render index"| EJS["EJS view<br/>(views/index.ejs)"]
    PUB["Static assets<br/>(public/css, public/images)"] -->|"express.static"| BROWSER["Browser<br/>(GET /)"]
    EJS -->|"HTML response"| BROWSER
```

| Component | Role |
|---|---|
| **Dev container / Codespace** | Uses GitHub Codespaces' default container image (no `.devcontainer/` file in repo) or any local Node.js shell |
| **`index.js`** | Express application configuring static middleware (`public/`), the EJS view engine, and the `GET /` route |
| **`haikus.json`** | JSON array of five `{ text, image }` objects required at server startup |
| **`views/index.ejs`** | EJS template that loops over `haikus` and outputs each image and haiku block |
| **`public/`** | Static stylesheet (`css/main.css`, dark theme with responsive breakpoint at `600px`) and Octocat artwork (`images/`) |

## Tech stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Web framework | Express (`^4.17.1`) |
| Templating | EJS (`^3.0.1`) |
| Dev server | Nodemon (`^2.0.2`) |
| Asset pipeline | Gulp (`^4.0.2`) + `gulp-imagemin` (`^7.1.0`) |
| Cloud IDE | GitHub Codespaces (default dev container) |
| Hosting / process configs | PM2 (`process.json`), IIS / `iisnode` (`web.config`) |

## Getting started

### Prerequisites

- A GitHub account with Codespaces access, **or** Node.js and npm installed locally.

### Option 1: Open in GitHub Codespaces

1. Open the repository on GitHub and select **Code → Codespaces → Create codespace on main**.
2. Once the default dev container terminal is ready, install dependencies and start the server:

```bash
npm install
npm run dev
```

3. Open the forwarded port `3000` from the **Ports** panel to preview the page.

### Option 2: Run locally with npm

```bash
git clone https://github.com/benedetto597/Template-Codespaces.git
cd Template-Codespaces
npm install
npm start          # runs node index.js on port 3000
```

For automatic restarts while editing files:

```bash
npm run dev        # runs nodemon
```

Open `http://localhost:3000` in your browser. To listen on a different port:

```bash
PORT=8080 npm start    # PowerShell: $env:PORT=8080; npm start
```

> **Note on image optimization:** `gulpfile.js` reads source images from `./raw_images/*` and writes compressed output to `./public/images`. The `raw_images/` directory is not checked into the repository; pre-optimized images are already included under `public/images/`.

## Configuration

| Variable / File | Default / Scope | Purpose |
|---|---|---|
| `PORT` | `3000` | Environment variable overriding the HTTP port in `index.js` |
| `haikus.json` | 5 entries | Content list (`text` and `image` filename) rendered on `/` |
| `process.json` | PM2 | Single-instance worker definition running `./index.js` with polling file watch |
| `web.config` | IIS / `iisnode` | URL rewrite rules routing static paths to `public/` and dynamic requests to `index.js` |
| `gulpfile.js` | Gulp 4 | Default image-minification task (`raw_images/*` → `public/images`) |

## Project structure

```text
Template-Codespaces/
├── index.js              Express server entry point (GET / and static files)
├── haikus.json           Haiku text and Octocat image metadata
├── views/
│   └── index.ejs         EJS template for the haiku gallery page
├── public/
│   ├── css/main.css      Dark theme and mobile styles
│   └── images/           Five Octocat images served statically
├── gulpfile.js           Gulp image-optimization task (gulp-imagemin)
├── process.json          PM2 process descriptor
├── web.config            IIS / iisnode configuration (Azure App Service)
├── package.json          npm scripts (start, dev) and dependencies
└── LICENSE               MIT License (Copyright Microsoft Corporation)
```

## License

[MIT License](LICENSE) © Microsoft Corporation. All rights reserved.

This repository is an archived template copy of Microsoft's "Haikus for Codespaces" sample (based on [Azure-Samples/nodejs-docs-hello-world](https://github.com/Azure-Samples/nodejs-docs-hello-world)). Original copyright and license terms belong to Microsoft Corporation as stated in [LICENSE](LICENSE).
