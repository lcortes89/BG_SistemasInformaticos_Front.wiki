# 5. 🏛️Architecture

The frontend is a **Vue 3 single-page application** built with **Vite**. It is completely decoupled from the backend: it only talks to the REST API through JSON over HTTP. The code is organized in **layers**, so the views never call the API directly.

## Layers

| Layer | Responsibility | Examples |
| --- | --- | --- |
| **Views** | One per route. They put the page together with components | `SolutionsView.vue`, `AdminBrandsView.vue` |
| **Components** | Pieces of the interface grouped by feature, plus shared ones | `BrandCard.vue`, `ContactForm.vue`, `Pagination.vue` |
| **Composables** | The logic of each screen with the Composition API: state, loading, errors, filters, pagination | `useSolutions`, `useContactForm`, `useAdminCrud` |
| **Services** | Use cases: call the repository and turn the JSON into models | `BrandService`, `AdminContactService` |
| **Repositories** | HTTP calls with one shared axios instance (`BaseRepository`) | `BrandRepository`, `AdminUserRepository` |
| **Mappers and models** | Read the JSON with safe defaults and add the logic the views need | `brand-mapper.js` → `BrandModel` |
| **Stores (Pinia)** | State shared by the whole app | `auth`, `confirmation` |
| **Router** | Routes, guards and scroll behaviour | `routes.js`, `guards.js` |

```
View → Component → Composable → Service → Repository → axios → REST API
                                   ↓
                         Mapper → Model (what the view shows)
```

Every service and composable receives its dependency in the constructor or as a parameter (`new BrandService(repository)`, `useSolutions(service)`), so the tests can pass a fake one.

## Project Structure

```
src/
├── assets/
│   ├── images/          # Hero image
│   ├── logo/            # Logo of the header and the footer
│   └── styles/          # Variables (brand palette), base styles, admin forms and tables
├── components/          # UI components grouped by feature
│   ├── admin/           # Tables, forms, dialogs, filters, 2FA card, idle warning…
│   ├── clients/
│   ├── contact/
│   ├── home/
│   ├── layout/          # Header, footer, "Solicita tu demo"
│   ├── legal/
│   ├── rates/           # Wizard, result, proposal form, FAQ
│   └── solutions/       # Brand cards, sticky bar, products, product sheet
├── composables/         # Logic of each screen (same folders as components)
├── core/
│   ├── apis/            # One folder per resource: Repository + Service
│   │   └── base/        # BaseRepository (axios), interceptors, list params
│   ├── config/          # Admin menu, company data, legal pages, office, session, social
│   ├── mappers/         # JSON → model
│   ├── models/          # Classes used by the views
│   └── utils/           # Save a downloaded file (exports)
├── router/              # Routes, guards and scroll behaviour
├── shared/              # Reusable components: modal, pagination, password input, lightbox…
├── stores/              # Pinia: auth, confirmation, session between tabs
├── views/
│   ├── public/          # Home, Solutions, Rates, Clients, Contact, Legal
│   ├── admin/           # Login, dashboard, management pages and profile settings
│   └── NotFoundView.vue
├── App.vue              # Layout: header, router view, demo call to action, footer
└── main.js              # Creates the app, Pinia, router and the axios interceptors
tests/                   # Vitest: same folders as src/
e2e/                     # Playwright end-to-end tests
```

## Design patterns and principles

| Pattern / principle | Where | Why |
| --- | --- | --- |
| **Repository** | `core/apis/*/…Repository.js` | All the HTTP calls of a resource in one class; the rest of the app does not know axios |
| **Service** | `core/apis/*/…Service.js` | Turns API data into models; the composables only work with models |
| **Mapper + Model** | `core/mappers`, `core/models` | One place to adapt the backend JSON; the views use methods like `getInitials()` or `getFormattedPrice()` |
| **Composables** | `composables/` | Logic separated from the template and reusable, e.g. `useAdminCrud` for the three catalog tables |
| **Dependency injection** | Services and composables | Tests use fakes instead of the real API |
| **Interceptors** | `http-interceptors.js` | The JWT, the 401 handling and the password confirmation are added in one place |
| **Single responsibility** | Small components | Each component does one thing and is tested alone |

## Responsive design

- Every E2E test runs twice: on a desktop browser and on a **mobile** one (Pixel 7, Playwright project `mobile`).
- Main breakpoints: **1100 px** (admin tables become cards), **900 px**, **700 px** and **560 px** (one column, hamburger menu).
- Images with `max-width: 100%`, flexible grids and `prefers-reduced-motion` respected for the animations.
- The brand palette lives in `assets/styles/base/variables.css`, taken from the prototype.

## Technical decisions

| Decision | Reason |
| --- | --- |
| **Vue 3 + Composition API** | Logic in composables, easy to test and reuse |
| **Vite** | Fast development server and build |
| **Pinia** only for the session and the confirmation | The rest of the state belongs to each screen (composables) |
| **One shared axios instance** | The base URL, the token and the errors are handled once |
| **Lazy-loaded routes** | Each page is downloaded only when it is opened |
| **No public link to the panel** | Visitors never see the admin area |
| **Texts of the interface in Spanish, code in English** | The website is for a Spanish company; the code follows the usual conventions |

---

[← 4. 🗺️Analysis and Diagrams](Analysis-and-Diagrams) • [↑ 1. 🏠Home](Home) • [6. 🔐Security →](Security)
