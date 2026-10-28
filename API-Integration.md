# 7. 🔌API Integration

The frontend talks to the backend REST API through **repositories** in `src/core/apis/`. All of them extend `BaseRepository`, which uses **one shared axios instance**.

- **Base URL:** `VITE_API_URL` (`.env`), with `http://localhost:8080/api` as the fallback.
- **Token and confirmation:** added by the interceptors (see [Security](Security)).
- **Responses:** each repository returns the JSON; the **service** turns it into models with a **mapper**.
- Every endpoint is explained in detail in the [backend API Reference](https://github.com/lcortes89/BG_SistemasInformaticos_Back/wiki/API-Reference).

```js
// src/core/apis/brand/BrandService.js
async getAll() {
  const dtos = await this.#repo.findAll()          // GET /brands
  return dtos.map((dto) => BrandModel.create(dto, brandMapper))
}
```

## Endpoints used

All the paths are relative to the base URL (`/api`).

### Public website

| Repository | Method | Endpoint | Used for |
| --- | --- | --- | --- |
| `BrandRepository` | GET | `/brands` | Brands of Solutions |
| `BrandRepository` | GET | `/brands/{id}/services?page&size` | Products of a brand, one page at a time |
| `ServiceRepository` | GET | `/services`, `/services?featured=true` | Products for the contact form and the home page |
| `ClientRepository` | GET | `/clients?page&size` | Published clients |
| `SettingRepository` | GET | `/settings/hero` | Hero photo of the public pages |
| `RateRepository` | GET | `/rates/steps` | Questions of the rates wizard |
| `RateRepository` | POST | `/rates/calculate` | Estimated monthly price |
| `ContactRepository` | POST | `/contacts` | Contact form and "ask for a proposal" |

### Authentication

| Repository | Method | Endpoint | Used for |
| --- | --- | --- | --- |
| `AuthRepository` | POST | `/auth/login` | Login (HTTP Basic) |
| `AuthRepository` | POST | `/auth/login/2fa` | Second step with the 2FA code |
| `AuthRepository` | POST | `/auth/forgot-password` | "¿Olvidaste tu contraseña?" |
| `AuthRepository` | POST | `/auth/reset-password` | New password from the email link |
| `AuthRepository` | POST | `/auth/confirm-email` | Confirm a new email from the link |

### Administration panel

| Repository | Endpoints | Used for |
| --- | --- | --- |
| `SummaryRepository` | GET `/admin/summary` | Dashboard summary |
| `AdminContactRepository` | GET `/admin/contacts`, PATCH / DELETE `/admin/contacts/{id}` | Contacts inbox: list, status and note, delete |
| `AdminBrandRepository` | GET / POST `/admin/brands`, PUT / DELETE `/admin/brands/{id}`, PATCH `/{id}/active` | Brands |
| `AdminServiceRepository` | Same endpoints under `/admin/services` | Products |
| `AdminClientRepository` | Same endpoints under `/admin/clients` | Clients |
| `ExportRepository` | GET `/admin/{brands\|services\|clients}/export?format` | Excel / PDF files |
| `AdminRateQuestionRepository` | `/admin/rate-questions` (CRUD, `/order`, `/{id}/options`, `/options/{id}`) | Rates wizard settings |
| `UploadRepository` | POST `/admin/uploads` (multipart) | Image upload |
| `AdminSettingRepository` | PUT / DELETE `/admin/settings/hero`, GET / PUT `/admin/settings/mail`, POST `/mail/test` | Hero photo and mail settings |
| `AdminUserRepository` | `/admin/users` (list, `/invitations`, `/{id}/invitation`, `/block`, `/unblock`, `/2fa`, delete) | Administrators |
| `AccountRepository` | `/admin/account` (`/password`, `/confirm`, `/2fa`, `/2fa/setup`, `/2fa/enable`, `/email`) | Profile settings and password confirmation |

## Lists, filters and pagination

The admin lists send `page`, `size` and the filters of the screen (`q`, `status`, `active`, `brandId`). `listParams()` (`core/apis/base/list-params.js`) builds these parameters and removes the empty ones, so the URL only has the filters in use. The backend answers with a page:

```json
{ "content": [ ... ], "page": 0, "size": 10, "totalElements": 23, "totalPages": 3, "last": false }
```

## Files

- **Exports:** `getFile()` asks for a `Blob`, and `save-file.js` downloads it with a name like `marcas-2026-10-28.xlsx` (resource + date). If the backend answers with an error, the Blob is read as JSON to show its message.
- **Images:** `UploadRepository` sends the file as `multipart/form-data` and receives the URL to save in the form.

## Error handling

`BaseRepository` wraps every call and throws an `Error` with a message ready to show, plus `status` and `details` (the field errors of a `400`). The composables keep that message in an `error` ref and the view shows it. The messages are listed on the [Security](Security#error-messages) page.

---

[← 6. 🔐Security](Security) • [↑ 1. 🏠Home](Home) • [8. 🧪Testing →](Testing)
