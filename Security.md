# 6. 🔐Security

The frontend only shows the administration panel to logged-in administrators, keeps the session in a **Pinia store** and sends the **JWT** in every request. The real protection is in the backend (see the [backend Security page](https://github.com/lcortes89/BG_SistemasInformaticos_Back/wiki/Security)): the frontend makes the experience safe and clear.

## Overview

| Topic | Implementation |
| --- | --- |
| Login | `POST /auth/login` with **HTTP Basic** (email + password), from `AuthRepository` |
| Two-step verification | Second screen for the 6-digit code (or a recovery code) when the backend answers `202` |
| Session | `auth` store (Pinia) with `SessionModel` (`token`, `email`, `role`), saved in `localStorage` (`bgsi-session`) |
| Expiry | `SessionModel.isExpired()` reads `exp` from the JWT; an expired session is cleared |
| Requests | Interceptor adds `Authorization: Bearer <token>` |
| 401 from the backend | Interceptor logs out and goes to the login with "your session expired" |
| Route guards | `adminGuard`: admin routes need an admin session |
| Sensitive actions | "Confirma tu contraseña" dialog; the confirmation token lives **only in memory** |
| Idle logout | After **15 minutes** without activity, with a warning **30 seconds** before |
| Several tabs | Logging out in one tab logs out every tab |
| Content | Vue escapes every text; the app never uses `v-html` |

## Login flow

1. The admin types the email and password in `/admin/login` (`AdminLoginForm.vue`, with a button to **show or hide the password**).
2. `AuthRepository.login()` sends `POST /auth/login` with HTTP Basic (`config.auth`), so the password is never in the URL.
3. **Without 2FA:** the backend answers with the JWT. The `auth` store saves the session and the router opens the dashboard (or the page the admin wanted, `?redirect=`).
4. **With 2FA:** the backend answers `202` with a `pendingToken`. The form asks for the 6-digit code and sends `POST /auth/login/2fa`. Then the session starts.
5. After 5 wrong passwords the backend answers `429` and the form shows "Demasiados intentos. Espera unos minutos…".

## Session and route guards

```js
// src/router/guards.js
if (to.meta.requiresAuth && !authStore.isAdmin) {
  // There was a session but its token expired: clear it and say why
  const expired = !!authStore.session && !authStore.isAuthenticated
  if (expired) authStore.logout()

  const query = { redirect: to.fullPath }
  if (expired) query.expired = '1'
  return { name: 'admin-login', query }
}
```

- `isAuthenticated` is true only when there is a session and its JWT has not expired.
- `isAdmin` also checks the `ADMIN` role.
- The session is saved in `localStorage`, so a page reload does not log the admin out. If the browser blocks the storage (private mode), the session only lives until the page is reloaded.
- After **changing the password**, the backend sends a new JWT and the store replaces it (`replaceToken`); the old one stops working on other devices.

## HTTP interceptors

`setupInterceptors()` (`src/core/apis/base/http-interceptors.js`) is configured once in `main.js`:

- **Request:** adds `Authorization: Bearer <token>` (not on the login, which uses HTTP Basic) and the `X-Confirm-Token` header when there is a valid confirmation.
- **Response 401** on a request that carried our token: the session is no longer valid → `logout()` and go to `/admin/login?expired=1`.
- **Response 403 `CONFIRMATION_REQUIRED`:** opens "Confirma tu contraseña" and repeats the request once with the new token.

## Password confirmation for sensitive actions

Deleting, managing admins, changing the mail settings, changing the email and turning 2FA off ask for the password again:

1. The backend answers `403` with `reason: CONFIRMATION_REQUIRED`.
2. The interceptor opens `ConfirmPasswordDialog.vue` (password, plus the 2FA code if it is on).
3. `POST /admin/account/confirm` returns a token valid for **5 minutes**.
4. The `confirmation` store keeps it **only in memory** (never in `localStorage`) and only for that admin. While it is valid, the password is not asked again.
5. If the admin cancels, the action is not done and no error is shown.

## Two-step verification (2FA)

In **Ajustes de perfil → Verificación en dos pasos** (`TwoFactorCard.vue`):

1. The app asks the backend for a new secret and draws the **QR code** with the `qrcode` library (the secret is also shown as text).
2. The admin scans it with an authenticator app and types the first code.
3. The app shows the **10 recovery codes once**, with a button to copy them.

## Idle logout

`useIdleLogout` closes the panel session after **15 minutes** without activity (`VITE_IDLE_MINUTES`):

- Moving the mouse, typing, clicking, scrolling and touching the screen count as activity.
- `IdleWarningDialog.vue` appears **30 seconds** before, with a countdown and a button to continue.
- The last activity is shared through `localStorage`, so working in one tab keeps the other tabs open too.
- The login then says why the session was closed (`?reason=idle`).

## Session between tabs

`syncSessionBetweenTabs()` listens to the `storage` event: when the admin logs out (or the session closes for inactivity) in one tab, the other tabs read the session again and go to the login.

## Forms

- Required fields and formats are checked before sending, and the backend checks them again.
- New emails and new passwords are typed **twice**, in two steps (`ConfirmFieldSteps.vue`).
- The new password follows the backend policy: 10–72 characters, an uppercase letter, a lowercase letter and a number.

## Error messages

`BaseRepository` turns every error into a short message in Spanish:

| Status | Message shown |
| --- | --- |
| `400`, `404`, `409` | The message sent by the backend |
| `401` | Back to the login (expired session) |
| `403` | "No tienes permiso para realizar esta acción." |
| `429` | "Demasiados intentos. Espera unos minutos y vuelve a intentarlo." |
| `5xx` | "Ha ocurrido un error en el servidor. Inténtalo más tarde." |
| No answer | "No se pudo conectar con el servidor. Inténtalo más tarde." |

## Secrets

- The frontend has **no secrets**: `.env` only has the API URL and the idle minutes.
- The E2E admin credentials are only in `.env.e2e.local`, which is in `.gitignore`.

---

[← 5. 🏛️Architecture](Architecture) • [↑ 1. 🏠Home](Home) • [7. 🔌API Integration →](API-Integration)
