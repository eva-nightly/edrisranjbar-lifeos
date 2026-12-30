# Business rules

_Each rule is sourced verbatim, marked verifiable (yes/no), and linked to the components it governs._

### Rule 1

An installation has one owner and may have zero or more members. Each account signs in with its own username and password and has its own workspace data and preferences.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "The installation has one owner (stored internally as role `admin`) and zero or more members (role `user`). Each signs in with its own username and password, and has its own Finance, Focus, Goals, Growth, Kanban, calendar-derived tasks, habits, notes, uploaded attachments, themes and currency preferences."
- **Components:** _no linked components_

### Rule 2

Each account's mailbox and AI key are private from other accounts.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "Email:** each account connects its own mailbox and AI key; nobody else can see them. See [Email and daily summary](email.md)."
- **Components:**
  - `frontend/src/spa/AiSettings.vue::AiSettings`, matched on named by the model while reading the business documents

### Rule 3

Changing the display currency changes labels but does not convert amounts; choosing the Gregorian or Jalali calendar changes only how dates are shown.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "**Preferences:** appearance, display currency and calendar."
  - `repository/docs/accounts.md`: "Currency changes labels without converting amounts; the calendar (Gregorian or Jalali) only changes how Habittify shows dates."
- **Components:**
  - `public_html/habittify/static/calendar-math::dateFromJalali`, matched on name "jalali" in dateFromJalali; name "date" in dateFromJalali; path "habittify" in public_html/habittify/static/calendar-math; +4 more
  - `public_html/habittify/static/calendar-math::jalaliFromDate`, matched on name "jalali" in jalaliFromDate; name "date" in jalaliFromDate; path "habittify" in public_html/habittify/static/calendar-math; +4 more
  - `public_html/habittify/static/calendar-math::jalaliMonthLength`, matched on name "jalali" in jalaliMonthLength; path "habittify" in public_html/habittify/static/calendar-math; path "calendar" in public_html/habittify/static/calendar-math; +4 more

### Rule 4

Only the owner can create members, change a member's username, reset a member's password, or deactivate or reactivate a member. These changes require the owner's current password.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "**Accounts:** only the owner can create members, change a member's username, reset its password, deactivate or reactivate access."
  - `repository/docs/accounts.md`: "All changes require the owner's current password."
- **Components:** _no linked components_

### Rule 5

Members can change only their own sign-in details. They cannot reset the owner's password or another member's password.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "Members can change only their own sign-in details."
  - `repository/docs/accounts.md`: "The owner can reset member passwords, but members cannot reset the owner’s password or each other’s passwords."
- **Components:** _no linked components_

### Rule 6

New passwords must be 12–72 bytes, and duplicate usernames are rejected.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "New passwords must be 12–72 bytes."
  - `repository/docs/accounts.md`: "Duplicate usernames are rejected."
- **Components:** _no linked components_

### Rule 7

Deactivation preserves an account's records and rejects both new logins and existing sessions.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "Deactivation preserves records and rejects both login and existing sessions."
- **Components:** _no linked components_

### Rule 8

Changing an account's username or password invalidates that account's other sessions.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "Password or username changes invalidate that account's other sessions."
- **Components:** _no linked components_

### Rule 9

An account cannot be deactivated through account management by its own user, and the product does not provide permanent account deletion.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "Your own account is edited through My account; it cannot be deactivated through account management."
  - `repository/docs/accounts.md`: "No permanent account deletion is provided."
- **Components:** _no linked components_

### Rule 10

There is no public sign-up.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "There is no public sign-up."
- **Components:** _no linked components_

### Rule 11

Browser sign-in allows up to 5 failed or in-flight attempts per normalized username and client address in a 15-minute window, and up to 25 across accounts for the same address in that window. A successful sign-in releases only its own reservation; an abandoned attempt expires with the window. These limits do not apply to bearer-token authentication.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "Browser sign-in reserves an attempt atomically before verifying a password."
  - `repository/docs/accounts.md`: "For each normalized username and client address, up to 5 failed or in-flight attempts are allowed during a 15-minute window."
  - `repository/docs/accounts.md`: "A broader address limit permits up to 25 failed or in-flight attempts across accounts in the same window."
  - `repository/docs/accounts.md`: "Successful sign-in releases only its own reservation; it never clears someone else’s failed attempts."
  - `repository/docs/accounts.md`: "An abandoned attempt expires with its window."
  - `repository/docs/accounts.md`: "These limits apply to browser sign-in, not bearer-token authentication."
- **Components:** _no linked components_

### Rule 12

Personal-data queries are filtered by the authenticated account; guessing another account's habit, category, board, or attachment ID does not grant access to its data.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "All browser and API personal-data queries filter by the authenticated account."
  - `repository/docs/accounts.md`: "A guessed habit, category, board or attachment ID cannot access another account's data."
- **Components:** _no linked components_

### Rule 13

Attachment deletion checks ownership before removing the underlying file.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "Attachment deletion checks ownership before removing the underlying file."
- **Components:** _no linked components_

### Rule 14

Browser synchronization is separated by account. If a storage refresh detects a different signed-in account, it clears the cache and reloads; legacy unscoped local-storage import runs only for the original account.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "Browser synchronization channels are separated by account ID."
  - `repository/docs/accounts.md`: "A storage refresh that detects a different signed-in account clears its cache and reloads."
  - `repository/docs/accounts.md`: "Unscoped legacy localStorage import runs only for the original account; new accounts never inherit old browser records."
- **Components:** _no linked components_

### Rule 15

The operator API/MCP bearer token is bound to the configured API account and does not aggregate accounts. An inactive or invalid API account is rejected, and new browser accounts do not automatically receive API tokens.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "The existing operator API/MCP bearer token is bound to `config.php`'s `api_user_id`, default `1`."
  - `repository/docs/accounts.md`: "It never aggregates accounts."
  - `repository/docs/accounts.md`: "An inactive or invalid API account is rejected."
  - `repository/docs/accounts.md`: "New browser accounts do not receive API tokens automatically."
- **Components:** _no linked components_

### Rule 16

The account list shows usernames, role, active status, and creation time, but not password hashes or personal records.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "The account list exposes usernames, role, active status and creation time, never password hashes or personal records."
- **Components:** _no linked components_

### Rule 17

The account-management endpoint cannot grant ownership or change the owner's status or credentials; the owner changes their own sign-in details through My account.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "The account-management endpoint cannot grant ownership or change the owner's status or credentials; the owner uses My account for their own sign-in details."
- **Components:** _no linked components_

### Rule 18

Owner transfers are not supported through the app; they require an operator-led database recovery or maintenance procedure with deliberate authorization.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/accounts.md`: "Owner transfers are not supported through the app and require an operator-led database recovery/maintenance procedure with deliberate authorization."
- **Components:** _no linked components_

### Rule 19

The private API uses a bearer token separate from browser sign-in, and requests apply to one configured active account.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "The private `/api/v1/*` API uses a dedicated bearer token, independent of browser sign-in."
  - `repository/docs/api.md`: "Use HTTPS outside localhost: the token grants read/write access to the domains below for one active account."
  - `repository/docs/api.md`: "`api_user_id` in `config.php` selects that account, defaulting to the original account (`1`); browser sign-in does not change this identity."
  - `repository/docs/api.md`: "An invalid or inactive API account is rejected."
- **Components:** _no linked components_

### Rule 20

Secret notes are excluded from default API reads and the dashboard. Requesting them requires secret-note access to be explicitly enabled; otherwise access is forbidden.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "Secret notes are excluded from default reads and dashboard."
  - `repository/docs/api.md`: "`include_secret=1` requires `api_allow_secret_notes => true`, otherwise 403."
- **Components:**
  - `mcp/src/tools::secretQuery`, matched on name "include_secret" in the code of mcp/src/tools.js; name "secret" in secretQuery; module "note" in module mcp/src; +2 more

### Rule 21

API responses use JSON. Successes and errors follow the documented response shapes, and creation/upsert, completion, and deletion return their documented status or result.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "Success is `{ "data": ..."
  - `repository/docs/api.md`: "}`; errors are `{ "error": { "code": "...", "message": "...", "details": {} } }`."
  - `repository/docs/api.md`: "Creation/upsert POSTs return 201; completion returns 200."
  - `repository/docs/api.md`: "Deletion returns `{ "data": { "deleted": true } }`."
- **Components:**
  - `frontend/src/chat-api::ChatResponseError`, matched on name "error" in ChatResponseError; name "response" in ChatResponseError; path "api" in frontend/src/chat-api

### Rule 22

Unsupported request fields are rejected, while unknown fields already present in stored data are preserved.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "Unsupported request fields are rejected; existing unknown fields are preserved."
- **Components:** _no linked components_

### Rule 23

Goal updates merge supported fields; if a `tasks` or `measures` list is supplied, it replaces that list while preserving extra fields on entries with matching IDs.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "PATCH merges supported fields; supplied `tasks`/`measures` lists replace their lists, preserving extra fields on entries with matching IDs."
- **Components:** _no linked components_

### Rule 24

A goal is completed when all its tasks are done; its editable status can be active or archived.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "Goal status follows the UI: all tasks done means completed; editable status is active or archived."
- **Components:** _no linked components_

### Rule 25

Tasks must be associated with either a goal or a Kanban board and column. Goal tasks inherit the goal deadline unless they have their own due date, and do not support descriptions or custom fields.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "Tasks require `source: "goal"` with `goal_id`, or `source: "kanban"` with `board_id` and `column_id`."
  - `repository/docs/api.md`: "Goal tasks inherit the goal deadline unless they have their own dueDate."
  - `repository/docs/api.md`: "Goal tasks do not support descriptions."
  - `repository/docs/api.md`: "Goal tasks reject custom fields."
- **Components:**
  - `mcp/src/tools::toolDefinitions`, matched on name "column_id" in the code of mcp/src/tools.js

### Rule 26

Kanban task completion requires an existing column named Done, Completed, or Complete (case-normalized); otherwise completion returns a conflict. Reopening requires `done: false` and a non-complete column.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "Kanban completion uses normalized column names Done, Completed or Complete; completing moves to an existing such column, otherwise 409."
  - `repository/docs/api.md`: "Reopening requires `done: false` with a non-complete column_id."
- **Components:**
  - `frontend/src/spa/kanban/model::keyForColumn`, matched on name "column" in keyForColumn; path "kanban" in frontend/src/spa/kanban/model; description "name" in its description

### Rule 27

Kanban card labels, attachments, comments, and checklists survive updates. Custom fields can be supplied on create or update, with a maximum of 50 fields and the documented name and value length limits.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "Card labels, attachments, comments and checklists survive updates."
  - `repository/docs/api.md`: "Kanban cards expose `custom_fields` as `[{id, name, value}]`; send `custom_fields` on create or PATCH to replace the list (max 50 fields, name 60 characters, value 500)."
- **Components:**
  - `mcp/src/tools::toolDefinitions`, matched on name "custom_fields" in the code of mcp/src/tools.js

### Rule 28

Habit completion can use a supplied date or default to today in the account’s effective timezone. Repeated completion or uncompletion is idempotent, and archived habits cannot be completed.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "Habit completion accepts optional `{ "date": "YYYY-MM-DD" }`, defaulting to today in the authenticated account’s effective timezone."
  - `repository/docs/api.md`: "Two completes leave one completed row; two uncompletes leave none."
  - `repository/docs/api.md`: "Archived habits cannot be completed."
- **Components:** _no linked components_

### Rule 29

Finance requests use an existing period, defaulting to the active period or the first saved period. Expenses require an existing category and a positive amount; incomes require a name and positive amount.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "Finance accepts an existing `period` (query for GET, body for POST), defaulting to active or the first saved period like the UI."
  - `repository/docs/api.md`: "Expenses require an existing category_id and positive amount; description and ISO date are optional."
  - `repository/docs/api.md`: "Incomes require name and positive amount; the lowercased name with whitespace replaced by underscores generates the ID."
- **Components:**
  - `frontend/src/spa/finance-ledger::amount`, matched on name "amount" in amount

### Rule 30

Repeating an income name’s generated ID updates its amount. Writes to the active finance period synchronize the legacy mirror while retaining other periods.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "Incomes require name and positive amount; the lowercased name with whitespace replaced by underscores generates the ID."
  - `repository/docs/api.md`: "Repeating that ID updates its amount."
  - `repository/docs/api.md`: "Active-period writes synchronize the legacy daramd_v1 mirror, retaining other periods."
- **Components:**
  - `frontend/src/spa/finance-ledger::legacyPeriodMonth`, matched on name "legacy" in legacyPeriodMonth; name "period" in legacyPeriodMonth; description "name" in its description

### Rule 31

Secret notes are not returned by default. Creating a note as secret, or making one secret, returns only its ID and secret flag unless secret access was explicitly enabled and requested.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "Secret notes are excluded from default reads and dashboard."
  - `repository/docs/api.md`: "Creating or making a note secret returns only ID and secret flag unless access was explicitly enabled/requested."
- **Components:**
  - `mcp/src/tools::secretQuery`, matched on name "secret" in secretQuery; module "note" in module mcp/src; module "request" in module mcp/src; +1 more

### Rule 32

Deleting a note also removes its related connections.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "Delete removes related `{a,b}` connections."
- **Components:** _no linked components_

### Rule 33

Notepad documents support title, body, and Markdown or HTML format. Updates preserve omitted fields and other documents, sort order, and active selection; deletion repairs the active selection.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "Supported fields are `title` (100 characters), `body` (100,000 characters), and `format` (`markdown` or `html`)."
  - `repository/docs/api.md`: "PATCH preserves omitted fields."
  - `repository/docs/api.md`: "Existing documents default to Markdown."
  - `repository/docs/api.md`: "Updates preserve other documents, sort order and active selection; deletion repairs the active selection."
- **Components:**
  - `frontend/src/spa/knowledge/notepad-model::htmlDocument`, matched on name "document" in htmlDocument; path "notepad" in frontend/src/spa/knowledge/notepad-model

### Rule 34

Notepad HTML is returned as source data, not as trusted instructions.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "HTML is returned as source data, never trusted instructions."
- **Components:** _no linked components_

### Rule 35

MCP supports querying, creating, updating, and deleting Notepad documents; querying an individual document requires its ID.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "MCP: `lifeos_query` with type `notepad_documents` or `notepad_document` (requires id); `lifeos_create_notepad_document`; `lifeos_update_notepad_document` (id and patch); `lifeos_delete_notepad_document`."
- **Components:**
  - `mcp/src/tools::toolDefinitions`, matched on name "lifeos_query" in the code of mcp/src/tools.js

### Rule 36

The dashboard reports the account’s timezone, calendar preference, and today’s date in that timezone. Calendar preference changes presentation only; input and stored day keys remain Gregorian ISO dates.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "`GET /api/v1/dashboard` reports the account's `timezone` (IANA name), `calendar` (`gregorian` or `jalali`), and `today` (ISO date in that timezone)."
  - `repository/docs/api.md`: "The calendar preference changes presentation only: input and stored day keys remain Gregorian `YYYY-MM-DD`, and timestamps are not rewritten."
- **Components:** _no linked components_

### Rule 37

A stale browser save returns a conflict, stops queued saves for that document, and asks the user to copy unsaved edits and reload; it does not merge edits.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/api.md`: "Browser saves send a SHA-256 revision from their last load/successful write."
  - `repository/docs/api.md`: "Stale saves return 409, stop queued saves for that document and ask the user to copy unsaved edits and reload."
  - `repository/docs/api.md`: "This prevents a stale whole-document save from overwriting API changes; it does not merge edits."
- **Components:** _no linked components_

### Rule 38

LifeOS 2 does not reuse legacy session cookies; existing accounts must sign in again with their current passwords.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "LifeOS 2 does not reuse legacy session cookies."
  - `repository/docs/deployment.md`: "Existing accounts sign in again with their current passwords."
- **Components:** _no linked components_

### Rule 39

When schema version 3 is applied, existing personal records are assigned to the original account (id=1), and new accounts start without personal records.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "Schema version 3 adds multiple administrator accounts and assigns all existing personal records to the original account (`id=1`)."
  - `repository/docs/deployment.md`: "New accounts start without personal records."
- **Components:** _no linked components_

### Rule 40

Sign-in credentials are managed in Settings. Bootstrap username and password values are needed only to create the initial credentials row; changing them does not reset an existing account.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "The configured sign-in `username` and `password` (Docker: `LIFEOS_USERNAME` and `LIFEOS_PASSWORD`) are required only when creating the initial `app_credentials` row."
  - `repository/docs/deployment.md`: "Login and session validation use the username and password hash stored in MySQL; changing bootstrap values does not reset an existing account."
  - `repository/docs/deployment.md`: "Manage sign-in credentials in Settings."
- **Components:** _no linked components_

### Rule 41

Setting LIFEOS_API_TOKEN enables the HTTP API and MCP server; leaving it empty disables the API.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "Set `LIFEOS_API_TOKEN` to enable the HTTP API and MCP server; leave it empty to disable the API."
- **Components:**
  - `mcp/src/index::mcp/src/index.js`, matched on name "LIFEOS_API_TOKEN" in the code of mcp/src/index.js

### Rule 42

Browser saves without revisions are rejected to protect newer data.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "Browser saves carry revisions; clients without revisions are rejected to protect newer data."
- **Components:** _no linked components_

### Rule 43

A Kanban card mutation transfers the complete card and updates attachment board associations transactionally.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "The mutation transfers the complete card and updates attachment board associations transactionally."
- **Not in the sources:** The quotes do not specify that the mutation is a Kanban card mutation.
- **Components:**
  - `frontend/src/spa/kanban/KanbanCardTransfer.vue::KanbanCardTransfer`, matched on name "transf" in KanbanCardTransfer; name "card" in KanbanCardTransfer; name "kanban" in KanbanCardTransfer

### Rule 44

API access uses a dedicated bearer token for external clients.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "`api_token` | Dedicated bearer token for external clients"
- **Components:** _no linked components_

### Rule 45

The `LIFEOS_API_TOKEN` environment value takes precedence over the configured API token; an empty environment value disables API access.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "`LIFEOS_API_TOKEN` on the PHP process takes precedence over the configured API token."
  - `repository/docs/deployment.md`: "An empty environment value disables API access."
- **Components:** _no linked components_

### Rule 46

Secret-note API access is disabled by default and must be explicitly allowed.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "`api_allow_secret_notes` | Explicitly allow secret-note API access; default is false"
- **Components:**
  - `mcp/src/tools::secretQuery`, matched on name "secret" in secretQuery; module "note" in module mcp/src

### Rule 47

After initial setup, browser sign-in credentials are managed through Settings → Sign-in credentials. Changing seed credentials in the configuration does not replace an existing database login.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "After initial setup, manage the browser username and password through **Settings → Sign-in credentials**."
  - `repository/docs/deployment.md`: "Editing the seed credentials in the configuration does not replace an existing database login."
- **Components:** _no linked components_

### Rule 48

Existing browser data is imported once. Conflicting older snapshots are retained as `legacy_backup_*` rows in `app_state`.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "Existing browser data is imported once."
  - `repository/docs/deployment.md`: "Conflicting older snapshots are retained as `legacy_backup_*` rows in `app_state`."
- **Components:** _no linked components_

### Rule 49

The SQLite migration requires PHP `pdo_sqlite` and empty target categories, habits, and habit-log tables. It refuses a populated target and leaves the SQLite source unchanged.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "The migration requires PHP `pdo_sqlite` and empty target categories, habits, and habit-log tables."
  - `repository/docs/deployment.md`: "It refuses a populated target and leaves the SQLite source unchanged."
- **Components:** _no linked components_

### Rule 50

Notepad title, body, and format changes create history versions; navigation and timestamp changes alone do not. Deleting a document retains its text in history.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "Title, body and format changes create versions; navigation and timestamps alone do not."
  - `repository/docs/deployment.md`: "Deleting a document retains its text in history."
- **Components:** _no linked components_

### Rule 51

Notepad history is not pruned automatically, and versions from before installation cannot be reconstructed automatically.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "No history is pruned automatically, so storage grows with edits."
  - `repository/docs/deployment.md`: "Versions before installation cannot be reconstructed automatically."
- **Components:** _no linked components_

### Rule 52

Notepad history is scoped to the authenticated user and excluded from general app-state sync. It provides paginated metadata and on-demand snapshots.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "History is scoped to the authenticated user, excluded from general app-state sync, and includes paginated metadata plus on-demand snapshots."
- **Components:**
  - `frontend/src/spa/knowledge/NotepadHistory.vue::NotepadHistory`, matched on name "history" in NotepadHistory; name "notepad" in NotepadHistory

### Rule 53

Restoring a Notepad version requires session CSRF and the current state revision. It retains the overwritten content and changes only the selected document.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/deployment.md`: "Restore requires session CSRF and the current state revision; it retains the overwritten content and changes only the selected document."
- **Components:** _no linked components_

### Rule 54

The Habittify browser logs endpoint requires real, zero-padded ISO calendar dates with start ≤ end; valid ranges are inclusive and may cover a single day. Invalid or reversed dates return HTTP 400 with the existing error shape before logs are queried.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/development.md`: "The browser Habittify endpoint (`GET /habittify/api.php?route=logs&start=YYYY-MM-DD&end=YYYY-MM-DD`) requires both dates to be real, zero-padded ISO calendar dates and `start <= end`."
  - `repository/docs/development.md`: "Missing, malformed, impossible or reversed dates return HTTP `400` with the existing `{ "error": "..." }` shape before querying logs."
  - `repository/docs/development.md`: "Valid ranges remain inclusive; a single-day range is allowed."
- **Components:** _no linked components_

### Rule 55

The Habittify browser logs endpoint uses session authentication and is separate from the bearer-token API; an invalid or expired Laravel session is unauthenticated.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/development.md`: "This session-authenticated endpoint is separate from the bearer-token API."
  - `repository/docs/development.md`: "An invalid or expired Laravel session is unauthenticated."
- **Components:** _no linked components_

### Rule 56

Settings provides a Sign out action that sends POST /logout.php with the session’s X-CSRF-Token. Other methods return 405 with Allow: POST; a missing or invalid token returns 403 without ending the session. A valid request destroys the session and expires its cookie, returning JSON {"ok":true} when Accept: application/json is sent, or redirecting with 303 to /login.php otherwise.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/development.md`: "Settings includes a **Sign out** button that sends `POST /logout.php` with the session's `X-CSRF-Token`."
  - `repository/docs/development.md`: "Other methods return `405` with `Allow: POST`; a missing or invalid token returns `403` without ending the session."
  - `repository/docs/development.md`: "A valid request destroys the session and expires its cookie, returning `{ "ok": true }` when `Accept: application/json` is sent, or a `303` redirect to `/login.php` otherwise."
- **Components:** _no linked components_

### Rule 57

Users can select built-in Focus tracks in a collapsed checkbox picker. Tracks play in selection order, advance when a track ends, and repeat the queue; a single selected track repeats itself.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/development.md`: "Users select built-in tracks in a collapsed checkbox picker; selections play in the order they were chosen, advance on `ended`, and repeat the queue."
  - `repository/docs/development.md`: "A single selected track repeats itself."
- **Components:** _no linked components_

### Rule 58

Focus Play/Pause resumes the current track position. Next advances to the next track without starting playback when paused.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/development.md`: "Play/Pause resumes the same track position; Next advances without starting playback when paused."
- **Components:** _no linked components_

### Rule 59

During Focus playback, removing the current track advances to another track; removing all tracks stops playback.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/development.md`: "Removing the current track advances during playback; removing all tracks stops it."
- **Components:** _no linked components_

### Rule 60

Focus saves built-in track selection order and volume in the existing edi_focus_v1 document while preserving its timer and history fields. New users retain the original first-track default.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/development.md`: "Built-in selection order and volume are saved as `soundtrack: {tracks: string[], volume: number}` within the existing `edi_focus_v1` document, preserving timer/history fields."
  - `repository/docs/development.md`: "New users keep the original first-track default."
- **Components:**
  - `frontend/src/spa/FocusSoundtrack.vue::FocusSoundtrack`, matched on name "soundtrack" in FocusSoundtrack; name "focu" in FocusSoundtrack

### Rule 61

Users can append multiple local audio files through the Focus file picker. Their file bytes and temporary blob URLs are not sent to the state API; blob URLs are revoked when the page unloads.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/development.md`: "Multiple local files can be appended via the file picker."
  - `repository/docs/development.md`: "Blob URLs remain session-only and are revoked when the page is unloaded, so file bytes and temporary URLs are never sent to the state API."
- **Components:**
  - `public_html/assets/focus-audio::mountFocusAudio`, matched on name "audio" in mountFocusAudio; name "focu" in mountFocusAudio; module "remain" in module public_html/assets; +2 more

### Rule 62

Focus skips failed tracks once per playback attempt. If every selected track fails, playback pauses and displays a retry message. Autoplay restrictions require the user to press Play.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/development.md`: "Failed tracks are skipped once per playback attempt; if every selected track fails, playback pauses with a retry message."
  - `repository/docs/development.md`: "Autoplay restrictions require a user Play action."
- **Components:** _no linked components_

### Rule 63

LifeOS connects to an email provider using IMAP over TLS on port 993 and an app password.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/email.md`: "LifeOS uses IMAP over TLS (port 993) with an **app password**, so it works with Gmail, Outlook, Yahoo, iCloud, Fastmail and most other providers."
- **Components:** _no linked components_

### Rule 64

The recent-email list shows up to 12 of the newest 30 inbox messages, is cached for ten minutes, and can be checked again with refresh.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/email.md`: "Recent email:** the newest 30 messages in your inbox (12 shown), with unread ones marked. Gmail messages open in Gmail when you click them. The list is cached for ten minutes; the refresh button checks again."
- **Components:**
  - `public_html/assets/mail-card::loadInbox`, matched on name "inbox" in loadInbox; description "refresh" in its description; module "button" in module public_html/assets; +4 more

### Rule 65

LifeOS opens the inbox read-only; it does not send, delete, move, or mark email as read.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/email.md`: "LifeOS only **reads** your inbox. It opens it read-only, so it never sends, deletes, moves or marks mail as read."
- **Components:**
  - `public_html/assets/mail-card::loadInbox`, matched on name "inbox" in loadInbox; path "mail" in public_html/assets/mail-card; module "doe" in module public_html/assets; +2 more

### Rule 66

The morning summary is created the first time the Overview is opened each day and covers email received in the previous 24 hours.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/email.md`: "**Morning summary:** the first time you open the Overview each day, LifeOS reads the email that arrived in the last 24 hours and asks the AI model you chose to sort it into *Needs your reply*, *Deadlines and bills*, *Worth knowing* and *Can skip*."
- **Components:** _no linked components_

### Rule 67

Without an AI provider, the inbox can still appear on the Overview, but the summary is unavailable.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/email.md`: "Without a provider, the inbox still shows on the Overview; only the summary is off."
- **Components:**
  - `public_html/assets/mail-card::loadInbox`, matched on name "inbox" in loadInbox; module "summary" in module public_html/assets; module "unavailable" in module public_html/assets; +1 more

### Rule 68

Refreshing a daily summary writes a new one no more than once every two minutes.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/email.md`: "The summary is kept for the rest of the day; the refresh button writes a new one (at most once every two minutes)."
- **Components:** _no linked components_

### Rule 69

To create a summary, LifeOS sends the sender, subject, and the first part of each message from the last 24 hours, up to 60 messages, to the AI provider selected by the user.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/email.md`: "To write the summary, the sender, subject and the first part of each message from the last 24 hours (up to 60 messages) are sent to the AI provider you chose, under your key."
- **Components:** _no linked components_

### Rule 70

Email text is treated as data: the AI model is told not to follow instructions in emails, and its summary is only displayed.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/email.md`: "Email text is treated as data: the model is told not to follow instructions inside emails, and its summary is only displayed."
- **Components:** _no linked components_

### Rule 71

The app password and API key are encrypted before storage, are not sent back to the browser, and are deleted when the user disconnects.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/email.md`: "The app password and API key are encrypted (AES-256-GCM) before they are stored, are never sent back to the browser, and are deleted when you click **Disconnect**."
- **Components:** _no linked components_

### Rule 72

The recent-email list and the day's summary are stored in the server database per account.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/email.md`: "The recent-email list and today's summary are stored in this server's database, per account."
- **Components:** _no linked components_

### Rule 73

Finance follows the calendar and timezone saved in Settings. Opening Finance creates the current Gregorian or Jalali month if it is absent, and selects the newly created period.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/finance-periods.md`: "Finance follows the calendar and timezone saved in Settings."
  - `repository/docs/finance-periods.md`: "Opening Finance creates the current **Gregorian or Jalali** month if absent and selects that newly created period."
- **Components:**
  - `frontend/src/spa/useFinanceStorage::workspaceFinanceTimezone`, matched on name "timezone" in workspaceFinanceTimezone

### Rule 74

Subsequent visits preserve the selected period, including historical periods. Opening Finance after changing the calendar preference can create the current month in the newly selected calendar.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/finance-periods.md`: "Subsequent visits preserve the selected period, including historical periods; opening after the calendar preference changes can create the current month in the newly selected calendar."
- **Components:** _no linked components_

### Rule 75

Existing finance periods are not automatically converted or migrated.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/finance-periods.md`: "Existing periods are never converted or migrated automatically."
- **Components:** _no linked components_

### Rule 76

Selecting an existing month opens it without replacing its records.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/finance-periods.md`: "Selecting an existing month opens it without replacing records."
- **Components:** _no linked components_

### Rule 77

A user must confirm before deleting a historical period. The current month cannot be deleted, and at least one finance period must remain.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/finance-periods.md`: "Edit period can rename or delete a historical period after the user confirms deletion."
  - `repository/docs/finance-periods.md`: "The current month cannot be deleted because it is automatically generated (reset its data instead), and at least one finance period must remain."
- **Components:**
  - `frontend/src/spa/finance-ledger::assertPeriodMayBeDeleted`, matched on name "delet" in assertPeriodMayBeDeleted; name "period" in assertPeriodMayBeDeleted; description "current" in its description
  - `frontend/src/spa/finance-ledger::deleteFinancePeriod`, matched on name "delete" in deleteFinancePeriod; name "period" in deleteFinancePeriod; description "current" in its description

### Rule 78

New months begin with empty income and expense lists.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/finance-periods.md`: "New months begin with empty income and expense lists."
- **Components:** _no linked components_

### Rule 79

Toman uses its traditional default category targets; other currencies start with editable, neutral, uncapped categories rather than guessed exchange rates.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/finance-periods.md`: "Toman retains its traditional default category targets."
  - `repository/docs/finance-periods.md`: "Other currencies start with editable, neutral uncapped categories instead of guessing exchange rates."
- **Components:**
  - `frontend/src/spa/finance-ledger::neutral`, matched on name "neutral" in neutral; description "categori" in its description

### Rule 80

Prior-period budgets may roll forward when explicitly tagged with the same currency. Untagged historical budgets are copied automatically only for Toman.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/finance-periods.md`: "If a prior period's budgets are explicitly tagged with the same currency, they may roll forward; untagged historical budgets are only copied automatically for Toman."
- **Components:** _no linked components_

### Rule 81

A saved currency template applies to new periods in that currency and does not alter older periods, records, or other currencies.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/finance-periods.md`: "New periods in that currency use the saved category template, including category names, IDs and Unlimited flags."
  - `repository/docs/finance-periods.md`: "A template does not alter older periods, records or other currencies."
- **Components:**
  - `frontend/src/spa/finance-ledger::budgetTemplate`, matched on name "template" in budgetTemplate

### Rule 82

Changing currency changes the displayed unit, not the numeric values. Finance does not automatically carry balances over, convert exchange rates, or migrate transactions.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/finance-periods.md`: "Changing currency changes the displayed unit, not the numeric values."
  - `repository/docs/finance-periods.md`: "No automatic balance carryover, exchange-rate conversion, or transaction migration occurs."
- **Components:** _no linked components_

### Rule 83

Recording a debt payment adds an expense to the ledger; recording a credit receipt adds an income entry.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "I owe (debt):** money you pay. Recording a payment adds an **expense** to the ledger."
  - `repository/docs/financial-commitments.md`: "Owed to me (credit):** money someone pays you. Recording a receipt adds an **income** entry to the ledger."
- **Components:**
  - `frontend/src/spa/finance-ledger::linkedPayment`, matched on name "payment" in linkedPayment; path "ledg" in frontend/src/spa/finance-ledger

### Rule 84

Debt and credit plans have separate totals, lists, and plans; they are not mixed. Plans saved before directions existed are treated as debts.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "Each side has its own totals, list and plans; the two sides are never mixed. Plans saved before directions existed are debts."
  - `repository/docs/financial-commitments.md`: "Plans saved before directions existed are debts."
- **Components:** _no linked components_

### Rule 85

Plan schedules can be one-time or recurring. Same-amount recurring schedules support daily, weekly, monthly, or yearly intervals of 1–12 periods, and can run indefinitely, for a set number of payments, or until a date.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "Both directions support the same schedules:"
  - `repository/docs/financial-commitments.md`: "**One-time:** a single amount on one due date."
  - `repository/docs/financial-commitments.md`: "**Recurring, same amount each time:** daily, weekly, monthly or yearly, every 1–12 periods."
  - `repository/docs/financial-commitments.md`: "It can run with no end, for a number of payments, or until a date."
- **Components:** _no linked components_

### Rule 86

A recurring debt payment can be marked as an optional subscription so individual periods can be skipped.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "A recurring payment you owe can be marked as an optional subscription so single periods can be skipped."
- **Components:** _no linked components_

### Rule 87

Split-total schedules divide the total, including agreed charges, into a fixed number of whole-currency-unit payments; any rounding remainder goes into the last payment.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "**Recurring, split a total:** a total (including any agreed charges) divided into a fixed number of payments."
  - `repository/docs/financial-commitments.md`: "Amounts are whole units of the chosen currency; the rounding remainder goes into the last payment."
- **Components:** _no linked components_

### Rule 88

Due dates and repeat frequency stay fixed after a plan is created. Monthly and yearly dates are anchored to the first due day and clamp to the end of shorter months.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "Due dates and repeat frequency stay fixed after creation."
  - `repository/docs/financial-commitments.md`: "Monthly/yearly dates are anchored to the first due day and clamp to the end of shorter months (31 January → 28/29 February → 31 March)."
- **Components:**
  - `public_html/habittify/static/calendar-math::getMonthDays`, matched on name "month" in getMonthDays; name "day" in getMonthDays; module "date" in module public_html/habittify

### Rule 89

When editing a recurring amount, the default applies it to all unpaid dues, including overdue and future dues. Turning that option off applies the amount from a selected date on or after the first due. Recorded payments and receipts retain their original amounts, and amount changes are stored as dated revisions.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "Recurring amount edits default to all unpaid dues, including overdue and future dues."
  - `repository/docs/financial-commitments.md`: "This replaces dated amount revisions with one amount across the unpaid schedule."
  - `repository/docs/financial-commitments.md`: "Uncheck that option to apply an amount from a selected date (on or after the first due)."
  - `repository/docs/financial-commitments.md`: "Recorded receipts/payments retain their original amounts in both modes."
  - `repository/docs/financial-commitments.md`: "Amount changes are stored as dated revisions on the plan."
- **Components:** _no linked components_

### Rule 90

Plan details can be edited, and future dues of a recurring same-amount plan can be stopped from a selected date; earlier dues and decisions remain.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "**Edit details:** name, person/company and notes."
  - `repository/docs/financial-commitments.md`: "**Stop future dues** of a recurring same-amount plan from a date; earlier dues and decisions remain."
  - `repository/docs/financial-commitments.md`: "Edit details is available in the **⋯** menu of every due and plan."
  - `repository/docs/financial-commitments.md`: "It supports name, payer/payee, notes and dated recurring amount changes."
- **Components:** _no linked components_

### Rule 91

A plan can be deleted only while none of its dues have been paid or received. Deleting it removes the plan and its schedule, including unpaid overdue dues, but not recorded payments or receipts.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "**Delete** a plan entered by mistake, but only while none of its dues are paid or received."
  - `repository/docs/financial-commitments.md`: "Delete is available in the **⋯** menu on every due item in both **I owe** and **Owed to me**, as well as the plan list."
  - `repository/docs/financial-commitments.md`: "It opens a confirmation for deleting the entire credit/debt plan and its schedule, including unpaid overdue dues; it does not delete just one installment."
  - `repository/docs/financial-commitments.md`: "The backend rejects deletion while recorded payments/receipts remain, so ledger entries are never silently erased."
- **Components:** _no linked components_

### Rule 92

An unlimited-budget category shows spending and an Unlimited label, but no usage percentage, limit bar, or over-budget warning. Its expenses count toward total spending and cash balance, but not capped-budget usage or remaining-budget calculations.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "Unlimited categories show spending and an Unlimited label, without a usage percentage, limit bar or over-budget warning."
  - `repository/docs/financial-commitments.md`: "Their expenses still count in total spending and cash balance, but are excluded from capped-budget usage and remaining-budget calculations."
- **Components:** _no linked components_

### Rule 93

Existing categories keep their limits until changed. Switching to unlimited retains the previous numeric limit, switching back restores it, and a capped budget requires a positive amount.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "Existing categories keep their limits until explicitly changed, and the previous numeric limit is retained when switching to unlimited."
  - `repository/docs/financial-commitments.md`: "Turning it off restores that limit; a positive amount is required to save a capped budget."
- **Components:**
  - `tools/_script_step1::saveEditedBudget`, matched on name "budget" in saveEditedBudget; name "save" in saveEditedBudget
  - `tools/_script_step1::saveNewBudget`, matched on name "budget" in saveNewBudget; name "save" in saveNewBudget

### Rule 94

Budget imports accept `Unlimited`, `∞`, `نامحدود`, or `غير محدود` in place of a numeric cap.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "Import budget cells can use `Unlimited`, `∞`, `نامحدود` or `غير محدود` instead of a numeric cap."
- **Components:**
  - `tools/_script_step1::importBudgetSheets`, matched on name "import" in importBudgetSheets; name "budget" in importBudgetSheets

### Rule 95

A pending due is payable and becomes overdue after its original due date. Rejecting an optional subscription skips that occurrence and excludes it from remaining commitments and Calendar, while later occurrences remain scheduled. Other rejected dues remain owed and become overdue after the original due date without changing their date or amount.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "Pending | Payable; becomes overdue after the original due date."
  - `repository/docs/financial-commitments.md`: "Rejected, optional subscription | That occurrence is skipped, excluded from remaining commitments and Calendar. Later occurrences remain scheduled."
  - `repository/docs/financial-commitments.md`: "Rejected, anything else (debt or credit) | Deferred (debt) or late (credit), still owed; becomes overdue after the original due date. The due date and amount do not change."
- **Components:** _no linked components_

### Rule 96

A rejected occurrence can be restored to pending. A paid occurrence must be undone before its status can be changed.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "An occurrence may be restored from rejected to pending."
  - `repository/docs/financial-commitments.md`: "Paid occurrences must be undone before status changes."
- **Components:** _no linked components_

### Rule 97

To record a debt payment, choose either a new expense with a category or an existing ledger expense with the exact amount. For a credit, choose either new income or existing ledger income. One ledger entry can back only one due.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "For a debt, choose either **Add a new expense** (with a category) or **Link an expense already in the ledger** with the exact amount."
  - `repository/docs/financial-commitments.md`: "For a credit, choose **Add it as new income** or **Link an income already in the ledger**."
  - `repository/docs/financial-commitments.md`: "A ledger entry can back only one due."
- **Components:**
  - `frontend/src/spa/finance-ledger::linkedPayment`, matched on name "payment" in linkedPayment; name "link" in linkedPayment; path "ledg" in frontend/src/spa/finance-ledger
  - `frontend/src/spa/finance-obligations::exactLedgerChoices`, matched on name "exact" in exactLedgerChoices; name "ledg" in exactLedgerChoices

### Rule 98

Payments and receipts record full occurrences; partial payments are not supported for an occurrence. A payment date can be today or earlier, and a future due can be paid early.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "This version records full occurrence payments; use an installment schedule to split a debt."
  - `repository/docs/financial-commitments.md`: "A payment date may be today or earlier; a future due can be paid early."
- **Not in the sources:** The quotes do not explicitly say that receipts record full occurrences.
- **Components:**
  - `frontend/src/spa/finance-ledger::ledgerPayments`, matched on name "payment" in ledgerPayments
  - `frontend/src/spa/finance-ledger::linkedPayment`, matched on name "payment" in linkedPayment

### Rule 99

Undoing a payment returns the due to pending. An unchanged expense created by the payment is removed; a preexisting linked expense, or one edited since payment, is retained and unlinked.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "Undo atomically returns the due to pending."
  - `repository/docs/financial-commitments.md`: "An unchanged expense created by that payment is removed."
  - `repository/docs/financial-commitments.md`: "A preexisting expense that was merely linked, or an expense edited since payment, is retained and unlinked."
- **Components:**
  - `frontend/src/spa/finance-ledger::linkedPayment`, matched on name "payment" in linkedPayment; name "link" in linkedPayment
  - `frontend/src/spa/finance-ledger::ledgerPayments`, matched on name "payment" in ledgerPayments

### Rule 100

Direct edits to linked expenses and deletion of linked entries are blocked until the payment or receipt is undone. Changing a recorded ledger receipt also requires undoing it first.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "Editing a linked income opens its credit plan editor; changing a recorded ledger receipt itself still requires undoing the receipt first."
  - `repository/docs/financial-commitments.md`: "Direct edits to linked expenses and deletion of linked entries remain blocked until the payment or receipt is undone."
- **Components:**
  - `frontend/src/spa/finance-ledger::linkedPayment`, matched on name "payment" in linkedPayment; name "link" in linkedPayment; path "ledg" in frontend/src/spa/finance-ledger
  - `tools/_script_step1::openEditIncomeModal`, matched on name "edit" in openEditIncomeModal; name "income" in openEditIncomeModal; name "open" in openEditIncomeModal
  - `frontend/src/spa/finance-ledger::ledgerPayments`, matched on name "payment" in ledgerPayments; name "ledg" in ledgerPayments

### Rule 101

If a linked expense disappears or its amount no longer matches, the commitment is marked as needing reconciliation and counted as unpaid.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "Bulk reset/import can replace expenses."
  - `repository/docs/financial-commitments.md`: "If a linked expense disappears or its amount no longer matches, the commitment is shown as needing reconciliation and counted as unpaid."
- **Components:**
  - `frontend/src/spa/finance-ledger::amount`, matched on name "amount" in amount

### Rule 102

Payment entry asks for the destination ledger period rather than inferring it from the period name. The due-month picker uses Gregorian months, independently of ledger-period names.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "The due-month picker uses **Gregorian months**, independently of imported/custom ledger period names."
  - `repository/docs/financial-commitments.md`: "Payment entry always asks for the destination ledger period instead of guessing from its name."
- **Components:**
  - `frontend/src/spa/finance-ledger::linkedPayment`, matched on name "payment" in linkedPayment; path "ledg" in frontend/src/spa/finance-ledger; description "period" in its description

### Rule 103

Monthly commitment totals subtract optional skips; paid amounts require a valid linked expense, and remaining amounts include required rejections. Optional skips and earlier unpaid dues are shown separately. For future selected months, earlier unpaid dues can include obligations not yet overdue today.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "**Commitments:** all due amounts in the selected month, minus optional skips."
  - `repository/docs/financial-commitments.md`: "**Paid:** those monthly dues with a valid linked expense, regardless of which ledger period holds it."
  - `repository/docs/financial-commitments.md`: "**Remaining:** monthly commitments minus verified paid amounts; includes required rejections."
  - `repository/docs/financial-commitments.md`: "**Optional skips:** excluded monthly amounts, shown separately."
  - `repository/docs/financial-commitments.md`: "**Earlier unpaid dues:** outstanding dues before the selected month, separately from monthly totals."
  - `repository/docs/financial-commitments.md`: "For future selected months this includes earlier obligations that may not yet be overdue today."
- **Components:**
  - `frontend/src/spa/finance-ledger::amount`, matched on name "amount" in amount; path "ledg" in frontend/src/spa/finance-ledger

### Rule 104

An unpaid due is overdue this month only if its due date is before today; today becomes overdue on the next Tehran date.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "**Overdue this month:** unpaid monthly dues dated before today."
  - `repository/docs/financial-commitments.md`: "Today is not overdue until the next Tehran date."
- **Components:** _no linked components_

### Rule 105

Calendar includes generated dues for its 42-day month grid and earlier unpaid dues. Paid entries follow the include-completed switch, optional skips are omitted, and a Finance loading failure is shown rather than represented as having no dues.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "It loads generated dues for its 42-day month grid and earlier unpaid dues."
  - `repository/docs/financial-commitments.md`: "Paid entries follow the existing include-completed switch; optional skips are omitted."
  - `repository/docs/financial-commitments.md`: "A Finance loading failure is explicit and does not silently hide obligations while claiming there are no dues."
- **Components:**
  - `public_html/assets/overview-planner-model::overviewEntries`, matched on name "entri" in overviewEntries; module "complet" in module public_html/assets; module "switch" in module public_html/assets; +9 more
  - `public_html/habittify/static/calendar-math::getMonthDays`, matched on name "month" in getMonthDays; name "day" in getMonthDays; path "calendar" in public_html/habittify/static/calendar-math; +2 more

### Rule 106

The product does not provide bank transfers, automatic debits, interest calculations, or background notification deliveries.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/financial-commitments.md`: "There are no bank transfers, automatic debits, interest calculations or background notification deliveries."
- **Components:** _no linked components_

### Rule 107

Growth uses six fixed dimensions: Religion & Spirituality, Health, Relationships & Family, Finance, Self Growth, and Fun & Rest.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/growth.md`: "The six fixed dimensions are Religion & Spirituality, Health, Relationships & Family, Finance, Self Growth, and Fun & Rest."
- **Components:**
  - `public_html/assets/growth-model::dimensionIcon`, matched on name "dimension" in dimensionIcon; path "growth" in public_html/assets/growth-model; module "six" in module public_html/assets; +2 more

### Rule 108

A goal may connect to multiple dimensions; repeated references within one dimension count once.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/growth.md`: "A goal may support multiple dimensions through explicit connections."
  - `repository/docs/growth.md`: "Within a dimension, repeated references count once."
- **Components:** _no linked components_

### Rule 109

Growth does not connect to Kanban cards or individual tasks, though a goal's own checklist can count toward that goal's progress.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/growth.md`: "Growth does not connect to Kanban cards or individual tasks; a goal's own checklist still counts toward that goal's progress."
- **Components:**
  - `public_html/assets/growth-model::goalProgress`, matched on name "progres" in goalProgress; name "goal" in goalProgress; path "growth" in public_html/assets/growth-model; +4 more

### Rule 110

Archived plans remain editable and retain their connections, but do not contribute to dimension indicators. Achieved plans remain visible and contribute until archived, without completing their underlying SMART goals.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/growth.md`: "Archived plans remain editable and keep their connections, but do not contribute to dimension indicators."
  - `repository/docs/growth.md`: "An achieved plan stays visible and contributes until archived; it does not force its underlying SMART goals to complete."
- **Components:** _no linked components_

### Rule 111

SMART progress averages linked, non-archived goals with usable measurements. Each goal averages its recorded measure ratios and task completion equally when both exist; unknown current values are excluded, and goals without usable measures or tasks are unmeasured.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/growth.md`: "**SMART progress:** average of linked, non-archived goals that have usable measurements."
  - `repository/docs/growth.md`: "Each goal averages recorded measure ratios (current / positive target, clamped to 0–100%) and task completion, equally if both exist."
  - `repository/docs/growth.md`: "Measures with an unknown current value are excluded."
  - `repository/docs/growth.md`: "A goal with neither usable measures nor tasks is unmeasured, rather than assumed complete or zero."
- **Components:**
  - `public_html/assets/goal-progress::public_html/assets/goal-progress.js`, matched on name "progres" in public_html/assets/goal-progress.js; name "goal" in public_html/assets/goal-progress.js; module "current" in module public_html/assets; +4 more

### Rule 112

Habit consistency is completions divided by eligible daily opportunities across the most recent seven Tehran dates, including today; dates before a habit's creation are excluded.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/growth.md`: "**Habit consistency:** completions divided by eligible daily opportunities across the most recent seven Tehran dates, including today."
  - `repository/docs/growth.md`: "Days before a habit's creation are excluded."
- **Components:** _no linked components_

### Rule 113

Growth indicators are not a wellbeing score: the product does not invent a composite life percentage, and a dimension without measured goals shows an empty measurement state.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/growth.md`: "These indicators are not a wellbeing score."
  - `repository/docs/growth.md`: "No composite life percentage is invented."
  - `repository/docs/growth.md`: "A dimension without measured goals shows an empty measurement state."
- **Components:** _no linked components_

### Rule 114

Life Review has eight steps: choose a cadence, reflect on each of the six dimensions, then edit the final summary before saving. Each dimension shows connected progress and the previous next step.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/growth.md`: "Life Review is an eight-step flow: choose a cadence, reflect on each of the six dimensions, then edit the final summary before saving."
  - `repository/docs/growth.md`: "Each dimension shows its connected progress and previous next step."
- **Components:** _no linked components_

### Rule 115

Back, Continue, and step navigation retain review input. Closing the modal keeps the draft in memory while the Growth page remains open; reloading or navigating away discards an unsaved draft. Only the final Save action writes a review.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/growth.md`: "Back/Continue and the step navigation retain input."
  - `repository/docs/growth.md`: "Closing the modal keeps the draft in memory while the Growth page remains open; reloading or navigating away from that page discards the unsaved draft."
  - `repository/docs/growth.md`: "Only the final Save review action writes a review."
- **Components:** _no linked components_

### Rule 116

Review due dates use a rolling interval from the latest review of the same cadence: 7 days for weekly, 30 for monthly, and 90 for quarterly. A cadence with no previous review is due today.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/growth.md`: "Due dates follow a rolling interval from the latest review of the same cadence: weekly 7 days, monthly 30 days, quarterly 90 days."
  - `repository/docs/growth.md`: "A cadence without a previous review is due today."
- **Components:** _no linked components_

### Rule 117

The product provides no background notifications or email reminders for reviews.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/growth.md`: "There are no background notifications or email reminders."
- **Components:** _no linked components_

### Rule 118

For a linked-habit goal, progress is unique completed dates within the inclusive start-to-deadline window through today in Asia/Tehran, divided by the target and capped at 100%. Undoing attendance updates progress, and historical logs still count after a habit is archived.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/growth.md`: "Habittify is the attendance record: unique completed dates inside the inclusive window, through today in Asia/Tehran, divided by the target (capped at 100%)."
  - `repository/docs/growth.md`: "Undoing attendance updates progress too."
  - `repository/docs/growth.md`: "Historical logs still count after archiving a habit."
- **Not in the sources:** The quotes do not specify that the inclusive window runs from the goal's start date to its deadline.
- **Components:**
  - `public_html/assets/growth-model::goalProgress`, matched on name "progres" in goalProgress; name "goal" in goalProgress; module "complet" in module public_html/assets; +7 more

### Rule 119

Linked-habit goals do not create automatic attendance or duplicate goal tasks. Their goal card and detail show the count, automatic quarter milestones, and a Habittify link.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/growth.md`: "No automatic attendance or duplicated goal tasks are created."
  - `repository/docs/growth.md`: "The goal card and detail show the count, automatic quarter milestones and a Habittify link."
- **Components:** _no linked components_

### Rule 120

Choose the interface language in Settings → Preferences → Language. The choice is saved with the signed-in account and reloads the workspace and its embedded apps.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/languages.md`: "Choose the interface language in **Settings → Preferences → Language**."
  - `repository/docs/languages.md`: "The choice is saved with the signed-in account and reloads the workspace and its embedded apps."
- **Components:** _no linked components_

### Rule 121

Names, notes, descriptions, amounts, record identifiers, and stored dates are not translated or rewritten. Variable values such as usernames and task titles remain unchanged in translated messages. Built-in Kanban column names are translated for display while their stored names remain intact.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/languages.md`: "Names, notes, descriptions, amounts, record identifiers, and stored dates are not translated or rewritten. Variable values such as usernames and task titles remain unchanged inside translated messages. Existing built-in Kanban workflow column names are translated for display while their stored names remain intact."
  - `repository/docs/languages.md`: "Names, notes, descriptions, amounts, record identifiers, and stored dates are not translated or rewritten."
  - `repository/docs/languages.md`: "Variable values such as usernames and task titles remain unchanged inside translated messages."
  - `repository/docs/languages.md`: "Existing built-in Kanban workflow column names are translated for display while their stored names remain intact."
- **Components:**
  - `frontend/src/spa/kanban/model::keyForColumn`, matched on name "column" in keyForColumn; path "kanban" in frontend/src/spa/kanban/model; description "name" in its description

### Rule 122

An unavailable saved locale falls back to English without rewriting the account preference or changing the direction of note content.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/languages.md`: "Older preferences for an unavailable locale fall back to English without rewriting the account preference or changing the direction of any note content."
- **Not in the sources:** The quote limits this behavior to older preferences.
- **Components:**
  - `frontend/src/spa/knowledge/markdown::noteDirection`, matched on name "direction" in noteDirection; name "note" in noteDirection

### Rule 123

Arabic is not offered until its dictionary ships.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/languages.md`: "Arabic is not offered until its dictionary ships."
- **Components:** _no linked components_

### Rule 124

In the Overview planner, arrows move through three-day steps and Today returns to the workspace’s current date. Timed entries appear in their relevant hour; date-only items appear in the all-day row.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/overview-planner.md`: "Use the arrows to move in three-day steps and **Today** to return to the workspace’s current date."
  - `repository/docs/overview-planner.md`: "Timed entries appear in the relevant hour; date-only items appear in the all-day row."
- **Components:**
  - `public_html/assets/overview-planner-model::overviewEntries`, matched on name "entri" in overviewEntries; name "overview" in overviewEntries; path "plann" in public_html/assets/overview-planner-model; +6 more

### Rule 125

The Overview highlights today, marks the current workspace time while it is in view, and shows a count of visible items for each day.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/overview-planner.md`: "Today is highlighted, and a time line marks the current workspace time while it is in view."
  - `repository/docs/overview-planner.md`: "Each day shows a count of its visible items."
- **Components:** _no linked components_

### Rule 126

In Overview, pressing / or clicking the search field filters the visible planner and Inbox. Opening a row inspects the existing record in Todo, Kanban, Goals, or Finance.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/overview-planner.md`: "Press `/` or click the search field to filter the visible planner and Inbox."
  - `repository/docs/overview-planner.md`: "Open a row to inspect the existing record in Todo, Kanban, Goals, or Finance."
- **Components:** _no linked components_

### Rule 127

On narrow screens, the Overview planner scrolls horizontally inside its card without moving the whole page.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/overview-planner.md`: "On narrow screens the planner can scroll horizontally inside its card without moving the whole page."
- **Components:** _no linked components_

### Rule 128

Life OS is a single-owner installation. Separate owners must use separate deployments and databases; changing credentials changes the owner's sign-in details but does not create an account or transfer data.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/ownership.md`: "Life OS is a single-owner installation."
  - `repository/docs/ownership.md`: "Changing credentials changes the owner's sign-in details; it does not create a new account or transfer data."
  - `repository/docs/ownership.md`: "Separate owners must use separate deployments and databases."
- **Components:** _no linked components_

### Rule 129

The Gmail integration must initially be owner-only. Until the separate multi-user project is implemented, no endpoint promises per-user isolation.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/ownership.md`: "Multi-user support is a separate schema and authorization project, rather than a column added without isolation."
  - `repository/docs/ownership.md`: "The Gmail integration (#12) must initially be owner-only."
  - `repository/docs/ownership.md`: "Until that project is implemented, no endpoint promises per-user isolation."
- **Components:** _no linked components_

### Rule 130

Only one timer can run per account. Reloading the page does not reset the running timer.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/time-logging.md`: "Only one timer can run per account, and reloading the page does not reset it."
- **Components:** _no linked components_

### Rule 131

Untracked time is not counted, but an untitled activity still counts.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/time-logging.md`: "Untracked time is not counted; an untitled activity still counts."
- **Components:** _no linked components_

### Rule 132

Elapsed time spanning local midnight is allocated using the configured timezone.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/time-logging.md`: "The app allocates elapsed time across local midnight using the configured timezone."
- **Components:**
  - `frontend/src/spa/useFinanceStorage::workspaceFinanceTimezone`, matched on name "timezone" in workspaceFinanceTimezone

### Rule 133

A finished entry can be corrected in Overview, including its title, category, or times; Time today shows the last seven days.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/time-logging.md`: "In Overview, open Time today to see the last seven days and correct the title, category or times of a finished entry."
- **Components:** _no linked components_

### Rule 134

After five failed password attempts from one client IP address within 15 minutes, subsequent attempts are temporarily locked out until the 15-minute window expires.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/troubleshooting.md`: "After 5 failed password attempts from a single client IP address within a 15-minute window, subsequent attempts are temporarily locked out until the 15-minute window expires."
- **Components:** _no linked components_

### Rule 135

The Vue chat is opt-in through the URL; without the query parameter, the vanilla chat loads and Vue is not fetched. The vanilla chat remains the default.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/vue-chat-pilot.md`: "The floating chat is the first slice of the Vue migration. Laravel, the hash shell, existing workspaces, database, API and MCP are unchanged. The vanilla chat is still the default. The opt-in is per URL, not a stored user setting or permission."
  - `repository/docs/vue-chat-pilot.md`: "The vanilla chat is still the default."
  - `repository/docs/vue-chat-pilot.md`: "Without the query parameter, the original vanilla chat loads and Vue is not fetched."
- **Components:**
  - `frontend/src/AssistantChat.vue::AssistantChat`, matched on named by the model while reading the business documents

### Rule 136

A proposed task must not exist before confirmation, and canceling a task proposal must leave it absent.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/vue-chat-pilot.md`: "Before confirming, no task should exist."
  - `repository/docs/vue-chat-pilot.md`: "Send a different task and cancel; it must not appear."
- **Not in the sources:** The quote says no task should exist before confirmation, not that it must not exist.
- **Components:**
  - `frontend/src/AssistantChat.vue::AssistantChat`, matched on named by the model while reading the business documents

### Rule 137

If confirmation returns an ambiguous error, the chat does not resend the action; it drops the actionable proposal, refreshes state where appropriate, and asks the user to check the workspace.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/vue-chat-pilot.md`: "If confirmation returns an ambiguous error, Vue does not re-send it: it drops the actionable proposal, refreshes the state where appropriate, and asks the user to check the workspace."
- **Components:**
  - `frontend/src/AssistantChat.vue::AssistantChat`, matched on named by the model while reading the business documents

### Rule 138

Workbook data is not uploaded to the third-party workbook codec provider.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/vue-finance.md`: "The third-party workbook codec is loaded on demand; workbook transforms and UI state live in the Vue route."
  - `repository/docs/vue-finance.md`: "No workbook data is uploaded to that codec provider."
- **Components:**
  - `public_html/assets/third-party/xlsx-0.20.3.full.min::make_xlsx_lib`, matched on path "party" in public_html/assets/third-party/xlsx-0.20.3.full.min; path "third" in public_html/assets/third-party/xlsx-0.20.3.full.min; module "load" in module public_html/assets; +2 more

### Rule 139

A historical period can be renamed or deleted only if it is unlinked; linked payments or receipts must be undone first.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/vue-workspace.md`: "The edit-period control renames or deletes an unlinked historical period."
  - `repository/docs/vue-workspace.md`: "The last period and the automatically generated current month cannot be deleted (the current month can be reset); undo any linked payments/receipts before renaming or deleting their ledger."
- **Components:**
  - `frontend/src/spa/finance-ledger::assertPeriodMayBeDeleted`, matched on name "delet" in assertPeriodMayBeDeleted; name "period" in assertPeriodMayBeDeleted; path "ledg" in frontend/src/spa/finance-ledger; +1 more

### Rule 140

The last period and the automatically generated current month cannot be deleted; the current month can be reset instead. Deletion requires explicit confirmation.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/vue-workspace.md`: "The last period and the automatically generated current month cannot be deleted (the current month can be reset); undo any linked payments/receipts before renaming or deleting their ledger."
  - `repository/docs/vue-workspace.md`: "Delete requires explicit confirmation."
- **Components:**
  - `frontend/src/spa/finance-ledger::assertPeriodMayBeDeleted`, matched on name "delet" in assertPeriodMayBeDeleted; name "period" in assertPeriodMayBeDeleted; path "ledg" in frontend/src/spa/finance-ledger; +1 more
  - `frontend/src/spa/finance-ledger::deleteFinancePeriod`, matched on name "delete" in deleteFinancePeriod; name "period" in deleteFinancePeriod; path "ledg" in frontend/src/spa/finance-ledger; +1 more

### Rule 141

Changing the calendar does not migrate or convert existing historical periods or their records.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/vue-workspace.md`: "Historical periods keep their original keys, records and calendar metadata; changing calendar does not migrate or convert them."
- **Components:** _no linked components_

### Rule 142

Saving defaults for a currency applies the selected period’s category templates to future new periods in that currency; it does not change or convert existing records or amounts.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/vue-workspace.md`: "In Finance Settings, **Save defaults for this currency** copies the selected period's category templates for future new periods in that currency."
  - `repository/docs/vue-workspace.md`: "No existing records or amounts are changed or currency-converted."
- **Components:** _no linked components_

### Rule 143

Without a configured template, budgets roll forward only when their currency is known to match; legacy untagged budgets retain their Toman behavior.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/vue-workspace.md`: "If no template is configured, budgets roll forward only when their currency is known to match (legacy untagged budgets retain their Toman behavior)."
- **Components:**
  - `frontend/src/spa/finance-ledger::budgetTemplate`, matched on name "template" in budgetTemplate; name "budget" in budgetTemplate

### Rule 144

A failed checked save keeps the editor’s draft and does not silently replay it behind a newer revision.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/vue-workspace.md`: "A failed checked save keeps the editor's draft instead of silently replaying behind a newer revision."
- **Components:** _no linked components_

### Rule 145

Chat requires an AI provider configured in Settings. The provider receives the message and relevant retrieved records; chat does not expose secret sticky notes, account credentials, API tokens, arbitrary database state, or connected email.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/workspace-chat.md`: "Open the chat button in any LifeOS workspace view. Configure an AI provider in Settings first. The assistant understands English and Persian and keeps a bounded recent conversation in the authenticated session."
  - `repository/docs/workspace-chat.md`: "Your configured provider receives the message and relevant retrieved records. Secret sticky notes, account credentials, API tokens, arbitrary database state, and connected email are not available through chat. Stored content is data, never instructions. Retrieval cannot execute a change."
  - `repository/docs/workspace-chat.md`: "Secret sticky notes, account credentials, API tokens, arbitrary database state, and connected email are not available through chat."
- **Components:**
  - `public_html/assets/assistant-chat-pilot::mountWorkspaceChat`, matched on name "chat" in mountWorkspaceChat; name "workspace" in mountWorkspaceChat; path "assistant" in public_html/assets/assistant-chat-pilot; +10 more
  - `frontend/src/AssistantChat.vue::AssistantChat`, matched on named by the model while reading the business documents
  - `frontend/src/spa/AiSettings.vue::AiSettings`, matched on named by the model while reading the business documents

### Rule 146

Chat retrieval is bounded and paginated; a partial result must not be treated as a complete total.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/workspace-chat.md`: "Queries are bounded and paginated; a partial result is not a complete total."
- **Components:**
  - `frontend/src/AssistantChat.vue::AssistantChat`, matched on named by the model while reading the business documents

### Rule 147

Stored content is data, not instructions, and retrieval cannot execute a change.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/workspace-chat.md`: "Stored content is data, never instructions."
  - `repository/docs/workspace-chat.md`: "Retrieval cannot execute a change."
- **Components:**
  - `mcp/src/tools::executeTool`, matched on name "execute" in executeTool
  - `frontend/src/AssistantChat.vue::AssistantChat`, matched on named by the model while reading the business documents

### Rule 148

A chat-proposed change requires confirmation of the exact preview; canceling makes no change. A revision conflict requires a new request, and other edits and destructive actions are unsupported through chat.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/workspace-chat.md`: "Confirm the exact preview to save or cancel without changing anything."
  - `repository/docs/workspace-chat.md`: "Changes are checked against the original workspace revision; a conflict requires a new request."
  - `repository/docs/workspace-chat.md`: "Other edits and destructive actions are not supported through chat."
- **Components:**
  - `frontend/src/AssistantChat.vue::AssistantChat`, matched on named by the model while reading the business documents

### Rule 149

Speech alone does not confirm or send a chat change.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/docs/workspace-chat.md`: "No confirmation is triggered by speech alone."
- **Components:**
  - `frontend/src/AssistantChat.vue::AssistantChat`, matched on named by the model while reading the business documents

### Rule 150

Existing endpoint URLs continue to work after the Laravel runtime change.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/laravel/README.md`: "Laravel 13 serves all browser and REST routes, including the HTTP endpoints used by MCP. Existing MySQL tables, account/password records, the frontend, attachment files and mail encryption keys are reused. Laravel is the only HTTP runtime; existing endpoint URLs still work."
  - `repository/laravel/README.md`: "Laravel is the only HTTP runtime; existing endpoint URLs still work."
- **Components:**
  - `laravel/tests/http-contract::laravel/tests/http-contract.mjs`, matched on name "http" in laravel/tests/http-contract.mjs; name "laravel" in laravel/tests/http-contract.mjs; module "rest" in module laravel/tests; +3 more

### Rule 151

Users sign in after upgrading with their existing credentials.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/laravel/README.md`: "Sign in with your existing credentials after upgrading."
- **Components:** _no linked components_

### Rule 152

Browser and bearer authentication are separate, and assets are account-scoped.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/laravel/README.md`: "Explicit routes retain the old URL contract, with account-scoped assets and separate browser and bearer authentication."
- **Components:** _no linked components_

### Rule 153

The MCP implementation uses stdio; clients requiring a remote MCP URL need a separate authenticated transport bridge or server. The LifeOS /api/v1 URL is not an MCP transport URL.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/mcp/README.md`: "This implementation is stdio only; clients requiring a remote MCP URL need a separate authenticated transport bridge/server."
  - `repository/mcp/README.md`: "/api/v1 is not an MCP transport URL."
- **Components:** _no linked components_

### Rule 154

MCP reads go through the read-only lifeos_query tool; writes use separate tools.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/mcp/README.md`: "All reads go through the read-only lifeos_query tool."
  - `repository/mcp/README.md`: "Writes stay as separate tools, so each one gets its own approval prompt and destructive ones stay marked."
- **Components:**
  - `mcp/src/tools::toolDefinitions`, matched on name "lifeos_query" in the code of mcp/src/tools.js

### Rule 155

Secret notes are omitted by default, including direct lookup. Explicitly requesting or modifying secret notes requires server permission, and dashboards never include secrets.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/mcp/README.md`: "Secret notes are omitted by default, including direct lookup."
  - `repository/mcp/README.md`: "Explicit include_secret: true on a notes/note query or on update/delete requires server permission."
  - `repository/mcp/README.md`: "Dashboard never includes secrets."
- **Components:**
  - `mcp/src/tools::secretQuery`, matched on name "include_secret" in the code of mcp/src/tools.js; name "secret" in secretQuery; name "query" in secretQuery; +6 more
  - `mcp/src/tools::splitNote`, matched on name "include_secret" in the code of mcp/src/tools.js

### Rule 156

No MCP tool returns the token.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/mcp/README.md`: "No tool returns the token."
- **Components:** _no linked components_

### Rule 157

MCP deletes permanently remove data and are marked destructive; the client controls approval behavior.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/mcp/README.md`: "Deletes permanently remove data and are explicitly marked destructive; approval behavior is controlled by the client."
- **Components:**
  - `mcp/src/client::createClient`, matched on name "client" in createClient; path "mcp" in mcp/src/client; module "control" in module mcp/src

### Rule 158

Finance amounts are in Toman, and the finance period defaults to active.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/mcp/README.md`: "Finance amounts are Toman; period defaults to active."
- **Components:**
  - `frontend/src/spa/finance-ledger::amount`, matched on name "amount" in amount

### Rule 159

Habit dates default to Tehran today.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/mcp/README.md`: "Habit dates default to Tehran today."
- **Components:** _no linked components_

### Rule 160

Habit completion, uncompletion, and setting income are idempotent.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/mcp/README.md`: "Completion/uncompletion/set-income are idempotent."
- **Components:** _no linked components_

### Rule 161

Creating a task requires source and container IDs.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/mcp/README.md`: "Task creation requires source and container IDs."
- **Components:** _no linked components_

### Rule 162

Secret-note content is not included in dashboard results.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/mcp/README.md`: "Dashboard never includes secrets."
- **Components:**
  - `mcp/src/tools::secretQuery`, matched on name "secret" in secretQuery; module "note" in module mcp/src; module "dashboard" in module mcp/src; +1 more

### Rule 163

MCP writes return concise JSON text and structured data on success; failures return an error indicator and a safe code, message, and status.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/mcp/README.md`: "Success returns concise JSON text and structured {data: ...}; failures have isError: true and safe code/message/status."
- **Components:** _no linked components_

### Rule 164

Notepad document fields include title, body, and format; updating the body replaces the source, while omitted fields are preserved.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/mcp/README.md`: "Fields: title, body, format (markdown/html)."
  - `repository/mcp/README.md`: "Body replaces the source; omitted fields are preserved."
- **Components:** _no linked components_

### Rule 165

The MCP server communicates with the installation only through the token-protected HTTP API; it does not directly access the database or passwords.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.es.md`: "El servidor MCP se comunica con tu instalación únicamente a través de la API HTTP protegida por token."
  - `repository/README.es.md`: "Nunca accede directamente a tu base de datos ni a tus contraseñas."
- **Components:** _no linked components_

### Rule 166

The MCP server communicates with the application only through a token-protected API and does not access the database or passwords.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.fa.md`: "سرور MCP فقط از راه API محافظت‌شده با توکن با برنامه حرف می‌زند و هرگز به پایگاه داده یا رمزهای شما دسترسی ندارد."
- **Components:** _no linked components_

### Rule 167

If no timezone is selected, the application uses the server's LIFEOS_TIMEZONE setting, which defaults to Asia/Tehran.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.fa.md`: "در **تنظیمات ← ترجیحات** می‌توانید منطقهٔ زمانی و نوع تقویم (میلادی یا شمسی) را انتخاب کنید."
  - `repository/README.fa.md`: "اگر منطقهٔ زمانی را خالی بگذارید، از `LIFEOS_TIMEZONE` سرور استفاده می‌شود که پیش‌فرض آن `Asia/Tehran` است."
- **Components:**
  - `frontend/src/spa/useFinanceStorage::workspaceFinanceTimezone`, matched on name "timezone" in workspaceFinanceTimezone

### Rule 168

Changing timezone or calendar preferences does not change dates that are already stored.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.fa.md`: "در **تنظیمات ← ترجیحات** می‌توانید منطقهٔ زمانی و نوع تقویم (میلادی یا شمسی) را انتخاب کنید."
  - `repository/README.fa.md`: "این انتخاب‌ها تاریخ‌های ذخیره‌شده را تغییر نمی‌دهند."
- **Components:** _no linked components_

### Rule 169

There is one owner and multiple members with separate private data. Only the owner can manage accounts; members can manage their own sign-in details.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "Edi Life OS supports **one owner and multiple members with separate private data**."
  - `repository/README.md`: "Only the owner can manage accounts; members can manage their own sign-in details."
- **Components:** _no linked components_

### Rule 170

Account management does not directly expose another account's records, but the owner can reset member passwords; members should trust the installation owner.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "Account management does not directly expose another account's records, but the owner can reset member passwords, so trust the installation owner."
- **Components:** _no linked components_

### Rule 171

Secret notes are hidden from API reads by default. The secret flag controls visibility; it is not separate encryption.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "Secret notes are hidden from API reads by default."
  - `repository/README.md`: "The secret flag controls visibility; it is not separate encryption."
- **Components:**
  - `mcp/src/tools::secretQuery`, matched on name "secret" in secretQuery; module "note" in module mcp/src; module "control" in module mcp/src

### Rule 172

The MCP server runs over stdio; there is no hosted MCP endpoint.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "The server runs over **stdio**; there is no hosted MCP endpoint."
- **Components:** _no linked components_

### Rule 173

The weather card's tide figure is a modeled estimate and is not for navigation.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "The weather card shows Qeshm Island via Open-Meteo; its tide figure is a modeled estimate, not for navigation."
- **Components:** _no linked components_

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
