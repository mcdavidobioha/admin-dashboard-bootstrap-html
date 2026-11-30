# Bootstrap Admin Dashboard

<p align="center">
  <img src="docs/banner.png" alt="Portal Admin Dashboard — Bootstrap 5 admin template study" width="100%">
</p>

<h3 align="center">A working copy of the Portal admin template with Chart.js charts, tabbed tables, and sign-in screens.</h3>

<p align="center">
  <img alt="Bootstrap 5" src="https://img.shields.io/badge/Bootstrap-5.0%20alpha-7952B3?logo=bootstrap&logoColor=white">
  <img alt="Chart.js" src="https://img.shields.io/badge/Chart.js-2.9-FF6384?logo=chartdotjs&logoColor=white">
  <img alt="Font Awesome" src="https://img.shields.io/badge/Font%20Awesome-5.14-528DD7?logo=fontawesome&logoColor=white">
  <img alt="Static" src="https://img.shields.io/badge/backend-none-64748b">
</p>

> **Credit:** this UI is **Portal – Free Bootstrap Admin Dashboard Template** by [Xiaoying Riley](https://themes.3rdwavemedia.com/) / 3rd Wave Media. It is not my design. The free license requires keeping the footer attribution; a commercial license is needed to remove it. See [Template license](#template-license).

## What it is

A local copy of the Portal template used to study and extend a production-shaped admin layout. It is **static HTML** — there is no backend, no API and no build step. Forms do not submit, tables hold placeholder data, and every chart is fed random numbers.

Useful as a reference for layout, spacing, sidebar behaviour and component styling — not as an application.

## Screenshots

Captured from the local Portal template by Xiaoying Riley. All dashboard figures are sample data.

![Portal overview with navigation, summary cards, and line and bar charts](docs/screenshots/overview.webp)

[See the Charts page screenshot](docs/screenshots/charts.webp).

## Pages

| File | Screen | What's on it |
| --- | --- | --- |
| `index.html` | Overview | Welcome banner, 4 stat cards, line + bar charts, progress list, invoices, app shortcuts |
| `orders.html` | Orders | Tabbed table (All / Paid / Pending / Cancelled), search, date filter, CSV button, pagination |
| `charts.html` | Charts | Line, bar, pie and doughnut demos |
| `notifications.html` | Notifications | Card feed with avatars, category badges, filter |
| `docs.html` | My Docs | 12 file cards with type, size and upload date |
| `settings.html` | Settings | Business details, plan card, data & privacy toggles, notification switches |
| `account.html` | My Account | Profile, preferences, security, payment methods |
| `help.html` | Help Center | FAQ accordions, support cards |
| `login.html` / `signup.html` / `reset-password.html` | Auth | Email/password forms with validation styling |
| `404.html` | Not found | Error page |

## Stack

| Layer | Choice |
| --- | --- |
| CSS | Bootstrap 5.0.0-alpha2 + custom `assets/css/portal.css` (compiled from `assets/scss/`) |
| Charts | Chart.js 2.9.3 |
| Icons | Font Awesome 5.14 (plus inline SVG icons) |
| JS | Vanilla, no jQuery |
| Build | None — everything is pre-compiled and committed |

## Run it

Open `index.html` directly, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>. All asset paths are relative.

## What's inside

- Responsive sidebar with collapsible navigation and a mobile drawer
- Stat cards, progress bars, invoice and notification widgets
- Chart.js line/bar/pie/doughnut examples with random data generators
- Tabbed, searchable, paginated data tables
- Auth screens with background imagery and validation states
- SCSS sources under `assets/scss/` if you want to restyle via Sass

## Not included

- Any backend, API client or persistence — `fetch`/`XMLHttpRequest` appear nowhere
- Real authentication; the login form has no `action`/`method`
- Dark mode
- A build pipeline (`package.json` is absent); edit the SCSS by hand or add your own compiler

## Template license

From `assets/css/portal.css` and the template README:

```text
Portal - Bootstrap 5 Admin Dashboard Template for Developers
Version: 1.1
Author: Xiaoying Riley
Copyright: 3rd Wave Media Ltd.
http://themes.3rdwavemedia.com/
```

The template is free to use **while the footer attribution link stays in place**. Removing it, reselling it or redistributing it as your own requires a commercial license from 3rd Wave Media. Keep the attribution if you build on this.

## Repository note

The repository name is spelled `admin-dashhboard`. If you clone it, the folder will carry that spelling.
