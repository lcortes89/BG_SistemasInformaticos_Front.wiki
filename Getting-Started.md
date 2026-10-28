# 2. 🚀Getting Started

A step-by-step guide to clone, configure and run the Vue frontend on your computer.

## Requirements

- **Node.js 22 LTS** (or 20.19+, the minimum for Vite 8) and **npm**
- **Git**
- The **[backend](https://github.com/lcortes89/BG_SistemasInformaticos_Back)** running on `http://localhost:8080` (see its [Getting Started](https://github.com/lcortes89/BG_SistemasInformaticos_Back/wiki/Getting-Started))
- An editor: Visual Studio Code with the **Vue (Official)** extension

## 1. Clone the repository

```bash
git clone https://github.com/lcortes89/BG_SistemasInformaticos_Front.git
cd BG_SistemasInformaticos_Front
```

## 2. Install the dependencies

```bash
npm install
```

## 3. Configure the environment variables

```bash
cp .env.example .env
```

| Variable | Default | What it is |
| --- | --- | --- |
| `VITE_API_URL` | `http://localhost:8080/api` | Base URL of the backend REST API |
| `VITE_IDLE_MINUTES` | `15` | Minutes without activity before the admin panel closes the session |

Files ending in `.local` are in `.gitignore`. For a demo of the idle logout you can write `VITE_IDLE_MINUTES=1` in `.env.local`.

## 4. Run the app

```bash
npm run dev
```

The app opens on **http://localhost:5173**. The backend must be running, otherwise the pages show "No se pudo conectar con el servidor".

- Public website: `http://localhost:5173/`
- Administration panel: `http://localhost:5173/admin` (log in with the admin of the backend `.env`). There is no link to the panel on the public website.

## 5. Run the tests and the build

```bash
npm run test            # 691 unit and component tests (Vitest)
npm run test:coverage   # the same tests + coverage report in coverage/index.html
npm run build           # production build in dist/
```

### End-to-end tests (Playwright)

The E2E tests run against the real app (frontend + backend + database).

```bash
npx playwright install          # only the first time: downloads the browsers
cp .env.e2e.example .env.e2e.local
npm run test:e2e
```

Write in `.env.e2e.local` the admin of your backend `.env` (`E2E_ADMIN_EMAIL`, `E2E_ADMIN_PASSWORD`). Without that file, the tests that need the admin panel are skipped. **Never commit `.env.e2e.local`.**

## Scripts

| Script | What it does |
| --- | --- |
| `npm run dev` | Development server with hot reload |
| `npm run build` | Production build |
| `npm run preview` | Serves the production build |
| `npm run test` | Vitest (unit and component tests) |
| `npm run test:coverage` | Vitest + coverage report |
| `npm run test:e2e` | Playwright end-to-end tests (desktop and mobile) |

## Technologies

| Technology | Purpose |
| --- | --- |
| `vue` 3 | UI framework (Composition API, `<script setup>`) |
| `vue-router` | Navigation and route guards |
| `pinia` | Session and confirmation state |
| `axios` | HTTP client for the REST API |
| `sass` | Styles |
| `qrcode` | QR code to turn on two-step verification |
| `vite` | Development server and build |
| `vitest`, `@vue/test-utils`, `jsdom` | Unit and component tests |
| `@vitest/coverage-v8` | Coverage report |
| `@playwright/test` | End-to-end tests |

## Common problems

| Problem | Solution |
| --- | --- |
| "No se pudo conectar con el servidor" | The backend is not running, or `VITE_API_URL` is wrong |
| CORS error in the browser console | The backend only accepts `http://localhost:5173`: start Vite on that port |
| A change in `.env` does nothing | Stop `npm run dev` and start it again |
| The E2E admin tests are skipped | Create `.env.e2e.local` with the admin of the backend |
| "Please run npx playwright install" | Run `npx playwright install` once |

---

[↑ 1. 🏠Home](Home) • [3. 📋Project Management & User Stories →](Project-Management-&-User-Stories)
