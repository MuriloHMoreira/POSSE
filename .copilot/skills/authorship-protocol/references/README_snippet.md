# AUTHORSHIP Protocol — README Snippets

Reference guide for adding authorship disclosure to your README.md.

---

## Quick Reference

| Tag | Meaning |
|-----|---------|
| `[AI]` | Entirely AI-generated |
| `[AI+]` | AI-generated, human-edited |
| `[HU]` | Human-written |
| `[HU+]` | Human-written, later AI-refactored or edited |
| `[R0]` | Not reviewed |
| `[R1]` | Read by human |
| `[R2]` | Functionally tested |
| `[R3]` | Reviewed, tested, documented |

Combined as `[ORIGIN.LEVEL]` — e.g. `[AI+.R2]`, `[HU.R3]`, `[AI.R0]`, `[HU+.R1]`.

---

## Badge

Add one badge reflecting the repository's overall (worst-case) status.
Color follows the validation level of the least-reviewed file in the repo.

```markdown
![Authorship](https://img.shields.io/badge/authorship-AI%2B.R2-blue?style=flat-square)
```

### Color convention

| Validation Level | Shields.io color |
|------------------|-----------------|
| `R0` | `lightgrey` |
| `R1` | `yellow` |
| `R2` | `blue` |
| `R3` | `brightgreen` |

### Badge examples

```markdown
![Authorship](https://img.shields.io/badge/authorship-AI.R0-lightgrey?style=flat-square)
![Authorship](https://img.shields.io/badge/authorship-AI%2B.R1-yellow?style=flat-square)
![Authorship](https://img.shields.io/badge/authorship-AI%2B.R2-blue?style=flat-square)
![Authorship](https://img.shields.io/badge/authorship-HU.R3-brightgreen?style=flat-square)
```

> Note: `+` must be URL-encoded as `%2B` in the badge URL.
> The `.` separator does not need encoding.

---

## README section

Paste this block into your README, replacing the tree and badge as needed:

```markdown
## Authorship

![Authorship](https://img.shields.io/badge/authorship-AI%2B.R2-blue?style=flat-square)

This project uses AI assistance in its development. Code origin and review status
are tracked per file using the [AUTHORSHIP protocol](./AUTHORSHIP.md).

Folder tags reflect the worst-case status of files inside them.

​```
project/                          
├── src/               [AI+.R2]  
│   ├── main.py        [AI+.R2]  
│   ├── utils.py       [AI.R0]   
│   └── config.py      [HU.R3]   
├── tests/             [AI+.R1]  
│   └── test_main.py   [AI+.R1]  
├── AUTHORSHIP.md                 
└── README.md                     
​```

See [AUTHORSHIP.md](./AUTHORSHIP.md) for tag definitions and validation criteria.
```

---

## Tips

- The tree is the primary disclosure surface in the README — keep it honest and up to date.
- `AUTHORSHIP.md` is the reference document; the README section is the summary.
- You do not need to tag `AUTHORSHIP.md`, `README.md`, config files, or build artifacts.
- When a file gets reviewed, update both the tree in README and the inline comment in the file.
