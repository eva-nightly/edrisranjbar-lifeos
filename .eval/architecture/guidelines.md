# Guidelines

Conventions backed by **≥2** real, verbatim code examples. Anything with fewer is omitted below.

## Keep browser E2E setup configurable through environment overrides for the Playwright module and browser-test base URL.

- `frontend/e2e/kanban-laravel.mjs`:

  ```
  const url = new URL(process.env.LIFEOS_TEST_URL || 'http://127.0.0.1:39181')
  ```

- `frontend/e2e/kanban-laravel.mjs`:

  ```
  const { chromium } = await import(process.env.LIFEOS_PLAYWRIGHT_MODULE || 'playwright-core')
  ```

- `frontend/e2e/overview-browser.mjs`:

  ```
  const { chromium } = await import(process.env.LIFEOS_PLAYWRIGHT_MODULE || 'playwright-core')
  ```

- `frontend/e2e/workspace-browser.mjs`:

  ```
  const { chromium } = await import(process.env.LIFEOS_PLAYWRIGHT_MODULE || 'playwright-core')
  ```

- `frontend/e2e/workspace-laravel.mjs`:

  ```
  const base = new URL(process.env.LIFEOS_TEST_URL || 'http://127.0.0.1:39181')
  ```

- `frontend/e2e/workspace-laravel.mjs`:

  ```
  const { chromium } = await import(process.env.LIFEOS_PLAYWRIGHT_MODULE || 'playwright-core')
  ```

## Use typed Vue component props with defineProps to make component inputs explicit.

- `frontend/src/AssistantChat.vue`:

  ```
  const props = defineProps<{ chat: Chat; t: Translate; page?: string }>()
  ```

- `frontend/src/spa/CalendarRoute.vue`:

  ```
  const props = defineProps<{ active: boolean; params: Record<string,string> }>()
  ```

- `frontend/src/spa/FinanceCategoryPicker.vue`:

  ```
  const props = defineProps<{
  ```

## Pass translation functions into components as props when their UI needs localized text.

- `frontend/src/AssistantChat.vue`:

  ```
  const props = defineProps<{ chat: Chat; t: Translate; page?: string }>()
  ```

- `frontend/src/spa/AiSettings.vue`:

  ```
  const props=defineProps<{t:(s:string)=>string}>()
  ```
