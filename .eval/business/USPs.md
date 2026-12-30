# Unique selling propositions

_Each USP is sourced to a business document (verbatim) and mapped to the components that deliver it._

## Private workspaces for each account

Each account has its own workspace and preferences, and personal-data access is scoped to the authenticated account. Each account also connects its own mailbox and AI key, which other accounts cannot see.

- **Sources:**
  - `repository/docs/accounts.md`: "The installation has one owner (stored internally as role `admin`) and zero or more members (role `user`). Each signs in with its own username and password, and has its own Finance, Focus, Goals, Growth, Kanban, calendar-derived tasks, habits, notes, uploaded attachments, themes and currency preferences."
  - `repository/docs/accounts.md`: "Email:** each account connects its own mailbox and AI key; nobody else can see them. See [Email and daily summary](email.md)."
  - `repository/docs/accounts.md`: "All browser and API personal-data queries filter by the authenticated account."
  - `repository/docs/accounts.md`: "A guessed habit, category, board or attachment ID cannot access another account's data."
- **Delivered by:**
  - `frontend/src/spa/AiSettings.vue::AiSettings`, matched on named by the model while reading the business documents

## Daily AI email summary

LifeOS can sort email from the last 24 hours into four useful categories: Needs your reply, Deadlines and bills, Worth knowing, and Can skip.

- **Sources:**
  - `repository/docs/email.md`: "**Morning summary:** the first time you open the Overview each day, LifeOS reads the email that arrived in the last 24 hours and asks the AI model you chose to sort it into *Needs your reply*, *Deadlines and bills*, *Worth knowing* and *Can skip*."
- **Delivered by:**
  - `frontend/src/spa/AiSettings.vue::AiSettings`, matched on named by the model while reading the business documents

## Read-only email access

LifeOS reads the inbox without sending, deleting, moving, or marking messages as read.

- **Sources:**
  - `repository/docs/email.md`: "LifeOS only **reads** your inbox. It opens it read-only, so it never sends, deletes, moves or marks mail as read."
- **Delivered by:**
  - `public_html/assets/mail-card::loadInbox`, matched on name "inbox" in loadInbox; path "mail" in public_html/assets/mail-card; module "messag" in module public_html/assets; +2 more

## Finance periods for Gregorian or Jalali calendars

Finance periods follow the calendar and timezone saved in Settings, and support both Gregorian and Jalali months.

- **Sources:**
  - `repository/docs/finance-periods.md`: "Finance follows the calendar and timezone saved in Settings."
  - `repository/docs/finance-periods.md`: "Opening Finance creates the current **Gregorian or Jalali** month if absent and selects that newly created period."
- **Delivered by:**
  - `public_html/habittify/static/calendar-math::jalaliMonthLength`, matched on name "jalali" in jalaliMonthLength; name "month" in jalaliMonthLength; path "calendar" in public_html/habittify/static/calendar-math; +1 more
  - `public_html/habittify/static/calendar-math::dateFromJalali`, matched on name "jalali" in dateFromJalali; path "calendar" in public_html/habittify/static/calendar-math; module "month" in module public_html/habittify; +1 more
  - `public_html/habittify/static/calendar-math::jalaliFromDate`, matched on name "jalali" in jalaliFromDate; path "calendar" in public_html/habittify/static/calendar-math; module "month" in module public_html/habittify; +1 more
  - `frontend/src/spa/useFinanceStorage::workspaceFinanceTimezone`, matched on name "timezone" in workspaceFinanceTimezone

## Reusable currency-specific budget templates

Users can save category targets as a template for a currency, and new periods in that currency use the saved template.

- **Sources:**
  - `repository/docs/finance-periods.md`: "To choose defaults for a currency, edit the category targets in the selected period and choose **Finance Settings → Save defaults for this currency**."
  - `repository/docs/finance-periods.md`: "New periods in that currency use the saved category template, including category names, IDs and Unlimited flags."
- **Delivered by:**
  - `frontend/src/spa/finance-ledger::budgetTemplate`, matched on name "template" in budgetTemplate; name "budget" in budgetTemplate
  - `frontend/src/spa/finance-ledger::readBudgetDefaults`, matched on name "budget" in readBudgetDefaults; name "default" in readBudgetDefaults

## Debts and credits are tracked separately from regular ledger entries

The Finance workspace tracks amounts you owe and amounts owed to you in separate lists, totals, and plans, while recording payments as expenses and receipts as income.

- **Sources:**
  - `repository/docs/financial-commitments.md`: "Finance has a **Debts & credits** workspace alongside its expenses, income streams and budgets. It uses Tehran dates and shows amounts in the currency chosen in **Settings** (Toman by default; amounts are never converted). Existing ledger periods and categories are preserved; no SQL schema migration is required."
  - `repository/docs/financial-commitments.md`: "I owe (debt):** money you pay. Recording a payment adds an **expense** to the ledger."
  - `repository/docs/financial-commitments.md`: "Owed to me (credit):** money someone pays you. Recording a receipt adds an **income** entry to the ledger."
  - `repository/docs/financial-commitments.md`: "Each side has its own totals, list and plans; the two sides are never mixed. Plans saved before directions existed are debts."
- **Delivered by:**
  - `frontend/src/spa/finance-ledger::ledgerPayments`, matched on name "payment" in ledgerPayments; name "ledg" in ledgerPayments

## Flexible schedules for both debts and credits

Plans can be one-time, recurring at a set amount, or recurring with a total split across a fixed number of payments. Recurring plans can have no end, a payment count, or an end date.

- **Sources:**
  - `repository/docs/financial-commitments.md`: "Both directions support the same schedules:"
  - `repository/docs/financial-commitments.md`: "**One-time:** a single amount on one due date."
  - `repository/docs/financial-commitments.md`: "**Recurring, same amount each time:** daily, weekly, monthly or yearly, every 1–12 periods."
  - `repository/docs/financial-commitments.md`: "It can run with no end, for a number of payments, or until a date."
  - `repository/docs/financial-commitments.md`: "**Recurring, split a total:** a total (including any agreed charges) divided into a fixed number of payments."
- **Delivered by:** _no linked components_

## Unlimited budgets still count toward overall spending

Categories can track spending without a cap, while their expenses remain included in total spending and cash balance.

- **Sources:**
  - `repository/docs/financial-commitments.md`: "In a budget category's Add/Edit dialog, enable **Unlimited budget** to track spending without a cap."
  - `repository/docs/financial-commitments.md`: "Unlimited categories show spending and an Unlimited label, without a usage percentage, limit bar or over-budget warning."
  - `repository/docs/financial-commitments.md`: "Their expenses still count in total spending and cash balance, but are excluded from capped-budget usage and remaining-budget calculations."
- **Delivered by:**
  - `tools/_script_step1::openAddBudgetModal`, matched on name "add" in openAddBudgetModal; name "budget" in openAddBudgetModal; module "track" in module tools
  - `tools/_script_step1::openEditBudgetModal`, matched on name "edit" in openEditBudgetModal; name "budget" in openEditBudgetModal; module "track" in module tools
  - `tools/_script_step1::saveEditedBudget`, matched on name "edit" in saveEditedBudget; name "budget" in saveEditedBudget; module "track" in module tools

## Financial commitments appear in Calendar

Calendar can show generated dues and earlier unpaid dues; selecting a due opens Finance at the relevant month and occurrence.

- **Sources:**
  - `repository/docs/financial-commitments.md`: "Calendar has a Financial commitments filter alongside board filters."
  - `repository/docs/financial-commitments.md`: "It loads generated dues for its 42-day month grid and earlier unpaid dues."
  - `repository/docs/financial-commitments.md`: "Clicking a due opens Finance at its month and occurrence."
- **Delivered by:** _no linked components_

## Planning and review without rewriting source records

Growth adds a planning and review layer over Goals and Habittify without copying or rewriting their records, automatically categorizing private data, or altering finance history.

- **Sources:**
  - `repository/docs/growth.md`: "Growth adds a planning and review layer over the existing Goals and Habittify workspaces. It does not copy or rewrite their records, automatically categorize private data, or alter finance history."
- **Delivered by:**
  - `public_html/assets/growth-model::nextReview`, matched on name "review" in nextReview; path "growth" in public_html/assets/growth-model; module "add" in module public_html/assets; +8 more

## Progress grounded in goals and habits

Growth indicators derive from connected SMART goals and habits, and the same habit progress definition is used in Overview and Life Review.

- **Sources:**
  - `repository/docs/growth.md`: "**SMART progress:** average of linked, non-archived goals that have usable measurements."
  - `repository/docs/growth.md`: "**Habit consistency:** completions divided by eligible daily opportunities across the most recent seven Tehran dates, including today."
  - `repository/docs/growth.md`: "Overview and Life Review use the same habit progress definition."
- **Delivered by:**
  - `public_html/assets/growth-model::goalProgress`, matched on name "progres" in goalProgress; name "goal" in goalProgress; path "growth" in public_html/assets/growth-model; +10 more
  - `public_html/assets/goal-progress::public_html/assets/goal-progress.js`, matched on name "progres" in public_html/assets/goal-progress.js; name "goal" in public_html/assets/goal-progress.js; module "consistency" in module public_html/assets; +10 more

## Reviews preserve reflections and progress snapshots

A saved review records a reflection and next step for each dimension along with numeric goal and habit indicator snapshots; historical snapshots stay unchanged when source records change.

- **Sources:**
  - `repository/docs/growth.md`: "Record a reflection and a concrete next step for each dimension."
  - `repository/docs/growth.md`: "Reviews store the Tehran date, cadence, reflection and next step per dimension, and a numeric snapshot of goal and habit indicators at save time."
  - `repository/docs/growth.md`: "Historical snapshots stay unchanged when source records change."
- **Delivered by:** _no linked components_

## Localized interface presentation

The interface describes Persian right-to-left layout with Persian digits and localized dates, and French left-to-right layout with French number and date formatting and browser-supported French voice recognition.

- **Sources:**
  - `repository/docs/languages.md`: "English uses the original interface text; Persian uses `public_html/assets/i18n/fa.json`, right-to-left layout, Persian digits, and localized dates."
  - `repository/docs/languages.md`: "French uses `public_html/assets/i18n/fr.json`, left-to-right layout, French number and date formatting, and French voice recognition where the browser supports it."
- **Delivered by:**
  - `frontend/src/spa/finance-ledger::persianMonth`, matched on name "persian" in persianMonth; description "date" in its description
  - `frontend/src/spa/finance-obligations::formatter`, matched on name "formatt" in formatter

## Three-day Overview planner

The Overview redesign combines a three-day planner and Inbox above the existing metrics and weather.

- **Sources:**
  - `repository/docs/overview-planner.md`: "The redesign puts the three-day planner and Inbox above the existing metrics and weather."
  - `repository/docs/overview-planner.md`: "Existing Overview metrics and time tracking are below the planner."
- **Delivered by:**
  - `public_html/assets/mail-card::loadInbox`, matched on name "inbox" in loadInbox; module "metric" in module public_html/assets; module "combin" in module public_html/assets; +6 more

## Log actual time independently

Time logging records time actually spent and is separate from the Focus Pomodoro countdown; it does not change the productivity score or mark tasks complete.

- **Sources:**
  - `repository/docs/time-logging.md`: "Time logging records what you actually spent time on."
  - `repository/docs/time-logging.md`: "It is separate from the Focus Pomodoro countdown and does not change the productivity score or mark tasks complete."
- **Delivered by:** _no linked components_

## Start logging without setup

Start from Focus without creating a task or entering a title, then name and categorize the entry later if desired.

- **Sources:**
  - `repository/docs/time-logging.md`: "Start from Focus without creating a task or entering a title."
  - `repository/docs/time-logging.md`: "Name and categorize the entry whenever it is convenient."
- **Delivered by:** _no linked components_

## Assistant chat supports task and goal proposals

The chat pilot exercises task and goal proposals that users confirm before checking the resulting workspace state.

- **Sources:**
  - `repository/docs/vue-chat-pilot.md`: "Enter `Add task: Vue pilot review`."
  - `repository/docs/vue-chat-pilot.md`: "Before confirming, no task should exist."
  - `repository/docs/vue-chat-pilot.md`: "Confirm once and check Todo."
  - `repository/docs/vue-chat-pilot.md`: "With a fixture numeric goal named Reading, enter `Set goal Reading to 30%`."
  - `repository/docs/vue-chat-pilot.md`: "Confirm, then check Goals and the saved value after a reload."
  - `repository/docs/vue-chat-pilot.md`: "Exercise a stale proposal by changing the relevant data in another client before confirming."
- **Not in the sources:** The quotes do not identify the command-entry interface as assistant chat.
- **Delivered by:**
  - `public_html/assets/assistant-chat-pilot::mountWorkspaceChat`, matched on name "chat" in mountWorkspaceChat; path "pilot" in public_html/assets/assistant-chat-pilot; name "workspace" in mountWorkspaceChat; +9 more
  - `frontend/src/AssistantChat.vue::AssistantChat`, matched on named by the model while reading the business documents

## Vue Finance includes ledger and workbook workflows

The Vue Finance route provides the ledger, editor forms, searchable category picker, period selector, charts, Excel workflow, print view, and debts/credits UI. Excel import retains the Budget-sheet parser, and export emits Summary, Budgets, Expenses, and Income sheets.

- **Sources:**
  - `repository/docs/vue-finance.md`: "The retained Vue Finance route owns the ledger, editor forms, searchable category picker, period selector, charts, Excel workflow, print view, and debts/credits UI."
  - `repository/docs/vue-finance.md`: "The Excel import retains the Budget-sheet parser and isolated period behavior."
  - `repository/docs/vue-finance.md`: "Export emits Summary, Budgets, Expenses, and Income sheets."
- **Delivered by:**
  - `frontend/src/spa/finance-workbook::importPeriod`, matched on name "import" in importPeriod; name "period" in importPeriod; path "workbook" in frontend/src/spa/finance-workbook; +1 more
  - `frontend/src/spa/FinanceCategoryPicker.vue::FinanceCategoryPicker`, matched on name "pick" in FinanceCategoryPicker; name "category" in FinanceCategoryPicker

## Vue workspace covers the full tool suite

The Vue workspace renders and handles interactions for all ten tools, Overview, Focus, time logging, due alerts, mobile navigation, and chat.

- **Sources:**
  - `repository/docs/vue-migration-parity.md`: "All ten tools, Overview, Focus, time logging, due alerts, mobile navigation, and chat now render and handle their interactions in Vue."
- **Delivered by:**
  - `public_html/assets/mobile-nav::mountMobileNavigation`, matched on name "navigation" in mountMobileNavigation; name "mobile" in mountMobileNavigation; module "logg" in module public_html/assets; +12 more

## Persistent multi-tool workspace

Overview, Focus, and all ten workspace tools run in one Vue document; visited tools stay mounted so local edits and selections survive while switching between them.

- **Sources:**
  - `repository/docs/vue-workspace.md`: "Overview, Focus and all ten workspace tools mount in one Vue document."
  - `repository/docs/vue-workspace.md`: "Each tool's Vue component and scoped CSS load when first visited, and the tool stays mounted while parked so its local edits and selection survive."
- **Delivered by:** _no linked components_

## Calendar-aware finance periods

New finance period names and navigation follow the saved Gregorian or Jalali calendar and workspace timezone, while historical periods retain their original keys, records, and calendar metadata.

- **Sources:**
  - `repository/docs/vue-workspace.md`: "New month names and navigation follow the saved Gregorian or Jalali calendar and workspace timezone."
  - `repository/docs/vue-workspace.md`: "Historical periods keep their original keys, records and calendar metadata; changing calendar does not migrate or convert them."
- **Delivered by:**
  - `public_html/habittify/static/calendar-math::jalaliMonthLength`, matched on name "jalali" in jalaliMonthLength; name "month" in jalaliMonthLength; path "calendar" in public_html/habittify/static/calendar-math; +4 more
  - `public_html/habittify/static/calendar-math::dateFromJalali`, matched on name "jalali" in dateFromJalali; path "calendar" in public_html/habittify/static/calendar-math; module "convert" in module public_html/habittify; +4 more
  - `public_html/habittify/static/calendar-math::jalaliFromDate`, matched on name "jalali" in jalaliFromDate; path "calendar" in public_html/habittify/static/calendar-math; module "convert" in module public_html/habittify; +4 more
  - `frontend/src/spa/useFinanceStorage::workspaceFinanceTimezone`, matched on name "timezone" in workspaceFinanceTimezone; name "workspace" in workspaceFinanceTimezone
  - `frontend/src/spa/finance-ledger::legacyPeriodMonth`, matched on name "month" in legacyPeriodMonth; name "period" in legacyPeriodMonth; description "name" in its description

## Currency-specific finance defaults

Users can save category templates for future periods in a currency; existing records and amounts are not changed or converted.

- **Sources:**
  - `repository/docs/vue-workspace.md`: "New non-Toman ledgers start with editable, uncapped category targets instead of Toman-scale numbers."
  - `repository/docs/vue-workspace.md`: "In Finance Settings, **Save defaults for this currency** copies the selected period's category templates for future new periods in that currency."
  - `repository/docs/vue-workspace.md`: "No existing records or amounts are changed or currency-converted."
- **Delivered by:** _no linked components_

## Bilingual, account-scoped AI chat

With an AI provider configured, workspace chat supports English and Persian and can retrieve relevant account-scoped records across the listed workspace areas.

- **Sources:**
  - `repository/docs/workspace-chat.md`: "Open the chat button in any LifeOS workspace view. Configure an AI provider in Settings first. The assistant understands English and Persian and keeps a bounded recent conversation in the authenticated session."
  - `repository/docs/workspace-chat.md`: "The assistant understands English and Persian and keeps a bounded recent conversation in the authenticated session."
  - `repository/docs/workspace-chat.md`: "The assistant can ask for relevant, account-scoped data from the dashboard, Todo, goals, goal/Kanban tasks and boards, habits and completion history, finance periods and transactions, visible sticky notes, Notepad, focus, growth, obligations, and time logs."
- **Delivered by:**
  - `public_html/assets/assistant-chat-pilot::mountWorkspaceChat`, matched on name "chat" in mountWorkspaceChat; name "workspace" in mountWorkspaceChat; path "assistant" in public_html/assets/assistant-chat-pilot; +20 more
  - `frontend/src/AssistantChat.vue::AssistantChat`, matched on named by the model while reading the business documents

## Preview-and-confirm AI changes

Chat can propose supported workspace changes for the user to preview and confirm, with changes checked against the original workspace revision.

- **Sources:**
  - `repository/docs/workspace-chat.md`: "Chat can propose adding and completing Todo tasks, creating goals and updating numeric goal progress, marking or undoing habit check-ins, creating or replacing visible notes and Notepad content, and recording expenses, income or budget categories."
  - `repository/docs/workspace-chat.md`: "Confirm the exact preview to save or cancel without changing anything."
  - `repository/docs/workspace-chat.md`: "Changes are checked against the original workspace revision; a conflict requires a new request."
- **Delivered by:**
  - `frontend/src/AssistantChat.vue::AssistantChat`, matched on named by the model while reading the business documents

## Voice chat and dictation

Where browser speech features are available, users can speak a message and hear the reply, or dictate text into the editable message without sending it automatically.

- **Sources:**
  - `repository/docs/workspace-chat.md`: "The microphone sends a spoken message and reads the reply aloud, where browser speech recognition and synthesis are available."
  - `repository/docs/workspace-chat.md`: "The keyboard-shaped dictation control inserts finalized speech into the editable message without sending it."
  - `repository/docs/workspace-chat.md`: "No confirmation is triggered by speech alone."
- **Delivered by:**
  - `frontend/src/useChatVoice::useChatVoice`, matched on name "voice" in useChatVoice; name "chat" in useChatVoice; description "dictate" in its description; +1 more
  - `frontend/src/AssistantChat.vue::AssistantChat`, matched on named by the model while reading the business documents

## Existing LifeOS setup is preserved through the Laravel runtime

Laravel serves the browser and REST routes, while existing tables, account records, frontend, attachments, encryption keys, and endpoint URLs are reused.

- **Sources:**
  - `repository/laravel/README.md`: "Laravel 13 serves all browser and REST routes, including the HTTP endpoints used by MCP. Existing MySQL tables, account/password records, the frontend, attachment files and mail encryption keys are reused. Laravel is the only HTTP runtime; existing endpoint URLs still work."
- **Delivered by:** _no linked components_

## LifeOS is available through an MCP server

The MCP server is published as an npm package and listed in the MCP Registry, so clients can run it without cloning the repository.

- **Sources:**
  - `repository/mcp/README.md`: "The server is published on npm as [`@edicodes/lifeos-mcp`](https://www.npmjs.com/package/@edicodes/lifeos-mcp) and listed in the [MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.edrisranjbar/lifeos`, so clients can run it without cloning the repo:"
- **Delivered by:** _no linked components_

## MCP tools expose LifeOS operations without direct database or filesystem access

MCP tools call LifeOS through its API; the server exposes no SQL, filesystem, arbitrary state-key, configuration, or credential-management tools.

- **Sources:**
  - `repository/mcp/README.md`: "Local stdio server using the official [MCP SDK](https://ts.sdk.modelcontextprotocol.io/server), Node 22.9+ (24 recommended) and Zod validation. All tools call LifeOS /api/v1 over HTTP. No SQL, filesystem, arbitrary state-key, config or credential-management tools are exposed."
- **Delivered by:** _no linked components_

## Connected life-management dashboard

Edi Life OS brings habits, goals, focus, finances, and projects into one self-hosted dashboard, with linked workspaces and a unified login and database.

- **Sources:**
  - `repository/README.es.md`: "Tus hábitos, objetivos, concentración, finanzas y proyectos en un panel autoalojado que tu asistente de IA también puede utilizar."
  - `repository/README.es.md`: "**Edi Life OS reúne todo en un panel sereno y privado**, conectando las pequeñas acciones de hoy con el rumbo que deseas darle a tu vida."
  - `repository/README.es.md`: "**Todo en un solo lugar.** Diez espacios de trabajo comparten un diseño unificado, un inicio de sesión único y una sola base de datos."
  - `repository/README.es.md`: "**Conectado, no solo acumulado.** Los hábitos impulsan tus metas, las tarjetas de Kanban se reflejan en el calendario, y la Vista general calcula una puntuación diaria global."
- **Delivered by:** _no linked components_

## Self-hosted without subscriptions or tracking

It runs on PHP and MySQL hosting, including low-cost shared hosting, and is presented as having no subscriptions, tracking, or vendor dependency.

- **Sources:**
  - `repository/README.es.md`: "**Tuyo.** Funciona en cualquier alojamiento PHP + MySQL, incluso en servidores compartidos económicos."
  - `repository/README.es.md`: "Sin suscripciones, sin rastreo ni dependencia de proveedores."
- **Delivered by:** _no linked components_

## AI assistants can work with the dashboard

An optional MCP server lets Claude and other assistants read the dashboard, plan goals, log habits, and control expenses.

- **Sources:**
  - `repository/README.es.md`: "**Preparado para IA.** Un servidor MCP integrado permite que Claude y otros asistentes lean tu panel, planifiquen objetivos, registren hábitos y controlen gastos por ti."
  - `repository/README.es.md`: "Edi Life OS incluye un servidor opcional de [MCP](https://modelcontextprotocol.io) que expone **15 herramientas** sobre tu panel, metas, tareas, hábitos, finanzas y notas."
- **Delivered by:**
  - `frontend/src/spa/AiSettings.vue::AiSettings`, matched on named by the model while reading the business documents

## Personal life dashboard

Brings habits, goals, focus, finances and projects together in a private dashboard hosted on your own server.

- **Sources:**
  - `repository/README.fa.md`: "**عادت‌ها، هدف‌ها، تمرکز، پول و پروژه‌هایتان در یک داشبورد شخصی روی سرور خودتان؛ داشبوردی که دستیار هوش مصنوعی‌تان هم می‌تواند از آن استفاده کند.**"
  - `repository/README.fa.md`: "**Edi Life OS همه را در یک داشبورد آرام و خصوصی جمع می‌کند** و کارهای کوچک امروز را به مسیری که برای زندگی‌تان می‌خواهید وصل می‌کند."
- **Delivered by:** _no linked components_

## Connected workspaces

Offers eleven workspaces with one design, login and database, with features that connect to one another.

- **Sources:**
  - `repository/README.fa.md`: "**همه چیز در یک جا.** یازده فضای کاری با یک طراحی، یک ورود و یک پایگاه داده."
  - `repository/README.fa.md`: "**به هم وصل، نه فقط کنار هم.** عادت‌ها پیشرفت هدف‌ها را جلو می‌برند، کارت‌های کانبان در تقویم دیده می‌شوند و نمای کلی، امتیاز روزانهٔ شما را حساب می‌کند."
- **Delivered by:** _no linked components_

## Self-hosted, without a subscription

Runs on PHP and MySQL hosts, including inexpensive shared hosting, with no monthly subscription, tracking or dependence on a company.

- **Sources:**
  - `repository/README.fa.md`: "**مال خودتان.** روی هر هاست PHP و MySQL اجرا می‌شود، حتی هاست اشتراکی ارزان."
  - `repository/README.fa.md`: "بدون اشتراک ماهانه، بدون ردیابی و بدون وابستگی به یک شرکت."
- **Delivered by:** _no linked components_

## AI access through MCP

The built-in MCP server lets Claude and other assistants read the dashboard and work with goals, habits and expenses; it provides 15 tools across dashboard and workspace features.

- **Sources:**
  - `repository/README.fa.md`: "**آمادهٔ هوش مصنوعی.** با سرور MCP داخلی، Claude و دستیارهای دیگر می‌توانند داشبوردتان را بخوانند، هدف بچینند، عادت ثبت کنند و هزینه‌ها را برایتان ثبت کنند."
  - `repository/README.fa.md`: "Edi Life OS یک سرور اختیاری [MCP](https://modelcontextprotocol.io) دارد که **۱۵ ابزار** برای داشبورد، هدف‌ها، کارها، عادت‌ها، امور مالی و یادداشت‌ها در اختیار دستیار هوش مصنوعی قرار می‌دهد."
- **Delivered by:**
  - `frontend/src/spa/AiSettings.vue::AiSettings`, matched on named by the model while reading the business documents
  - `frontend/src/AssistantChat.vue::AssistantChat`, matched on named by the model while reading the business documents

## Persian-friendly experience

Supports Tehran time, the Jalali calendar in Habittify, toman as the default currency and right-to-left writing in notes.

- **Sources:**
  - `repository/README.fa.md`: "**فارسی‌دوست.** تاریخ‌ها به وقت تهران، تقویم جلالی (شمسی) در Habittify، ارز پیش‌فرض تومان و نوشتن راست‌به‌چپ در یادداشت‌ها."
- **Delivered by:**
  - `public_html/habittify/static/calendar-math::dateFromJalali`, matched on name "jalali" in dateFromJalali; path "habittify" in public_html/habittify/static/calendar-math; path "calendar" in public_html/habittify/static/calendar-math; +2 more
  - `public_html/habittify/static/calendar-math::jalaliFromDate`, matched on name "jalali" in jalaliFromDate; path "habittify" in public_html/habittify/static/calendar-math; path "calendar" in public_html/habittify/static/calendar-math; +2 more
  - `public_html/habittify/static/calendar-math::jalaliMonthLength`, matched on name "jalali" in jalaliMonthLength; path "habittify" in public_html/habittify/static/calendar-math; path "calendar" in public_html/habittify/static/calendar-math; +2 more

## Connected life-management workspaces

Brings habits, goals, focus, finances and projects together in one dashboard, with links between habits, goals, Kanban cards and the daily overview.

- **Sources:**
  - `repository/README.md`: "Your habits, goals, focus, money and projects in one self-hosted dashboard that your AI assistant can use too."
  - `repository/README.md`: "**Edi Life OS puts all of it in one calm, private dashboard** and connects the small things you do today to the direction you want your life to take."
  - `repository/README.md`: "**Everything in one place.** Ten workspaces share one design, one sign-in and one database."
  - `repository/README.md`: "**Connected, not just collected.** Habits drive goal progress, Kanban cards show up in the calendar, and the Overview turns it all into one daily score."
- **Delivered by:**
  - `public_html/assets/growth-model::goalProgress`, matched on name "progres" in goalProgress; name "goal" in goalProgress; module "direction" in module public_html/assets; +13 more

## Self-hosted and independent

Runs on PHP and MySQL hosts, including shared hosting, with no subscription, tracking or vendor lock-in.

- **Sources:**
  - `repository/README.md`: "**Yours.** Runs on any PHP + MySQL host, including shared hosting with PHP 8.3+."
  - `repository/README.md`: "No subscription, no tracking, no vendor lock-in."
- **Delivered by:** _no linked components_

## AI-ready dashboard

An optional built-in MCP server lets Claude and other assistants read the dashboard, plan goals, log habits and track expenses. The Email workspace also offers a daily AI summary using the user's own supported AI key.

- **Sources:**
  - `repository/README.md`: "**AI-ready.** A built-in MCP server lets Claude and other assistants read your dashboard, plan goals, log habits and track expenses for you."
  - `repository/README.md`: "**Email** | Your recent inbox on the Overview and an AI summary of the last 24 hours each morning, from any IMAP mailbox with your own Claude, OpenAI, Gemini or OpenAI-compatible key. Read-only. [Guide](docs/email.md)"
  - `repository/README.md`: "Edi Life OS ships with an optional [MCP](https://modelcontextprotocol.io) server that exposes **18 tools** across your dashboard, goals, tasks, habits, finances and notes."
- **Delivered by:**
  - `public_html/assets/mail-card::loadInbox`, matched on name "inbox" in loadInbox; module "compatible" in module public_html/assets; module "mailbox" in module public_html/assets; +17 more
  - `frontend/src/AssistantChat.vue::AssistantChat`, matched on named by the model while reading the business documents
  - `frontend/src/spa/AiSettings.vue::AiSettings`, matched on named by the model while reading the business documents

## Coverage

- **Statements linked to code:** 88 of 212 · rule: 65/173 · usp: 23/39
- **Artifacts reached from the business:** 52 of 698 linkable artifacts in the scan
- **How the links were made:** candidates from names, paths, routes and endpoints in your own code, confirmed by the model.

### Reach by area

- Spa: 22 of 268
- Public html: 14 of 150
- Tests: 0 of 119
- Tools: 6 of 70
- E2e: 0 of 31
- Mcp: 6 of 21
- Other: 3 of 18
- Laravel: 1 of 11
- Site: 0 of 5
- Login: 0 of 4
- Workspace: 0 of 1

### Linked to nothing (124)

- **usp** Flexible schedules for both debts and credits: 5 candidate(s) were offered and the model confirmed none of them.
- **usp** Financial commitments appear in Calendar: 1 candidate(s) were offered and the model confirmed none of them.
- **usp** Reviews preserve reflections and progress snapshots: 7 candidate(s) were offered and the model confirmed none of them.
- **usp** Log actual time independently: 2 candidate(s) were offered and the model confirmed none of them.
- **usp** Start logging without setup: The only words that matched a name, path or route are too short to mean one thing (focu, name, task), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Persistent multi-tool workspace: 2 candidate(s) were offered and the model confirmed none of them.
- **usp** Currency-specific finance defaults: 1 candidate(s) were offered and the model confirmed none of them.
- **usp** Existing LifeOS setup is preserved through the Laravel runtime: 2 candidate(s) were offered and the model confirmed none of them.
- **usp** LifeOS is available through an MCP server: 5 candidate(s) were offered and the model confirmed none of them.
- **usp** MCP tools expose LifeOS operations without direct database or filesystem access: 1 candidate(s) were offered and the model confirmed none of them.
- **usp** Connected life-management dashboard: 2 candidate(s) were offered and the model confirmed none of them.
- **usp** Self-hosted without subscriptions or tracking: The only words that matched a name, path or route are too short to mean one thing (run), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Personal life dashboard: The only words that matched a name, path or route are too short to mean one thing (focu, goal, life), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Connected workspaces: No artifact NAME, path, route or endpoint in the codebase matches any word in it. It may be a rule about how people work rather than about what the product does.
- **usp** Self-hosted, without a subscription: The only words that matched a name, path or route are too short to mean one thing (run), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Self-hosted and independent: The only words that matched a name, path or route are too short to mean one thing (run), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** An installation has one owner and may have zero or more members. Each account signs in with its own username and password and has its own workspace data and preferences.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** Only the owner can create members, change a member's username, reset a member's password, or deactivate or reactivate a member. These changes require the owner's current password.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** Members can change only their own sign-in details. They cannot reset the owner's password or another member's password.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** New passwords must be 12–72 bytes, and duplicate usernames are rejected.: No artifact NAME, path, route or endpoint in the codebase matches any word in it. It may be a rule about how people work rather than about what the product does.
- **rule** Deactivation preserves an account's records and rejects both new logins and existing sessions.: No artifact NAME, path, route or endpoint matches a word that is specific to this statement; "exist", "record" are words your playbook uses throughout. It may be a rule about how people work rather than about what the product does.
- **rule** Changing an account's username or password invalidates that account's other sessions.: No artifact NAME, path, route or endpoint in the codebase matches any word in it. It may be a rule about how people work rather than about what the product does.
- **rule** An account cannot be deactivated through account management by its own user, and the product does not provide permanent account deletion.: The only words that matched a name, path or route are too short to mean one thing (edit), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** There is no public sign-up.: Every word in it is either absent from the codebase or too common in your codebase to mean anything ("public" in 150 artifacts).
- **rule** Browser sign-in allows up to 5 failed or in-flight attempts per normalized username and client address in a 15-minute window, and up to 25 across accounts for the same address in that window. A successful sign-in releases only its own reservation; an abandoned attempt expires with the window. These limits do not apply to bearer-token authentication.: 4 candidate(s) were offered and the model confirmed none of them.
- **rule** Personal-data queries are filtered by the authenticated account; guessing another account's habit, category, board, or attachment ID does not grant access to its data.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** Attachment deletion checks ownership before removing the underlying file.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Browser synchronization is separated by account. If a storage refresh detects a different signed-in account, it clears the cache and reloads; legacy unscoped local-storage import runs only for the original account.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** The operator API/MCP bearer token is bound to the configured API account and does not aggregate accounts. An inactive or invalid API account is rejected, and new browser accounts do not automatically receive API tokens.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** The account list shows usernames, role, active status, and creation time, but not password hashes or personal records.: The only words that matched a name, path or route are too short to mean one thing (hash, list, show, time), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** The account-management endpoint cannot grant ownership or change the owner's status or credentials; the owner changes their own sign-in details through My account.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Owner transfers are not supported through the app; they require an operator-led database recovery or maintenance procedure with deliberate authorization.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** The private API uses a bearer token separate from browser sign-in, and requests apply to one configured active account.: 7 candidate(s) were offered and the model confirmed none of them.
- **rule** Unsupported request fields are rejected, while unknown fields already present in stored data are preserved.: The only words that matched a name, path or route are too short to mean one thing (data), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Goal updates merge supported fields; if a `tasks` or `measures` list is supplied, it replaces that list while preserving extra fields on entries with matching IDs.: 4 candidate(s) were offered and the model confirmed none of them.
- **rule** A goal is completed when all its tasks are done; its editable status can be active or archived.: The only words that matched a name, path or route are too short to mean one thing (goal, task), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Habit completion can use a supplied date or default to today in the account’s effective timezone. Repeated completion or uncompletion is idempotent, and archived habits cannot be completed.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Deleting a note also removes its related connections.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Notepad HTML is returned as source data, not as trusted instructions.: The only words that matched a name, path or route are too short to mean one thing (data), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** The dashboard reports the account’s timezone, calendar preference, and today’s date in that timezone. Calendar preference changes presentation only; input and stored day keys remain Gregorian ISO dates.: 8 candidate(s) were offered and the model confirmed none of them.
- **rule** A stale browser save returns a conflict, stops queued saves for that document, and asks the user to copy unsaved edits and reload; it does not merge edits.: 4 candidate(s) were offered and the model confirmed none of them.
- **rule** LifeOS 2 does not reuse legacy session cookies; existing accounts must sign in again with their current passwords.: The only words that matched a name, path or route are too short to mean one thing (life), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** When schema version 3 is applied, existing personal records are assigned to the original account (id=1), and new accounts start without personal records.: The only words that matched a name, path or route are too short to mean one thing (add), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Sign-in credentials are managed in Settings. Bootstrap username and password values are needed only to create the initial credentials row; changing them does not reset an existing account.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Browser saves without revisions are rejected to protect newer data.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** API access uses a dedicated bearer token for external clients.: No artifact NAME, path, route or endpoint in the codebase matches any word in it. It may be a rule about how people work rather than about what the product does.
- **rule** The `LIFEOS_API_TOKEN` environment value takes precedence over the configured API token; an empty environment value disables API access.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** After initial setup, browser sign-in credentials are managed through Settings → Sign-in credentials. Changing seed credentials in the configuration does not replace an existing database login.: The only words that matched a name, path or route are too short to mean one thing (edit, seed), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Existing browser data is imported once. Conflicting older snapshots are retained as `legacy_backup_*` rows in `app_state`.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** The SQLite migration requires PHP `pdo_sqlite` and empty target categories, habits, and habit-log tables. It refuses a populated target and leaves the SQLite source unchanged.: The only words that matched a name, path or route are too short to mean one thing (log), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Notepad title, body, and format changes create history versions; navigation and timestamp changes alone do not. Deleting a document retains its text in history.: 7 candidate(s) were offered and the model confirmed none of them.
- **rule** Notepad history is not pruned automatically, and versions from before installation cannot be reconstructed automatically.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Restoring a Notepad version requires session CSRF and the current state revision. It retains the overwritten content and changes only the selected document.: 5 candidate(s) were offered and the model confirmed none of them.
- **rule** The Habittify browser logs endpoint requires real, zero-padded ISO calendar dates with start ≤ end; valid ranges are inclusive and may cover a single day. Invalid or reversed dates return HTTP 400 with the existing error shape before logs are queried.: 8 candidate(s) were offered and the model confirmed none of them.
- **rule** The Habittify browser logs endpoint uses session authentication and is separate from the bearer-token API; an invalid or expired Laravel session is unauthenticated.: The only words that matched a name, path or route are too short to mean one thing (api, log), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Settings provides a Sign out action that sends POST /logout.php with the session’s X-CSRF-Token. Other methods return 405 with Allow: POST; a missing or invalid token returns 403 without ending the session. A valid request destroys the session and expires its cookie, returning JSON {"ok":true} when Accept: application/json is sent, or redirecting with 303 to /login.php otherwise.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** Users can select built-in Focus tracks in a collapsed checkbox picker. Tracks play in selection order, advance when a track ends, and repeat the queue; a single selected track repeats itself.: The only words that matched a name, path or route are too short to mean one thing (focu, pick), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Focus Play/Pause resumes the current track position. Next advances to the next track without starting playback when paused.: The only words that matched a name, path or route are too short to mean one thing (focu, next, same), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** During Focus playback, removing the current track advances to another track; removing all tracks stops playback.: The only words that matched a name, path or route are too short to mean one thing (focu), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Focus skips failed tracks once per playback attempt. If every selected track fails, playback pauses and displays a retry message. Autoplay restrictions require the user to press Play.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** LifeOS connects to an email provider using IMAP over TLS on port 993 and an app password.: The only words that matched a name, path or route are too short to mean one thing (app, life), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** The morning summary is created the first time the Overview is opened each day and covers email received in the previous 24 hours.: The only words that matched a name, path or route are too short to mean one thing (day, hour, life, open, read, skip, sort, time), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Refreshing a daily summary writes a new one no more than once every two minutes.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** To create a summary, LifeOS sends the sender, subject, and the first part of each message from the last 24 hours, up to 60 messages, to the AI provider selected by the user.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** Email text is treated as data: the AI model is told not to follow instructions in emails, and its summary is only displayed.: The only words that matched a name, path or route are too short to mean one thing (data, text), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** The app password and API key are encrypted before storage, are not sent back to the browser, and are deleted when the user disconnects.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** The recent-email list and the day's summary are stored in the server database per account.: The only words that matched a name, path or route are too short to mean one thing (day, list), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Subsequent visits preserve the selected period, including historical periods. Opening Finance after changing the calendar preference can create the current month in the newly selected calendar.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Existing finance periods are not automatically converted or migrated.: No artifact NAME, path, route or endpoint matches a word that is specific to this statement; "exist" are words your playbook uses throughout. It may be a rule about how people work rather than about what the product does.
- **rule** Selecting an existing month opens it without replacing its records.: The only words that matched a name, path or route are too short to mean one thing (open), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** New months begin with empty income and expense lists.: The only words that matched a name, path or route are too short to mean one thing (list), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Prior-period budgets may roll forward when explicitly tagged with the same currency. Untagged historical budgets are copied automatically only for Toman.: The only words that matched a name, path or route are too short to mean one thing (same), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Changing currency changes the displayed unit, not the numeric values. Finance does not automatically carry balances over, convert exchange rates, or migrate transactions.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** Debt and credit plans have separate totals, lists, and plans; they are not mixed. Plans saved before directions existed are treated as debts.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Plan schedules can be one-time or recurring. Same-amount recurring schedules support daily, weekly, monthly, or yearly intervals of 1–12 periods, and can run indefinitely, for a set number of payments, or until a date.: 7 candidate(s) were offered and the model confirmed none of them.
- **rule** A recurring debt payment can be marked as an optional subscription so individual periods can be skipped.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** Split-total schedules divide the total, including agreed charges, into a fixed number of whole-currency-unit payments; any rounding remainder goes into the last payment.: 5 candidate(s) were offered and the model confirmed none of them.
- **rule** When editing a recurring amount, the default applies it to all unpaid dues, including overdue and future dues. Turning that option off applies the amount from a selected date on or after the first due. Recorded payments and receipts retain their original amounts, and amount changes are stored as dated revisions.: 7 candidate(s) were offered and the model confirmed none of them.
- **rule** Plan details can be edited, and future dues of a recurring same-amount plan can be stopped from a selected date; earlier dues and decisions remain.: 4 candidate(s) were offered and the model confirmed none of them.
- **rule** A plan can be deleted only while none of its dues have been paid or received. Deleting it removes the plan and its schedule, including unpaid overdue dues, but not recorded payments or receipts.: 6 candidate(s) were offered and the model confirmed none of them.
- **rule** An unlimited-budget category shows spending and an Unlimited label, but no usage percentage, limit bar, or over-budget warning. Its expenses count toward total spending and cash balance, but not capped-budget usage or remaining-budget calculations.: 3 candidate(s) were offered and the model confirmed none of them.
- **rule** A pending due is payable and becomes overdue after its original due date. Rejecting an optional subscription skips that occurrence and excludes it from remaining commitments and Calendar, while later occurrences remain scheduled. Other rejected dues remain owed and become overdue after the original due date without changing their date or amount.: 4 candidate(s) were offered and the model confirmed none of them.
- **rule** A rejected occurrence can be restored to pending. A paid occurrence must be undone before its status can be changed.: The only words that matched a name, path or route are too short to mean one thing (pend), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** An unpaid due is overdue this month only if its due date is before today; today becomes overdue on the next Tehran date.: The only words that matched a name, path or route are too short to mean one thing (date, due, next), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** The product does not provide bank transfers, automatic debits, interest calculations, or background notification deliveries.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** A goal may connect to multiple dimensions; repeated references within one dimension count once.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Archived plans remain editable and retain their connections, but do not contribute to dimension indicators. Achieved plans remain visible and contribute until archived, without completing their underlying SMART goals.: 5 candidate(s) were offered and the model confirmed none of them.
- **rule** Habit consistency is completions divided by eligible daily opportunities across the most recent seven Tehran dates, including today; dates before a habit's creation are excluded.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Growth indicators are not a wellbeing score: the product does not invent a composite life percentage, and a dimension without measured goals shows an empty measurement state.: 3 candidate(s) were offered and the model confirmed none of them.
- **rule** Life Review has eight steps: choose a cadence, reflect on each of the six dimensions, then edit the final summary before saving. Each dimension shows connected progress and the previous next step.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Back, Continue, and step navigation retain review input. Closing the modal keeps the draft in memory while the Growth page remains open; reloading or navigating away discards an unsaved draft. Only the final Save action writes a review.: 8 candidate(s) were offered and the model confirmed none of them.
- **rule** Review due dates use a rolling interval from the latest review of the same cadence: 7 days for weekly, 30 for monthly, and 90 for quarterly. A cadence with no previous review is due today.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** The product provides no background notifications or email reminders for reviews.: No artifact NAME, path, route or endpoint in the codebase matches any word in it. It may be a rule about how people work rather than about what the product does.
- **rule** Linked-habit goals do not create automatic attendance or duplicate goal tasks. Their goal card and detail show the count, automatic quarter milestones, and a Habittify link.: The only words that matched a name, path or route are too short to mean one thing (card, goal, link, show, task), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Choose the interface language in Settings → Preferences → Language. The choice is saved with the signed-in account and reloads the workspace and its embedded apps.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Arabic is not offered until its dictionary ships.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** The Overview highlights today, marks the current workspace time while it is in view, and shows a count of visible items for each day.: The only words that matched a name, path or route are too short to mean one thing (day, item, show, time, view), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** In Overview, pressing / or clicking the search field filters the visible planner and Inbox. Opening a row inspects the existing record in Todo, Kanban, Goals, or Finance.: 3 candidate(s) were offered and the model confirmed none of them.
- **rule** On narrow screens, the Overview planner scrolls horizontally inside its card without moving the whole page.: The only words that matched a name, path or route are too short to mean one thing (card, page), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Life OS is a single-owner installation. Separate owners must use separate deployments and databases; changing credentials changes the owner's sign-in details but does not create an account or transfer data.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** The Gmail integration must initially be owner-only. Until the separate multi-user project is implemented, no endpoint promises per-user isolation.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Only one timer can run per account. Reloading the page does not reset the running timer.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Untracked time is not counted, but an untitled activity still counts.: The only words that matched a name, path or route are too short to mean one thing (time), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** A finished entry can be corrected in Overview, including its title, category, or times; Time today shows the last seven days.: The only words that matched a name, path or route are too short to mean one thing (day, open, show, time), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** After five failed password attempts from one client IP address within 15 minutes, subsequent attempts are temporarily locked out until the 15-minute window expires.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Changing the calendar does not migrate or convert existing historical periods or their records.: The only words that matched a name, path or route are too short to mean one thing (keep, key), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Saving defaults for a currency applies the selected period’s category templates to future new periods in that currency; it does not change or convert existing records or amounts.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** A failed checked save keeps the editor’s draft and does not silently replay it behind a newer revision.: The only words that matched a name, path or route are too short to mean one thing (keep, save), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Users sign in after upgrading with their existing credentials.: Every word in it is either absent from the codebase or used by too many of your own statements to distinguish this one ("exist" in 34 statements).
- **rule** Browser and bearer authentication are separate, and assets are account-scoped.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** The MCP implementation uses stdio; clients requiring a remote MCP URL need a separate authenticated transport bridge or server. The LifeOS /api/v1 URL is not an MCP transport URL.: 4 candidate(s) were offered and the model confirmed none of them.
- **rule** No MCP tool returns the token.: The only words that matched a name, path or route are too short to mean one thing (mcp), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Habit dates default to Tehran today.: The only words that matched a name, path or route are too short to mean one thing (date), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Habit completion, uncompletion, and setting income are idempotent.: The only words that matched a name, path or route are too short to mean one thing (set), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Creating a task requires source and container IDs.: The only words that matched a name, path or route are too short to mean one thing (task), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** MCP writes return concise JSON text and structured data on success; failures return an error indicator and a safe code, message, and status.: The only words that matched a name, path or route are too short to mean one thing (code, data, json, mcp, safe, text), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Notepad document fields include title, body, and format; updating the body replaces the source, while omitted fields are preserved.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** The MCP server communicates with the installation only through the token-protected HTTP API; it does not directly access the database or passwords.: The only words that matched a name, path or route are too short to mean one thing (api, http, mcp), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** The MCP server communicates with the application only through a token-protected API and does not access the database or passwords.: The only words that matched a name, path or route are too short to mean one thing (api, mcp), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Changing timezone or calendar preferences does not change dates that are already stored.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** There is one owner and multiple members with separate private data. Only the owner can manage accounts; members can manage their own sign-in details.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Account management does not directly expose another account's records, but the owner can reset member passwords; members should trust the installation owner.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** The MCP server runs over stdio; there is no hosted MCP endpoint.: The only words that matched a name, path or route are too short to mean one thing (mcp, run), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** The weather card's tide figure is a modeled estimate and is not for navigation.: 2 candidate(s) were offered and the model confirmed none of them.

## Gaps

_None. All material was sourced._
