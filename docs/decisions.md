# Decisions — general rules and instructions from the user

Owned by the **Instructions session**. Any new general instruction the user gives in **any** session
is added here (newest at the bottom of its group), as a short bullet with its date.
Dates before 2026-12-06 are the dates the rule was recorded in this repo (git history).

## Working setup
- 2026-10-11 — Figma work goes through the Figma MCP; this repo carries context between sessions.
- 2026-10-11 — Load the figma-use skill before any `use_figma` call.
- 2026-11-29 — Figma must be signed in as the user's Elm member account (mataha); the old guest account is no longer used. If `whoami` shows it, ask the user to reconnect and start a new session.
- 2026-11-26 — Don't keep account or access details in the design-system guide.

## Files and where to work
- 2026-10-11 — Umrah Individuals is the team's shared file: new designs go in a new section or page; touch existing screens only when asked.
- 2026-11-29 — Nusuk Imtithal main file is shared: only add or change what the user asks for there.
- 2026-12-06 — Build new stories in the Draft file first ("في فايل الدرافت"); the user moves approved work to the main file.
- 2026-12-06 — Don't touch the user's own edits (e.g. the bulk bar and the "bulk action" section the user added).
- 2026-11-26 — One Figma section per story (outer `#323232` → green title card → inner `#1e1e1e`, screens at y 563, 160 px apart).

## Following stories
- 2026-12-06 — Follow the user story exactly; change nothing. Use only its names, labels, messages, field order and controls.
- 2026-12-06 — Don't invent card titles or step names. With none given, hide the card header and use the story's window name for the stepper step.
- 2026-12-06 — Don't add things the story doesn't ask for; flag every assumption.
- 2026-12-06 — When the user says "ووريني الاول", show a preview first.
- 2026-12-09 — In `/story`, never ask questions: assume, mark "Assumed", list assumptions, continue. Missing edge cases and states are filled in and marked Assumed.

## Design system
- 2026-10-11 — Use Nusuk Masar components first; Platforms Code only for what Nusuk Masar lacks.
- 2026-11-26 — No hand-typed Hex, fonts or spacing: use library styles and variables; IBM Plex Sans Arabic only (never Zarid or Gotham).
- 2026-11-26 — nav_bar keeps its component height (946); never stretch it.
- 2026-12-06 — Follow the DS very strictly: DS components and their exact variants, never a look-alike.
- 2026-12-06 — In tables use the column variant that matches the data type (date column for dates, time column for times, status, checkbox, …); `{label}_name` only for plain text.

## Tables and lists
- 2026-12-06 — Pagination (DS `paginator`) is mandatory whenever there is a table.
- 2026-12-06 — Use the DS `table_header` above tables, not loose icon buttons.
- 2026-12-06 — `table_header` stays the width of the table inside its card (1092), not the 1440 page width.
- 2026-12-06 — Bulk actions use the DS bulk-action bar at the bottom of the list.
- 2026-11-26 — Row actions are the eye + "···" (context_menu).
- 2026-11-26 — Wide tables: sticky actions column, the rest scrolls horizontally (from the right).

## Forms (Add / Edit)
- 2026-11-26 — Add / Edit are full pages with the stepper, not modals.
- 2026-12-06 — In add screens only the fields area is 728 wide (not the whole content); cards stay full width (1024); fields in 2 × 352 columns, aligned right.
- 2026-12-06 — Action buttons are pinned to the bottom of the screen.
- 2026-12-06 — Choosing between two methods uses the DS `content_switcher`.

## Assignments content
- 2026-12-06 — Assigned-locations table has 13 columns in the order recorded in `stories/001-assignments-list.md`; the unassigned table follows the same pattern.
- 2026-12-06 — فئة التقييم values are تقييم ذاتي / تقييم امتثال.

## Repo and docs
- 2026-12-06 — Save rules the user gives in the repo so they persist across sessions.
- 2026-12-09 — Stories run through `/story`: save to `stories/NNN-short-name.md`, build flow → screens → all states in Figma with the DS only, check against `docs/definition-of-done.md`, commit and push, reply with path / built / assumptions / TODOs.
- 2026-12-09 — Docs are split by area (`docs/design-system.md`, `product.md`, `glossary.md`, `decisions.md`, `definition-of-done.md`, `stories/`), and each session type owns one area (see "Session roles" in `CLAUDE.md`).
- 2026-12-09 — Use only real information in the docs; missing info is written as "TODO:", never invented.
- 2026-12-09 — Any new general instruction from the user, in any session, is added to this file.
- 2026-12-09 — Session roles: Main (this session; routes cross-area updates), Design System, Instructions (renamed from Product Info; owns product, glossary, decisions), Stories (every message is a story; never edits docs, proposes changes instead).
- 2026-12-09 — Before any task, in every session: `git pull origin main` and re-read `CLAUDE.md` and all imported docs.
- 2026-12-09 — After any change to `docs/` or `stories/`: open a PR and merge it to `main` immediately.
- 2026-12-09 — Always build with design-system components from `docs/design-system.md`, with the correct variant, state and size; never detach, never hardcode values, never create a new component when an existing one or its variant fits.
