# 8. 🧪Testing

The frontend is tested on two levels:

- **Unit and component tests** with [Vitest](https://vitest.dev/) and [Vue Test Utils](https://test-utils.vuejs.org/), in a `jsdom` environment.
- **End-to-end (E2E) tests** with [Playwright](https://playwright.dev/), against the real app (frontend + backend + database), on a **desktop** and a **mobile** browser.

```bash
npm run test            # Vitest
npm run test:coverage   # Vitest + coverage report (coverage/index.html)
npm run test:e2e        # Playwright
```

## Summary

| Test type | Tool | Files | Tests | Result |
| --- | --- | ---: | ---: | --- |
| Unit and component | Vitest + Vue Test Utils | 153 | **691** | ✅ All passing |
| End-to-end | Playwright (desktop + mobile) | 16 | **24** (× 2 browsers) | ✅ All passing |

## Unit and component tests

Every layer has its own tests. The services and composables receive fake dependencies (`tests/helpers/fake-api.js`), so no test calls the real backend.

| Folder | Files | Tests | What is covered |
| --- | ---: | ---: | --- |
| `components/` | 46 | 183 | What each component shows, its events and states: tables, forms, dialogs, filters, wizard steps, cards, header and footer |
| `composables/` | 28 | 175 | Loading, errors, filters, pagination, forms and validation, idle logout, 2FA, wizard logic |
| `core/` | 37 | 109 | Repositories (URLs, params, HTTP Basic, files), interceptors, error messages, services, mappers and models |
| `views/` | 12 | 82 | Whole pages: admin login with 2FA, password and email pages, dashboard, public pages |
| `shared/` | 18 | 78 | Reusable components: modal, confirm dialog, pagination, password input, lightbox, export menu… |
| `router/` | 7 | 40 | Guards (redirect, expired session), lazy routes, scroll behaviour, routes with and without header or demo call to action |
| `stores/` | 4 | 17 | Session (expiry, role, storage), new token after a password change, confirmation token, session between tabs |
| `app.spec.js` | 1 | 7 | Layout of the app: public area and admin area |
| **Total** | **153** | **691** | |

Examples:

- `guards.spec.js`: a visitor who opens `/admin/contactos` goes to the login with `?redirect=`; an expired session is cleared and the login says so.
- `http-interceptors.spec.js` and `http-interceptors-confirm.spec.js`: the JWT is added (not on the login), a `401` logs out, a `403 CONFIRMATION_REQUIRED` opens the dialog and repeats the request once.
- `useIdleLogout.spec.js`: the warning appears 30 seconds before and the session closes at the end, with fake timers.

## End-to-end tests

The E2E tests start Vite if it is not running and use the real backend. Each test runs in two Playwright projects: **desktop** (Chrome) and **mobile** (Pixel 7).

| File | What is tested |
| --- | --- |
| `navigation.e2e.js` | Featured products on the home page, products of a brand, a visitor cannot open the panel, 404 page, ☰ menu on mobile |
| `contact-flow.e2e.js` | A visitor sends the contact form; the admin sees the new lead, marks it as contacted, archives it and deletes it |
| `rates-wizard.e2e.js` | A visitor calculates a monthly rate |
| `footer.e2e.js` | Social networks, WhatsApp and legal links; the admin area only shows the copyright bar |
| `legal-pages.e2e.js` | The three legal pages and the data information of the contact form |
| `admin-menu.e2e.js`, `admin-site-link.e2e.js` | The panel opens on the summary, the menu by groups, the logo opens the website |
| `admin-search.e2e.js`, `admin-pagination.e2e.js` | Search, status filter, clear filters and pagination of the brands |
| `toggle-active.e2e.js` | An inactive product, or a product of an inactive brand, is not shown on the website |
| `confirm-password.e2e.js` | Deleting a brand asks for the password and then deletes it |
| `two-factor.e2e.js` | Turning on 2FA and logging in with the code or a recovery code |
| `admin-users.e2e.js` | Inviting an admin, sending the invitation again and deleting it |
| `change-email.e2e.js` | Asking for an email change with the password and cancelling it; an invalid link changes nothing |
| `profile-settings.e2e.js` | The three pages of "Ajustes de perfil" |
| `idle-logout.e2e.js` | The panel warns and closes the session after the idle time |

The admin credentials are read from `.env.e2e.local` (never committed). Without that file, the admin tests are skipped.

## Coverage

Coverage is measured with `@vitest/coverage-v8`. `npm run test:coverage` **fails** if the coverage is lower than the minimum:

| Metric | Minimum | Current |
| --- | ---: | ---: |
| Statements | 80% | **92.8%** |
| Branches | 75% | **90.6%** |
| Functions | 80% | **89.0%** |
| Lines | 80% | **94.7%** |

### Test results

![Result of npm run test](images/tests-vitest.png)

![Result of npm run test:e2e](images/tests-e2e.png)

### Coverage report

![Coverage report](images/coverage-report.jpeg)

---

[← 7. 🔌API Integration](API-Integration) • [↑ 1. 🏠Home](Home)
