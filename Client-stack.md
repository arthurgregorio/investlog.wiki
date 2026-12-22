# Client stack

The single-page app in `client/`. This page is an overview; `client/CLAUDE.md` is the authoritative reference for conventions, styling rules and per-screen behaviour.

## Technologies

| Area | Choice |
|---|---|
| Framework | Vue 3, `<script setup>` single-file components with TypeScript 6 (strict) |
| State | Pinia |
| Routing | Vue Router (history mode) |
| UI kit | Buefy on Bulma, Material Design Icons (`@mdi/font`) |
| Charts | Chart.js |
| HTTP | axios |
| Build | Vite; `vue-tsc` type-checks before every production build |
| Tests | Vitest with jsdom and Vue Test Utils, v8 coverage |
| Quality | ESLint (flat config with Vue, TypeScript and Prettier), Stylelint, Prettier |
| Runtime image | `nginx:alpine` serving the built `dist/` and proxying `/private` |

Node **24.15 or newer** is required to develop the client (`engines.node`).

## Design

**Layout of `src/`:**

| Folder | Holds |
|---|---|
| `api/` | One module per server area; every call goes through the axios instance in `api/client.ts` (`baseURL: '/private/v1'`), whose interceptor shows an error toast |
| `stores/` | Split Pinia stores per domain (wallets, holdings, overview, strategies, results, auth, …) |
| `views/` | One view per route: Overview, Results, Income entry, Wallets, Wallet detail, Cash reconciliation, Investments, Strategies, Contribution planner, Notifications, Login, Forgot password, Recover password, Pending approval and the admin settings pages |
| `components/` | `ui/` primitives, `forms/` modals, and feature folders (`investments/`, `wallets/`, `overview/`, `strategies/`, `settings/`, `users/`, `auth/`, `charts/`, `layout/`) |
| `composables/` | Shared logic: formatting, display money, the login flow, inactivity logout, form state for the investment, move and reinvest modals |
| `utils/` | Pure helpers: allocation maths, sorting, date parsing, label maps |
| `assets/` | The global stylesheet and theme variables |

**Stores load lazily and update pessimistically.** Each store is loaded by the view that needs it, and every mutation waits for the server's answer before touching state. Every store holding user data is reset when the session ends, since logout is an in-app navigation, not a page reload.

**Routing drives authentication.** A global guard sends visitors without a session to `/login`, accounts not yet approved to `/pending-approval`, and non-admins away from `/settings/*`. The login screen is a single state machine covering credentials, registration, TOTP enrolment, TOTP entry and linking a Google account to an existing one.

**Styling.** Bulma helpers come first; shared custom CSS lives in `src/assets/styles.css` with theme variables in `src/assets/theme.css`, and scoped styles are only for rules specific to one component. The UI follows the InvestLog design project, so new screens are designed before they are built. Light/dark mode and the accent colour (blue, indigo, teal, yellow) are set from the avatar menu. The accent colour is saved on the account; light/dark mode, and a copy of the accent for the login screen, are kept in `localStorage` under `investlog.appearance`.

**Version.** The build reads `VITE_APP_VERSION` (the release tag in published images, `dev` otherwise) and shows it in the app.

## Commands

See [Local development](Local-development#client).
