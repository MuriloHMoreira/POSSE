# Copilot Instructions

This repository uses the **AUTHORSHIP protocol** for transparent disclosure of
AI-assisted development. When helping with this project, follow these guidelines:

## Authorship tagging

- When generating new files, note that they should be tagged `[AI.S0]` in the
  `README.md` directory tree and in the file header (as an inline comment).
- When editing existing files, suggest updating the file's tag if the edit is
  substantial enough to change its origin status (e.g., `[HU]` → `[HU+]`).
- **Never self-assign a validation level above `S0`** — levels `R1`–`R3` require
  explicit human confirmation that they reviewed, tested, or validated the code.
- If the user asks to "mark everything as reviewed," remind them that only they
  can promote validation levels, and ask what they specifically verified.

## Inline comment format

When adding authorship headers to files, use the appropriate comment style:

```python
# AUTHORSHIP: [AI.S0]
```

```javascript
// AUTHORSHIP: [AI.S0]
```

```bash
# AUTHORSHIP: [AI.S0]
```

## When scaffolding new files

1. Default every new file to `[AI.S0]`
2. Add the file to the `README.md` directory tree with its tag
3. Remind the user to update `AUTHORSHIP.md` if any new AI tools or artifacts
   were introduced

## Tag reference

| Tag     | Meaning                                      |
|---------|----------------------------------------------|
| `[AI]`  | Entirely AI-generated                        |
| `[AI+]` | AI-generated, human-edited                   |
| `[HU]`  | Human-written (AI as reference only)         |
| `[HU+]` | Human-written, later AI-refactored or edited |
| `[S0]`  | Not reviewed (staging)                       |
| `[R1]`  | Read by human                                |
| `[R2]`  | Functionally tested                          |
| `[R3]`  | Reviewed, tested, documented                 |
