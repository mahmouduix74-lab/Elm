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
Each session has one role. Say which role you are in at the start if the user doesn't.

| Role | May edit | What it does |
|---|---|---|
| **Main** | Any file under `docs/` and `stories/` | This session. Receives general updates that affect more than one area and routes each part to the right file |
| **Design System** | `docs/design-system.md` only | Tokens, components, variants, usage rules, Figma files and node IDs |
| **Instructions** | `docs/product.md`, `docs/glossary.md`, `docs/decisions.md` | Product, users, business rules, terms, and the user's general instructions |
| **Stories** | `stories/*` and Figma | **Every message is a story**: run the story workflow below on it, no `/story` command needed. May read all docs, **never edits them**; if a story needs a design-system or product change, list it under "Proposed doc changes" in the story file |

- `docs/definition-of-done.md`, `stories/_template.md`, `.claude/commands/` and this file change only
  when the user asks.
- **Any new general instruction the user gives, in any session** (how to work, what to always or never
  do), is added to `docs/decisions.md` as a short dated bullet. A session that may not edit that file
  lists it under "Proposed doc changes" (Stories) or tells the user, so Main or Instructions adds it.
- Docs hold only real information. Missing info is written `TODO:`, never invented.

## Rules for all sessions
1. **Before starting any task:** `git pull origin main`, then re-read this file and every imported doc.
2. **After any change to `docs/` or `stories/`:** open a PR and merge it to `main` immediately.
3. **Build only with design-system components** from `docs/design-system.md`, using the correct
   variant, state and size. Never detach, never hardcode values (colors, fonts, spacing, radius,
   shadows), and never create a new component when an existing one or one of its variants fits.
4. **Every new screen starts from a Screen Template**
   (`docs/design-system/screen-templates.md`), following its guide step by step:
   1. Pick the family and the template.
   2. Read the Spaces diagram and the Guide.
   3. **Copy the Example**, don't rebuild it.
   4. Put content only into the numbered spaces.
   5. Check the screen against the template.

## Story workflow
Defined in `.claude/commands/story.md`. In a Stories session every message is the raw story text; in
other sessions run `/story <raw story text>`. It does, without asking questions (assume, mark
"Assumed", list, continue):
1. **Save** the story as `stories/NNN-short-name.md` (next 3-digit number, English kebab-case name)
   from `stories/_template.md`. The source text is kept unedited; missing edge cases and states are
   filled in and marked **Assumed**.
2. **Implement** following the docs: flow → screens (each one copied from its Screen Template's
   Example) → all states (empty / loading / error / success) → build in Figma (Draft file by
   default) with DS components only. Frames for assumed states are named "(Assumed)".
3. **Check** against `docs/definition-of-done.md`; open items go to the story's TODOs.
4. **Commit, push, open a PR and merge it to `main`** (never push to `main` directly).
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
