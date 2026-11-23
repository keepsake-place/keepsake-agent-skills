# Keepsake API Reference

## Authentication

All requests require a Bearer token:

```
Authorization: Bearer ksk_YOUR_API_KEY
```

**Base URL**: `https://app.keepsake.place/api/v1`

**Rate limit**: 60 requests per minute per API key.

## Contacts

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/contacts` | List contacts. Query: `sort` (`first_name`, `last_name`, `created_at`, `updated_at`…), `order=asc\|desc`, `fields` (comma-separated: columns + `companies`, `last_interaction_date`), `company` (company id or part of its name), `has_company=true\|false`, `updated_since` (ISO), `include_last_interaction=true` |
| GET | `/contacts/search?q=` | Search contacts (accent-insensitive: names, email, notes, phone, linked company names) |
| GET | `/contacts/:id` | Get a single contact (with recent entries, tags, companies) |
| POST | `/contacts` | Create a contact. `emails` / `phones`: several, each `{ value, label }`. If a contact with the same name already exists, it is still created and `meta.hints` says so |
| PATCH | `/contacts/:id` | Update a contact (`emails` / `phones` replace the whole list) |
| POST | `/contacts/:id/merge` | Merge this contact into `{ target_id }`: entries, tasks, notes, day blocks, companies and tags move over without duplicates, empty details are filled, emails and phones combined, notes appended, @mentions rewritten, then this contact is deleted |
| DELETE | `/contacts/:id` | Delete a contact (`?permanent=true` for hard delete) |
| GET | `/contacts/:id/timeline` | Get full interaction timeline |

**Create body**: `{ first_name, last_name?, email?, phone?, job_title?, address?, birthday? (YYYY-MM-DD), notes?, company? }`

`company` is a shortcut, not a stored field: it links the contact to that company record (found by name ignoring case and accents, created if missing). It adds a link and never removes one. Contacts are returned with `companies: [{ id, name, role }]`.

## Companies

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/companies` | List all companies |
| GET | `/companies/search?q=` | Search companies (accent-insensitive) |
| GET | `/companies/:id` | Get company with linked contacts (and their role) and tags |
| POST | `/companies` | Create a company |
| PATCH | `/companies/:id` | Update a company. Renaming onto another company's name returns 409 (use merge) |
| DELETE | `/companies/:id` | Delete a company (`?permanent=true` for hard delete) |
| POST | `/companies/:id/contacts` | Link a contact (body: `{ contact_id, role? }`), idempotent |
| DELETE | `/companies/:id/contacts?contact_id=` | Unlink a contact |
| POST | `/companies/:id/merge` | Merge this company into `{ target_id }`: contacts, entries and tags move over, empty details are filled, notes appended, then this company is deleted |

**Create body**: `{ name, website?, email?, phone?, address?, notes? }`

## Entries

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/entries` | List entries. Query: `?from=YYYY-MM-DD&to=YYYY-MM-DD`, `?type=`, `?contact_id=`, `?company_id=`, `?tag_id=` (entries of one page) |
| GET | `/entries/:id` | Get a single entry |
| POST | `/entries` | Create an entry |
| PATCH | `/entries/:id` | Update an entry |
| DELETE | `/entries/:id` | Delete an entry |
| POST | `/entries/:id/contacts/:contactId` | Link a contact |
| DELETE | `/entries/:id/contacts/:contactId` | Unlink a contact |
| POST | `/entries/:id/companies/:companyId` | Add a company as participant |
| DELETE | `/entries/:id/companies/:companyId` | Remove a company |
| POST | `/entries/:id/tags/:tagId` | Link a tag |
| DELETE | `/entries/:id/tags/:tagId` | Unlink a tag |
| POST | `/entries/:id/notes/:noteId` | Link a note: the write-up of that interaction (entries return `note_ids`) |
| DELETE | `/entries/:id/notes/:noteId` | Unlink a note (the note itself survives) |

**Create body**: `{ type, date, content?, contact_ids?, company_ids?, tag_ids? }`

**Entry types**: call, email, meeting, event, gift, letter, message, other

## Tasks

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/tasks` | List tasks. Query: `?status=pending\|completed`, `?date_type=`, `?date=`, `?company_id=`, `?tag_id=` (tasks of one page — `tag_id` + `status=pending` = a project's open tasks) |
| GET | `/tasks/today` | Get today's tasks |
| GET | `/tasks/overdue` | Get overdue tasks |
| GET | `/tasks/:id` | Get a single task |
| POST | `/tasks` | Create a task. `header_id` links it to that section's tag page and places it at the end of the section (no need to resend `tasks_order`) |
| PATCH | `/tasks/:id` | Update a task |
| DELETE | `/tasks/:id` | Delete a task |
| POST | `/tasks/:id/complete` | Complete a task (auto-creates next for recurring) |
| POST | `/tasks/:id/snooze` | Snooze a task (body: `{ until: "YYYY-MM-DD" }`) |
| POST | `/tasks/:id/contacts/:contactId` | Link a contact |
| DELETE | `/tasks/:id/contacts/:contactId` | Unlink a contact |
| POST | `/tasks/:id/companies/:companyId` | Link a company |
| DELETE | `/tasks/:id/companies/:companyId` | Unlink a company |
| POST | `/tasks/:id/tags/:tagId` | Link a tag |
| DELETE | `/tasks/:id/tags/:tagId` | Unlink a tag |

**Create body**: `{ title, description?, date?, date_type?, priority?, recurrence?, primary_contact_id?, contact_ids?, company_ids?, tag_ids?, section_id? }`

**Recurrence**: daily, weekdays, weekly, biweekly, monthly, quarterly, yearly

## Notes (QuickNotes)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/notes` | List notes. Query: `?pinned=true&archived=false`, `?date=YYYY-MM-DD` or `?date_from=…&date_to=…` (notes linked to a day / range), `?company_id=`, `?tag_id=` (notes of one page), `?status=` (publication-flow stage: name, key or id from `/note-statuses`; `publication` = in the flow but not published, `none` = outside the flow). Each note carries `dates` and `status` |
| GET | `/notes/:id` | Get a single note |
| GET | `/note-statuses` | Stages of the user's publication flow, in order (`id`, `key`, `name`, `color`, `category`: unstarted / started / published) |
| POST | `/notes` | Create a note (`archived: true` creates a permanent Note directly instead of an Inbox QuickNote; `status` implies it) |
| PATCH | `/notes/:id` | Update a note |
| DELETE | `/notes/:id` | Delete a note |
| POST | `/notes/:id/pin` | Pin a note |
| POST | `/notes/:id/unpin` | Unpin a note |
| POST | `/notes/:id/archive` | Archive (stays searchable) |
| POST | `/notes/:id/unarchive` | Unarchive |
| POST | `/notes/:id/contacts/:contactId` | Link a contact |
| DELETE | `/notes/:id/contacts/:contactId` | Unlink a contact |
| POST | `/notes/:id/companies/:companyId` | Link a company |
| DELETE | `/notes/:id/companies/:companyId` | Unlink a company |
| POST | `/notes/:id/tags/:tagId` | Link a tag |
| DELETE | `/notes/:id/tags/:tagId` | Unlink a tag |
| POST | `/notes/:id/dates/:date` | Attach the note to a day (YYYY-MM-DD, idempotent) |
| DELETE | `/notes/:id/dates/:date` | Detach the note from a day (the note survives) |

**Create body**: `{ content, pinned?, contact_ids?, company_ids?, tag_ids?, dates?, status? }` — `dates` is an array of `YYYY-MM-DD`; `status` (a stage) creates the note directly in the publication flow, as a permanent Note.

**Companies on tasks, notes and entries**: `company_ids` works like `contact_ids` (replace semantics on PATCH, `[]` unlinks all) but is independent from it — a person goes in `contact_ids`, an organization in `company_ids`. Every task, note and entry response carries `company_ids`. Filter any of the three lists with `?company_id=`.

**Update body**: `{ content?, contact_ids?, tag_ids?, dates?, status? }` — `dates` **replaces** the full set of days (the way to move a note to another day; `[]` unlinks from every day). `status` moves the note to a stage of the publication flow; `null` takes it out of the flow.

### Note comments (marginalia)

Working material kept alongside a note without entering its text — an idea, a
reference, an excerpt. Never published, temporary by design (anything worth
keeping becomes a note or a linked task). Comments created via the API are
marked `author_type: "agent"` and shown in blue ink in the app.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/notes/:id/comments` | List a note's comments |
| POST | `/notes/:id/comments` | Attach a comment. Body: `{ body, quote? }` |
| PATCH | `/notes/:id/comments/:commentId` | Edit content. Body: `{ body }` |
| DELETE | `/notes/:id/comments/:commentId` | Delete (the normal way to retire one) |

To anchor a comment to a passage, pass `quote` with that passage copied
**verbatim** from the note content — the server locates it and stores the
surrounding context so the anchor survives later edits. If the quote is not
found verbatim, the call is refused (`QUOTE_NOT_FOUND`) rather than attached to
the wrong place. Omit `quote` for a note-wide comment.

## Days

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/days` | List days with their intention or question of the day |
| GET | `/days/:date` | Get a day (date = YYYY-MM-DD). Always 200: `note` (intention, may be null), `exists`, and `notes[]` — the notes linked to that day |
| POST | `/days` | Create or update a day (upsert, body: `{ date, note }`) |
| PATCH | `/days/:date` | Update a day (body: `{ note }`) |

`note` is the **intention or question of the day**: one short line (mantra, intention, single priority, or a question to keep in mind). Not a journal — never write a summary of the day here, and never write a note's content here: to put a note on a day, use `POST /notes/:id/dates/:date` (or `dates` on the note).

## Day timeline (time blocks)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/day-blocks?date=YYYY-MM-DD` | List a day's blocks, in timeline order. Also creates that day's recurring blocks if they are not there yet |
| POST | `/day-blocks` | Create a block (body: `{ date, title, type?, duration_minutes, anchor_time?, filter_tag_id?, filter_due?, contact_ids?, company_ids?, tag_ids? }`). Placed in the first free slot; `anchor_time` (HH:MM) pins it to a fixed hour. A task bucket (`type: tasks`) can filter its tasks: `filter_tag_id` (one page) and `filter_due` (array of `today`, `overdue`, `week`, `asap`, `someday`, `all`; null = the day's tasks) |
| PATCH | `/day-blocks/:id` | Update a block for that day only (`title`, `duration_minutes`, `anchor_time`, `note`, `contact_ids` / `company_ids` / `tag_ids` — replace semantics, and on a task bucket `filter_tag_id` / `filter_due`). A title with `#page#` or `@Name@` also links what it names. `done: true/false` checks or unchecks it |
| DELETE | `/day-blocks/:id` | Delete a block. On a recurring block: removes it from that day only, the repetition continues |
| POST | `/day-blocks/:id/notes/:noteId` | Link a note to a block: where the user prepares it, then writes what happened. Blocks return `notes`, `note` (text of the first one), `kept_notes` and `entry_id` |
| DELETE | `/day-blocks/:id/notes/:noteId` | Unlink a note from a block |
| GET | `/recurring-blocks?date=YYYY-MM-DD` | List the blocks that come back on chosen weekdays, with the rule in force on that date |
| POST | `/recurring-blocks` | Make a block recurring (body: `{ weekdays, block_id }` from an existing block, or `{ weekdays, title, duration_minutes, anchor_time?, start_date? }`) |
| PATCH | `/recurring-blocks/:id` | Change a recurring block from a date onward (body: `{ title?, duration_minutes?, anchor_time?, weekdays?, filter_tag_id?, filter_due?, from_date? }`) |
| DELETE | `/recurring-blocks/:id?from_date=YYYY-MM-DD` | Stop the repetition from a date onward |
| POST | `/recurring-blocks/:id/notes/:noteId` | Keep a note in the repetition from `from_date` on ("Keep for the following days"): every occurrence shows it, days already planned included. Repetitions list their kept notes in `notes` |
| DELETE | `/recurring-blocks/:id/notes/:noteId?from_date=YYYY-MM-DD` | Stop keeping it from that date: earlier days keep it |

`weekdays` are ISO numbers: 1 = Monday … 7 = Sunday. A recurring block is also a
**habit**: each day it is an ordinary block the user checks off, and consecutive
checked days form a streak. Changes apply from a date onward — past days are never
rewritten. To change or skip **one day only**, act on that day's block
(`/day-blocks/:id`), not on the repetition.

## Tags

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/tags` | List tags (`?q=` name search, `?archived=true\|false` archived or active only, `?favorite=true\|false` favorites or not, `?limit=&offset=` pagination; ordering arrays omitted — use `?include_orders=true` or GET `/tags/:id`) |
| GET | `/tags/:id` | Get a single tag (includes `tasks_order`, where `"h:<header_id>"` entries mark section separators) |
| GET | `/tags/:id/items` | Get items linked to a tag (`?types=tasks,notes`, `?status=pending\|completed` for tasks, `?summary=true` for lightweight items; response includes task `sections` — `header_id: null` = tasks outside any section) |
| POST | `/tags` | Create a tag |
| PATCH | `/tags/:id` | Update a tag: `{ name?, description?, color?, icon?, is_favorite?, archived?, tasks_order? }` — `archived: true` takes the page out of the active surfaces without deleting anything (`false` restores it) — `tasks_order` is the full display order of the page's tasks, with `"h:<header_id>"` entries for sections (read it with GET `/tags/:id`, edit, send the whole array back; tasks listed after a section belong to it) |
| DELETE | `/tags/:id` | Delete a tag (its `#tag#` / `[[tag]]` markers are stripped from content, the words stay) |
| POST | `/tags/:id/merge` | Merge this tag into `{ target_id }`: all its links move over, `#this#` / `[[this]]` are rewritten as the target's name in all content, then this tag is deleted. Renaming onto an existing tag's name returns 409 (use merge) |

**Create body**: `{ name, emoji? }`

**Tip**: on large tags, prefer `GET /tags/:id/items?types=tasks&status=pending&summary=true` — the default (no params) returns every linked item in full and can be a very large response.

## Task Headers (Sections)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/task-headers` | List all sections |
| POST | `/task-headers` | Create a section (body: `{ name, description?, collapsed?, tag_id? }`). `tag_id` adds it at the bottom of that tag page |
| PATCH | `/task-headers/:id` | Update a section |
| DELETE | `/task-headers/:id` | Delete a section |

## Search

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/search?q=` | Global search across all entity types |

Returns matching contacts, entries, tasks, notes, and tags with highlighted excerpts.

## Changelog

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/changelog?since=ISO_TIMESTAMP` | Changes since the given timestamp |

Returns all created, updated, and deleted entities since the given time. Save the returned `server_time` for the next call.

## Agent Instructions

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/agent/instructions` | Get agent best practices and instructions |

Call this at the start of each session to refresh your operational instructions.

## Error Codes

| Code | Meaning |
|------|---------|
| 400 | Bad request — missing or invalid parameters |
| 401 | Unauthorized — invalid or missing API key |
| 403 | Forbidden — insufficient permissions |
| 404 | Not found — resource does not exist |
| 429 | Rate limited — 60 requests/minute exceeded |
| 500 | Server error — try again later |
