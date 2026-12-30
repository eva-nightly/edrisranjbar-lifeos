# Architecture

LifeOS combines a Vue 3 SPA and standalone frontend bundles with shared browser assets and legacy-compatible HTTP endpoints. The frontend covers workspace domains including tasks, finance, goals, habits, focus, planning, settings, notes, and assistant chat. Vite builds the UI; browser, component, contract, and integration suites validate it. An MCP stdio server exposes workspace operations to AI clients through the backend API. Separate static marketing pages and release/migration utilities support the product. Some backend and build-pipeline details remain unspecified in the summaries.

## Modules

| module | summary | AI |
| --- | --- | --- |
| `frontend` | Vite configurations and CSS scoping plugins build the SPA, login, and assistant-chat bundles and support frontend tests. | — |
| `frontend/e2e` | Playwright browser regression and smoke tests exercise workspace workflows against mock servers and disposable Laravel fixtures. | — |
| `frontend/src` | Vue 3 application shell, routes, workspace domain views, state and storage logic, knowledge tools, and assistant experiences. | [AI] |
| `frontend/tests` | Vitest and Vue Test Utils suites cover components, routes, storage behavior, finance, assistant flows, and UI interactions. | [AI] |
| `laravel/tests` | Node-based HTTP contract tests check authentication, sessions, CSRF, routing, static assets, and API persistence. | — |
| `mcp/src` | MCP stdio server and authenticated API client expose LifeOS workspace operations as structured AI tools. | — |
| `mcp/test` | MCP contract, protocol, CLI, and local API tests validate tool schemas and execution behavior. | — |
| `public_html` | Application HTML entry point loads shared assets and mounts the Vue workspace. | — |
| `public_html/assets` | Shared browser runtime assets provide storage, i18n, calendars, dashboards, alerts, widgets, fallbacks, and assistant chat. | [AI] |
| `public_html/growth` | Canvas-based Life Review image rendering and sharing utilities. | — |
| `public_html/habittify` | Pure date and calendar utilities support Gregorian and Jalali conversions and month calculations. | — |
| `site` | Static public marketing and documentation pages, including a custom not-found page. | — |
| `site/assets` | Marketing-site interactions handle navigation, animations, clipboard actions, and GitHub star counts. | — |
| `site/fa` | Persian RTL marketing page with localized product information and structured metadata. | — |
| `site/fr` | French-localized static marketing landing page. | — |
| `tests` | Node test suites and utilities validate browser models, dates, i18n, assets, and upgrade compatibility. | — |
| `tools` | One-off scripts transform a legacy finance tracker script and generate its final client artifact. | — |
| `tools/production` | Release publishing and verification tools handle signed archives and deployment checks. | — |

## Module dependencies

```mermaid
graph LR
  m7["public_html"] --> m8["public_html/assets"]
  m8["public_html/assets"] --> m2["frontend/src"]
  m0["frontend"] --> m2["frontend/src"]
  m0["frontend"] --> m3["frontend/tests"]
  m2["frontend/src"] --> m8["public_html/assets"]
  m2["frontend/src"] --> m9["public_html/growth"]
  m2["frontend/src"] --> m10["public_html/habittify"]
  m1["frontend/e2e"] --> m2["frontend/src"]
  m1["frontend/e2e"] --> m7["public_html"]
  m3["frontend/tests"] --> m2["frontend/src"]
  m6["mcp/test"] --> m5["mcp/src"]
  m12["site/assets"] --> m11["site"]
  m15["tests"] --> m8["public_html/assets"]
  m15["tests"] --> m2["frontend/src"]
  m16["tools"] --> m7["public_html"]
  m17["tools/production"] --> m7["public_html"]
```

_`[AI]` marks modules with AI/LLM touchpoints (prompt files, model API calls, agent logic)._
