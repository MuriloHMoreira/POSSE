---
name: authorship-protocol
description: Apply, update, or check the AUTHORSHIP protocol (AI-usage transparency framework) in a git repository. Use this whenever the user asks to "apply the authorship protocol", "add AI disclosure", "tag files with authorship status", "set up the AUTHORSHIP.md", or wants to document which files in a repo were AI-generated vs human-written/reviewed. Also use when the user wants to scaffold a new repo following their AUTHORSHIP template, update a directory tree with status tags in a README, or review/upgrade a file's validation level (R0/R1/R2/R3).
---

# AUTHORSHIP Protocol

A lightweight framework for transparent disclosure of AI-assisted development.
Two independent axes describe each file: **origin** and **validation level**,
combined as `[ORIGIN.LEVEL]`.

## Quick Reference

| Tag | Meaning |
|-----|---------|
| `[AI]` | Entirely AI-generated |
| `[AI+]` | AI-generated, human-edited |
| `[HU]` | Human-written |
| `[HU+]` | Human-written, later AI-refactored or edited |
| `[R0]` | Not reviewed (staging) |
| `[R1]` | Read by human |
| `[R2]` | Functionally tested |
| `[R3]` | Reviewed, tested, documented |

Examples: `[AI.R0]`, `[AI+.R2]`, `[HU.R3]`, `[HU+.R1]`

Directory/folder tags = the **lowest validation level** found among files inside
(worst-case disclosure). E.g. a folder containing one `[AI.R0]` file is tagged `[AI.R0]`
even if everything else is `[HU.R3]`.

## Critical rule: never self-assign validation above R0

When applying this protocol to a repo, you (the AI) may classify **origin**
(`AI` / `AI+` / `HU`) based on code style, comments, and commit history — but you
must **always default to `R0`** for validation level on any file you didn't watch
the human explicitly test or approve. Levels `R1`–`R3` require human judgment and
must never be self-assigned. If asked to "mark everything as reviewed," push back
and clarify that only the user can promote validation levels.

## Workflow

### 1. Setting up a new repo

If `AUTHORSHIP.md` doesn't exist yet, create it using the full template in
`references/AUTHORSHIP_template.md`. Fill in the **AI Tools & Workflow** table
and **AI Artifacts** table based on what's known about the repo (ask the user
if unclear). Do not invent tool names or artifacts that don't exist.

### 2. Tagging the README directory tree

Add or update an "## Authorship" section in `README.md` following the structure
in `references/README_snippet.md`. Steps:
1. List the actual file structure of the repo (don't invent files).
2. Tag each file with `[ORIGIN.R0]` by default unless the user specifies a
   higher validation level for specific files.
3. Tag each folder with the worst-case (lowest) validation level among its contents.
4. Set the badge color to match the worst-case tag anywhere in the tree:
   `R0`→lightgrey, `R1`→yellow, `R2`→blue, `R3`→brightgreen.
5. Preserve all other existing README sections untouched — only add/replace
   the Authorship section.
6. Link to `AUTHORSHIP.md` at the end of the section.

### 3. Upgrading a file's validation level

Only do this when the user explicitly confirms they reviewed/tested a file.
Ask what was verified (especially for scientific/data-critical code — "tested"
without context is a weak claim; see Validation Criteria in the template).
Then update both the README tree tag and, if present, the inline comment tag
in the file header (`# AUTHORSHIP: [AI+.R2] | Reviewed: YYYY-MM-DD`).

### 4. Scaffolding a brand-new project from the template

Use `references/README_template.md` as the starting README (badge, stub
sections for Installation/Usage/License) and `references/AUTHORSHIP_template.md`
for AUTHORSHIP.md. Default every file to `[AI.R0]` until reviewed.

## Reference files

- `references/AUTHORSHIP_template.md` — full AUTHORSHIP.md template (tags, philosophy,
  validation criteria, AI Tools & Workflow, AI Artifacts, educational-use note)
- `references/README_snippet.md` — badge + directory tree snippet to paste into
  an existing README
- `references/README_template.md` — full README.md stub for new repos
- `references/LICENSE_CC_BY.md` — CC BY 4.0 text for the protocol itself
- `references/LICENSE_MIT.md` — MIT placeholder for code in repos using the template
