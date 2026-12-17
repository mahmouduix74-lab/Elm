---
description: Turn a raw user story into a story file and a Figma design (Nusuk Masar DS), check it, commit and push
argument-hint: <raw user story text>
---

You are running the story workflow defined in `CLAUDE.md` → "Story workflow". In a Stories
session every user message is a story and goes through this workflow without the command.
The raw user story is:

<story>
$ARGUMENTS
</story>

**Never ask the user questions in this workflow.** When something is unclear or missing, pick
the most reasonable option, mark it **Assumed**, list it, and continue. (The one exception in
`CLAUDE.md` still applies: if the story text says "ووريني الاول", build the preview screens only
and stop after step 5, without the full set.)

If the story text above is empty, reply that `/story` needs the story text after it and stop.

## 1. Save the story
- Next number: the highest `NNN` among `stories/[0-9][0-9][0-9]-*.md`, plus 1 (start at `001`), 3 digits.
- Short name: 2–5 words in English kebab-case from the story title (e.g. `location-details-assigned`).
  Transliterate or translate Arabic titles; never use Arabic in the filename.
- Write `stories/NNN-short-name.md` from `stories/_template.md`:
  - Copy the source text **unedited** into "Source text"; keep the story's own labels and messages
    everywhere else. Put the ticket ID (e.g. 200681) in the header table.
  - Fill every section. Anything the story doesn't give (edge cases, empty/loading/error/success
    states, sample data, missing labels) is filled in and marked **Assumed**, and also listed
    under "Assumptions".
  - Filling gaps never changes what the story gives: names, labels, field order and controls stay
    exactly as written. Facts that are simply unknown (not states we design) are written "TODO:".

## 2. Implement in Figma
Follow `CLAUDE.md` and the docs it imports: `docs/design-system.md` (components, usage rules, Figma
files), `docs/product.md`, `docs/glossary.md`, `docs/decisions.md`.
1. **Flow:** entry point → steps → result. Write it in the story file.
2. **Screens:** list the screens the flow needs and pick a **Screen Template** for each, following the
   guide in `docs/design-system/screen-templates.md` step by step:
   1. Choose the family (List / Details / Create / Popup) and the template, using the family's
      selection table.
   2. Read its Spaces diagram and Guide.
   3. **Copy its Example** from the Screen Template file (`XwLQSAa0UutD5ialSLRyTI`); never rebuild it.
   4. Put the story's content only into the numbered spaces.
   5. Check the screen against the template.

   Record the template of each screen in the story file. Use a template from "Need to Approve" only
   when the user approves it.
3. **States:** add empty, loading, error (validation + system) and success, where they apply.
   Frames for assumed states are named with "(Assumed)".
4. **Build:** in the Draft file (`oTNieiL2D1LkLhAKnQl2Zg`) unless the story names another file,
   as a new section in the standard story layout. Load the `figma-use` and
   `figma-generate-design` skills first; use only DS components and variants (Nusuk Masar first,
   Platforms Code only for what it lacks). Check `whoami` first; if Figma is unreachable, finish
   the story file, record the build as a TODO, and continue.
5. Screenshot each screen and fix clipped text, overflow and overlap.
6. Record the section node ID and screen node IDs in the story file.

## 3. Check
Go through `docs/definition-of-done.md` item by item. Fix what can be fixed; record anything
left open under "Open questions / TODOs" in the story file.

## 4. Commit, push and merge
- Stage only the story file. **Never edit `docs/`** in this workflow: if the story needs a design-system
  or product change, list it under "Proposed doc changes" in the story file.
- Commit message: `Story NNN: <short title> (<ticket>)`, ending with the attribution lines the
  session requires.
- Push to the current working branch with `git push -u origin <branch>` (retry network errors up
  to 4 times with backoff). Never push to `main` directly.
- Open a PR for the branch and merge it to `main` right away (`CLAUDE.md` → Rules for all sessions).

## 5. Reply
Reply in the user's language (Arabic for these projects), short:
- **Story file:** path.
- **What was built:** Figma section link and the screens in flow order.
- **Assumptions:** each one, one line.
- **TODOs:** open questions for the BA and anything not built.
- **Proposed doc changes:** if any.
