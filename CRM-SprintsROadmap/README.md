# CICOD CRM — Sprint Roadmap, HTML build

A static HTML + CSS conversion of the Next.js prototype in `../Cicod CRM`, organised by the sprints in
`../PRD/index.html`. No server, no build step needed to view it: open `index.html` in a browser.

## Start here

| Page | What it is |
|---|---|
| `index.html` | The sprint roadmap & PRD suite (from `PRD/index.html`), with a **🖥 Built Screens** tab on every sprint linking to its pages |
| `sprint-1-app-shell/dashboard.html` | The CRM itself (sidebar, header, favorites, dark mode — navigate everywhere from here) |
| `sprint-0-design-system/ui-kit.html` | Every shared UI primitive, live |
| `sprint-8-launch/screen-inventory.html` | All screens with their Next.js route and source files, plus a QA sign-off checklist |

## Layout

```
index.html                       roadmap hub
sprint-0-design-system/          UI kit + source style guide
sprint-1-app-shell/              app shell: dashboard frame, login
sprint-2-catalogue/              products & plans, plan/bundle editors, pricing, reference data, catalogue setup, legacy screens
sprint-3-customers/              customers directory, Customer 360
sprint-4-billing/                overview, payments, collections, dunning
sprint-5-growth/                 leads, partners, commission
sprint-6-messaging/              campaigns, templates, subscribers, contact groups, channels
sprint-7-admin/                  users, roles, audit log, profile, API keys, notifications
sprint-8-launch/                 screen inventory
crm-module-map.html              legacy → new module map (header "Module Map" button)
assets/css/app.css               compiled stylesheet (all pages)
assets/js/core.js                app shell + UI primitives (port of components/layout + components/ui)
assets/js/data.js                mock data & business logic (transpiled from src/lib)
assets/js/icons.js               lucide icons used by the app
assets/js/shared/*.js            components shared by several screens
assets/js/screens.js             screen manifest (roadmap tab + inventory)
_build/                          tooling (not needed to view the site)
```

## How it stays faithful to the Next.js app

- **Styles:** pages use the same Tailwind class strings as the TSX; `assets/css/app.css` is compiled from them with
  the app's own Tailwind v4 and `globals.css` tokens, so colours, spacing, dark mode and animations match.
- **Data & logic:** `src/lib/**` (mock stores, health rules, pricing maths…) is transpiled as-is into
  `data.js`. Edits you make (new customer, published plan, notes…) persist across pages for the browser tab, like
  the prototype's in-memory store. Reset them from the screen inventory ("Reset prototype data").
- **Routes:** each Next.js route maps to one HTML file (`CRM.ROUTES` in `core.js`); dynamic segments become query
  params (`/crm/customer-mgt/customers/23491` → `sprint-3-customers/customer-360.html?id=23491`).

## Rebuilding (only when you change things)

Requires Node and the `../Cicod CRM/node_modules` install (Tailwind, TypeScript, lucide-react are borrowed from it).

```
node _build/build-css.mjs        # after editing classes in any page
node _build/build-data.mjs       # after changing ../Cicod CRM/src/lib
node _build/build-icons.mjs      # after the app imports new lucide icons
node _build/patch-roadmap.cjs    # after PRD/index.html changes
```

`_build/CONVERTING.md` explains how a TSX screen maps to a page here; `_build/shot.sh` screenshots a page with
headless Chrome and prints console errors.
