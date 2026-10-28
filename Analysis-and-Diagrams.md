# 4. 🗺️Analysis and Diagrams

## Users and routes

The website has two kinds of users:

- **Visitors** (no account): browse the public pages, use the rates wizard and send the contact form.
- **Administrators** (`ADMIN` role): manage the content from the private panel at `/admin`. There is no link to the panel on the public website; it is reached by typing the address.

Routes are defined in `src/router/routes.js`. The admin routes have `meta.requiresAuth`, and `adminGuard` (`src/router/guards.js`) decides where each navigation goes.

| Route | Access | Purpose |
| --- | --- | --- |
| `/` | Everyone | Home: hero, featured products and sectors |
| `/soluciones` | Everyone | Brands and their products, with the product sheet |
| `/tarifas` | Everyone | Rates wizard and FAQ |
| `/clientes` | Everyone | Success stories of the clients |
| `/contacto` | Everyone | Contact form, map and contact details |
| `/aviso-legal`, `/privacidad`, `/cookies` | Everyone | Legal pages |
| `/admin/login` | Guests | Admin login (and second step with 2FA) |
| `/admin/olvide-contrasena`, `/admin/nueva-contrasena` | Guests | Forgot password and new password from the email link |
| `/admin/confirmar-email` | Everyone | Confirm a new email from the email link |
| `/admin` | ADMIN | Summary of the dashboard |
| `/admin/contactos` | ADMIN | Contacts inbox |
| `/admin/marcas`, `/admin/productos`, `/admin/clientes` | ADMIN | Catalog management |
| `/admin/tarifas` | ADMIN | Questions and prices of the rates wizard |
| `/admin/administradores` | ADMIN | Administrators |
| `/admin/avisos-correo`, `/admin/foto-portada` | ADMIN | Mail settings and hero photo |
| `/admin/cambiar-contrasena`, `/admin/cambiar-email`, `/admin/verificacion-dos-pasos` | ADMIN | Profile settings |
| any other | Everyone | 404 page |

- A visitor who opens an admin route goes to the login, and after logging in comes back to the page they wanted (`?redirect=`).
- If the session expired, the login says so (`?expired=1`).
- An admin who is already logged in skips the login page and goes to the dashboard.

> The route guards only decide what the browser shows. The backend checks the JWT and the role in every request.

## User flow

```mermaid
flowchart TD
    V([Visitor]) --> H[Home]
    H --> S[Solutions: brands and products]
    H --> R[Rates wizard]
    H --> C[Clients]
    S --> P[Product sheet]
    R --> Q[Estimated monthly price]
    Q --> RP[Ask for a proposal]
    P --> CT[Contact form]
    C --> CT
    H --> CT
    RP --> E[(The company receives an email)]
    CT --> E

    A([Administrator]) --> L["Admin login"]
    L --> T{2FA on?}
    T -->|No| D[Dashboard]
    T -->|Yes| TC[6-digit code] --> D
    D --> IN[Contacts inbox]
    D --> CAT[Brands, products and clients]
    D --> RW[Rates wizard settings]
    D --> AD[Administrators and settings]
    CAT --> X[Export to Excel / PDF]
    IN --> PW{Sensitive action?}
    CAT --> PW
    AD --> PW
    PW -->|Yes| CP[Confirm the password] --> OK[Action done]
    PW -->|No| OK
```

The contact form and the "ask for a proposal" form both create a **contact** in the backend, and the company receives an email. The administrator sees it in the contacts inbox as `NEW`.

## Data used by the interface

The frontend receives JSON from the backend. A **mapper** reads each JSON with safe defaults and a **model** class adds the logic the views need (labels, initials, formatted dates and prices).

| Model | Main fields | Used for |
| --- | --- | --- |
| `SessionModel` | `token`, `email`, `role` | Session of the admin; `isAdmin()` and `isExpired()` (reads `exp` from the JWT) |
| `BrandModel` | `id`, `name`, `description`, `category`, `logoUrl`, `active`, `serviceCount` | Brand cards and the brands table |
| `ServiceModel` | `id`, `name`, `description`, `imageUrl`, `brandId`, `brandName`, `featured`, sheet fields | Product cards and the product sheet |
| `ClientModel` | `id`, `name`, `businessType`, `testimonial`, `logoUrl`, `rating`, `published` | Client cards and the clients table |
| `ContactModel` | `id`, `name`, `status`, `createdAt`, `email`, `phone`, `note`… | Contacts inbox (status label, formatted date) |
| `RateQuestionModel` / `RateOptionModel` | question texts, options, `amount`, `adjustmentType` | Rates wizard and its settings |
| `RateQuoteModel` | `monthlyPrice`, `basePrice`, `factor`, `additions` | Result of the wizard (formatted price) |
| `SummaryModel` | `counters`, `latestContacts` | Dashboard summary |
| `AdminUserModel` | `id`, `email`, `status`, `twoFactorEnabled`, `lastLoginAt`, `you` | Administrators table |

The data itself (database tables and relationships) is described in the [backend Wiki](https://github.com/lcortes89/BG_SistemasInformaticos_Back/wiki/Analysis-and-Diagrams).

---

[← 3. 📋Project Management & User Stories](Project-Management-&-User-Stories) • [↑ 1. 🏠Home](Home) • [5. 🏛️Architecture →](Architecture)
