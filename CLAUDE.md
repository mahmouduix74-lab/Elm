# Elm — ELM HUIC design work

This repo holds context for design work on ELM - HUIC products (Nusuk Imtithal, Umrah Individuals).
The work happens in Figma through the Figma MCP; the repo carries the context between sessions.

## Docs (loaded in every session)
@docs/design-system.md
@docs/product.md
@docs/glossary.md
@docs/decisions.md
@docs/definition-of-done.md

Stories live in `stories/` (one file per story, from `stories/_template.md`); read the one you work on.

## Session roles
Each session owns one area. Say which role you are in at the start if the user doesn't.

| Role | May edit | Notes |
|---|---|---|
| **Design System session** | `docs/design-system.md` only | Tokens, components, variants, usage rules, Figma files and node IDs |
| **Product Info session** | `docs/product.md`, `docs/glossary.md`, `docs/decisions.md` | Product, users, business rules, terms, the user's general instructions |
| **Stories session** | `stories/*` and Figma | Runs `/story`. May read all docs, **never edits them**. If a story needs a design-system or product change, list it under "Proposed doc changes" in the story file |

- `docs/definition-of-done.md`, `stories/_template.md`, `.claude/commands/` and this file change only
  when the user asks.
- **Any new general instruction the user gives, in any session** (how to work, what to always or never
  do), is added to `docs/decisions.md` as a short dated bullet. A Stories session that may not edit
  docs lists it under "Proposed doc changes" in the current story and tells the user.
- Docs hold only real information. Missing info is written `TODO:`, never invented.

## Story workflow (`/story`)
Run `/story <raw story text>` (`.claude/commands/story.md`). It does, without asking questions
(assume, mark "Assumed", list, continue):
1. **Save** the story as `stories/NNN-short-name.md` (next 3-digit number, English kebab-case name)
   from `stories/_template.md`. The source text is kept unedited; missing edge cases and states are
   filled in and marked **Assumed**.
2. **Implement** following the docs: flow → screens → all states (empty / loading / error /
   success) → build in Figma (Draft file by default) with DS components only. Frames for assumed
   states are named "(Assumed)".
3. **Check** against `docs/definition-of-done.md`; open items go to the story's TODOs.
4. **Commit and push** to the working branch (never `main`).
5. **Reply** with the story file path, what was built, assumptions, TODOs and proposed doc changes.

Filling gaps never changes what the story gives: the "follow the user story exactly" rule still
holds for every name, label, field order and control.

## Figma access
- The Figma connector must be signed in as **mataha** (the user's Elm account), a **member** of the
  **ELM - HUIC** organization with a Full seat. Check with `whoami` at the start of a session.
  The old guest account (mabdalkhalek) is no longer used; if `whoami` shows it, ask the user to
  reconnect Figma at claude.ai/customize/connectors and start a new session.
- The Figma MCP needs **edit** access to a file even to read it — view-only sharing is not enough.
- `get_variable_defs` needs a frame/node ID, not a page ID. Page-level `get_metadata` on large pages
  overflows; list top-level children instead, or read with a read-only `use_figma` script.
- Before any `use_figma` call, load the figma-use skill (and figma-generate-design for visible changes).
