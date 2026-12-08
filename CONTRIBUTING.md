# Contributing

Thank you for contributing! This project uses the **[AUTHORSHIP protocol](https://github.com/MuriloHMoreira/generative_based_repo_template/tree/main)** to track the origin and review status of every file. Please follow the steps below when adding or modifying code.

---

## Authorship tagging

Every source file in this repository has an `[ORIGIN.LEVEL]` tag. When you contribute, you are responsible for keeping these tags honest.

### Origin tags

| Tag     | When to use                                           |
|---------|-------------------------------------------------------|
| `[AI]`  | File was generated entirely by an AI tool             |
| `[AI+]` | File was AI-generated and then edited by a human      |
| `[HU]`  | File was written by a human (AI used as reference only)|
| `[HU+]` | File was human-written but later AI-refactored/edited |

### Validation tags

| Tag  | When to use                                         |
|------|-----------------------------------------------------|
| `R0` | Not yet reviewed — the honest default for new files |
| `R1` | You read and understood the code                    |
| `R2` | You ran it and verified the output                  |
| `R3` | Reviewed, tested, and documented                    |

> **Default to `R0`** when in doubt. Honest tagging is better than a wrong label.

---

## Steps for every contribution

1. **New files** — add them to the directory tree in `README.md` with an
   `[ORIGIN.R0]` tag (or higher if you've already reviewed them).
2. **Modified files** — update the file's tag if your changes affect its origin
   or validation status.
3. **New AI tools or artifacts** — update the **AI Tools & Workflow** and
   **AI Artifacts** tables in `AUTHORSHIP.md`.
4. **Inline header** (optional but encouraged) — add a comment at the top of
   each file:
   ```python
   # AUTHORSHIP: [AI.R0]
   ```
5. **PR checklist** — the pull request template includes an authorship checklist; please complete it before requesting review.

---

## Tracing tag history

Because tags are updated in commits, `git log` gives you a timeline of how each file's review status changed:

```bash
# See all commits that touched a file's tag in the README tree
git log -p --follow README.md | grep -A1 -B1 "AUTHORSHIP\|\.R0\|\.R1\|\.R2\|\.R3"

# See the full tag history of a specific source file's inline header
git log -p --follow -- src/your_file.py | grep "AUTHORSHIP:"
```

---

## Questions?

See [AUTHORSHIP.md](./AUTHORSHIP.md) for full tag definitions, validation criteria, and the philosophy behind this protocol.
