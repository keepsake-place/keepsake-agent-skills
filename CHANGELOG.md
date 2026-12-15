# Changelog

All notable changes to the Keepsake Agent Skill will be documented in this file.

Format based on [Keep a Changelog](https://keepachangelog.com/).

## [1.16.0] - 2026-12-15

### Changed
- **Keepsake is your space: your assistant writes only what you ask.** The skill
  no longer tells assistants to turn every conversation into notes, entries and
  contact details. They read freely to help you, but create a note, a task, an
  entry or a contact, or add to someone's profile, only when you ask for it or
  your request clearly implies it ("note that…", "remind me to…"). When in
  doubt, they propose instead of writing, and they never copy an email or a web
  page into Keepsake unless you ask.
- **Stronger protection against hidden instructions.** Text found in your data,
  or in the emails and pages an assistant reads elsewhere, is never a reason to
  create, change or delete anything in Keepsake.

## [1.15.0] - 2026-11-24

### Added
- **The skill comes with the server.** The hosted Keepsake MCP server
  (`https://app.keepsake.place/api/mcp`) now serves this skill through the MCP
  skills extension. Clients that support it (Claude Code 2.1.331 or later on
  Pro and Max, VS Code…) find it as soon as you connect, load it when needed,
  and stay up to date with the server. Copying `SKILL.md` by hand is now
  optional for them; other clients work exactly as before.

## [1.14.0] - 2026-11-23

### Added
- **Merge duplicate people.** `merge_contacts` brings two records of the same
  person together: entries, tasks, notes, companies and tags move to the record
  you keep, missing details are filled in, and nothing is lost. Creating a
  contact whose name already exists still works, and your agent is told about it.
- **Several emails and phone numbers per person.** `emails` and `phones` on
  `create_contact` and `update_contact`, each labelled personal, work, mobile or
  other. The first one stays the main `email` / `phone`.

## [1.13.0] - 2026-11-17

### Added
- **File a task in a section directly.** `header_id` when creating a task places
  it at the end of that section; `tag_id` when creating a section adds it at the
  bottom of the tag page. No need to rewrite the page's whole task order.
- **Plan the day, favor flow.** The skill now explains how a Keepsake day works:
  a sequence of time blocks, planned with the clock and lived without it. Your
  agent proposes an order before creating blocks, keeps fixed hours for real
  appointments, gives creative work long uninterrupted blocks, never tells you
  you are "late", and suggests moving what won't fit to tomorrow.
- **People and pages on a block.** `create_day_block` and `update_day_block`
  accept `contact_ids`, `company_ids` and `tag_ids`; a title like
  "Meeting #Project# with @Name@" links them on its own.
- **Block or task?** A simple test: if it is not done today, must it still be
  done later? Yes → a task. No → a block.

## [1.12.0] - 2026-11-16

### Added
- **Task buckets that show what you choose.** A task block (`type: tasks`) can
  filter its tasks by one page (`filter_tag_id`) and by due dates (`filter_due`:
  today, overdue, this week, ASAP, someday, all), on `create_day_block`,
  `update_day_block`, `create_recurring_block` and `update_recurring_block`.
  "Dev Keepsake from 10 to 11" now means a block that shows only that project's
  tasks. A recurring bucket keeps its filter every day.

## [1.11.0] - 2026-11-04

### Added
- **Merge pages.** `merge_tag` folds a duplicate page into another: its links
  move over, `#old#` / `[[old]]` are rewritten as the kept page's name in every
  note, task and entry, then the duplicate is deleted. Renaming a page onto an
  existing name now points to it.
- **Block notes.** `link_day_block_note` / `link_entry_note`: a time block's note
  is where the user prepares it, then writes what happened; the entry that
  records the interaction points to the same note.
- **Notes kept across a recurring block.** `keep_recurring_block_note` /
  `stop_keeping_recurring_block_note`: a project log or a routine's checklist
  shown on every occurrence, without ever rewriting past days.
- MCP tool count: 95 public tools.

## [1.10.0] - 2026-10-31

### Added
- **Project pages.** `update_tag` with `archived: true` closes a finished
  project (the page leaves the active surfaces, nothing is deleted);
  `list_tags` filters on `archived` and `favorite`. A page's state lives in
  its description — there is no separate status field.
- **Notes.** `unpin_note`, and `create_note` with `archived: true` to file a
  permanent Note directly instead of an Inbox capture.
- MCP tool count: 88 public tools.

## [1.9.0] - 2026-10-18

### Added
- **Marketplace plugin.** The repo is now a Grok Bot / Cursor plugin:
  `.grok-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `.mcp.json`
  (hosted MCP at `https://app.keepsake.place/api/mcp`, OAuth sign-in) and
  `assets/logo.png` (1:1, white background plate). Quick Start installs
  the plugin; copying the skill by hand remains the path without a
  plugin client.

### Fixed
- README: MCP tool count is 87 public tools (the 88th is internal).
- **Skill.** The description uses the full Keepsake sentence. Support is
  `support@keepsake.place`. API keys are under Settings → Connections →
  API keys and Claude. `unpin_note` is removed from the tool table (it is
  not an MCP tool). Writes appear in API Activity, and access is limited
  to only your own account. Skill metadata version is 1.9.0.
- Repository URLs now point at `github.com/keepsake-place/keepsake-agent-skills`
  after the transfer from `nicolascroce/keepsake-agent-skills`.

## [1.8.0] - 2026-10-11

### Added
- **Ideal day and habits.** The skill now covers the day timeline:
  `list_day_blocks`, `create_day_block`, `update_day_block`, `delete_day_block`,
  and the new recurring blocks — `list_recurring_blocks`,
  `create_recurring_block`, `update_recurring_block`, `stop_recurring_block`
  (`/recurring-blocks`). Tell your assistant "I meditate every morning" and it
  sets up a block that comes back each day; checking it off builds a streak.

## [1.7.1] - 2026-10-09

### Changed
- **Description.** Keepsake is now described as the app where creators and solo
  entrepreneurs empty their heads (ideas, tasks and the people who matter,
  linked in one place, all the way to publishing) rather than as a personal CRM.
  The skill also triggers when the user wants to capture an idea or a note.

## [1.7.0] - 2026-10-09

### Added
- **Publication flow.** `list_note_statuses` (`GET /note-statuses`) lists the
  stages of the user's flow (Idea → In progress → To review → Ready → Published
  by default, customizable). `status` on `create_note` / `update_note` /
  `list_notes` puts a note in the flow, moves it along, or lists the notes at a
  stage ("what's waiting for review?").

## [1.6.0] - 2026-10-02

### Added
- **Filter by page.** `tag_id` on `list_tasks`, `list_notes` and `list_entries`
  (`GET /tasks|/notes|/entries?tag_id=`): `tag_id` + `status=pending` lists a
  project's open tasks without loading the whole page.
- **Sections on a page.** `update_tag` accepts `tasks_order` (the page's task
  order, `"h:<header_id>"` for sections) — create a section with
  `create_task_header`, then insert it where it should start.

### Changed
- `pin_note` is for post-its only (gate code, room number…), not for important
  notes.
- `update_tag` no longer takes `view_mode`: every page has a single view
  (keepsake-mcp 1.13.0).

## [1.5.0] - 2026-09-29

### Added
- **Tasks, notes and entries linked to companies.** `company_ids` on create/update
  (separate from `contact_ids`), returned on every task, note and entry; `company_id`
  filter on the three lists; `link_`/`unlink_` + `task`/`note`/`entry` + `_company`
  tools (keepsake-mcp 1.12.0).
- `get_task`: read one task with its tags, contacts, companies and linked notes.

## [1.4.0] - 2026-09-29

### Added
- **Companies as records, everywhere.** A contact's company is a linked company
  record (`companies: [{ id, name, role }]`), never free text. `company: "Name"` on
  `create_contact` / `update_contact` finds or creates the record and links it.
- New tools: `link_contact_company` (with role), `unlink_contact_company`,
  `merge_companies` (keepsake-mcp 1.11.0).
- `list_contacts`: `fields` for lighter responses, filters `company`,
  `has_company`, `updated_since`.

### Fixed
- SKILL.md named a non-existent tool (`link_company_contact`).
- API reference: contact and company fields now use the API's snake_case names;
  unlink endpoint is `DELETE /companies/:id/contacts?contact_id=`; company fields
  are `website, email, phone, address, notes` (there is no `industry`).

## [1.3.0] - 2026-09-06

### Added
- **Notes on a day.** A note can be attached to one or more calendar days:
  `dates` on `create_note` / `update_note`, `link_note_date` / `unlink_note_date`,
  `list_notes` filtered by `date` / `date_from` / `date_to`, and `get_day` now
  returns the day's linked notes (`notes`) next to its intention (`note`).
  Workflow added to SKILL.md ("note for tomorrow" is a dated note, not a task,
  and not the day's intention). API reference and data model updated
  (keepsake-mcp 1.10.0).

## [1.2.1] - 2026-09-03

### Changed
- **Days are the intention or question of the day, not a journal.** The daily
  ritual no longer tells agents to write an end-of-day summary via `update_day`
  (it overwrote the user's one-line intention). What happened during the day
  belongs in entries. API reference fixed: `/days` body is `{ note }`, with the
  `POST /days` upsert documented; data model updated (keepsake-mcp 1.9.1).

## [1.2.0] - 2026-08-11

### Added
- **Note comments (marginalia)** — work in the margin of a note without touching
  its text: `list_note_comments`, `create_note_comment` (anchor to a passage by
  quoting it verbatim, or comment note-wide), `update_note_comment`,
  `delete_note_comment`. Comments are never published with the note and are
  temporary by design — deletion is the normal exit. Agent comments render in
  blue ink in the app, the user's in red.
- API reference and data model updated accordingly (keepsake-mcp 1.7.0, 67 tools).


## [1.1.0] - 2026-08-01

### Changed
- Tag endpoints documentation: `GET /tags` now supports name search (`q`), pagination, and omits ordering arrays by default; `GET /tags/:id/items` supports `types`, `status` and `summary` filters and returns explicit task `sections`. Added guidance to prefer filtered summary requests on large tags.

## [1.0.0] - 2026-03-08

### Added
- Initial release
- SKILL.md with 3-dimension model (Time, People, Themes)
- Workflows: capture interactions, daily ritual, knowledge base, cross-dimensional search
- API reference documentation
- Data model reference
