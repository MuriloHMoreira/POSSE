# Project Title

> One-line description of what this project does.

![POSSE](https://img.shields.io/badge/POSSE-AI+.R3-lightgrey?style=flat-square)

Brief description of the project. Replace this with your own.

---

## POSSE protocol

This repository follows the **[POSSE protocol](https://github.com/MuriloHMoreira/POSSE)** (*Provenance and Ownership of Software with Synthetic Elements*). In Portuguese, "tomar posse" means "to take possession": code _becomes yours_ when you understand it, test it, and answer for it. The name is inspired by Dr. André Guelli's catchphrase, **"Toma posse!"** ("Take possession!").

Taking possession does not erase provenance: code that started with AI stays tagged as such, whatever its validation level.

This project uses AI assistance in its development. Code origin and review status
are tracked per file using the [POSSE protocol](./POSSE.md).

Folder tags reflect the lowest level status of files inside them. For instance:

```
project/                              
├── .github/                          
│   ├── workflows/                    
│   │   └── posse-reminder.yml       
│   ├── copilot-instructions.md      
│   └── PULL_REQUEST_TEMPLATE.md     
├── src/              [AI.R0]         
│   ├── cli.py        [AI.R0]  
│   ├── utils.py      [HU.R3]  
│   └── main.py       [AI.R2]         
├── POSSE.md                          
├── CONTRIBUTING.md                   
└── README.md                         
```

See [POSSE.md](./POSSE.md) for tag definitions and validation criteria.

---

## Installation

POSSE is just a set of text files that should be added in your repository.

**New repository:** create it from this template (**Use this template** on
GitHub), then adapt `README.md`, `LICENSE`, and the tables in `POSSE.md`.

**Existing repository:** copy `POSSE.md` to the root and add a POSSE section
to your `README.md`. The files in `.github/` are optional: a pull request
checklist, an automatic reminder, and instructions for Copilot.

**With GitHub Copilot (optional):** install the skill for all your projects:

```bash
git clone https://github.com/MuriloHMoreira/POSSE.git
mkdir -p ~/.copilot/skills
cp -r POSSE/.copilot/skills/posse-protocol ~/.copilot/skills/
```

Then ask: *"Apply the POSSE protocol to this repository."*

## Usage

1. **Tag the origin.** Who wrote the file: `[AI]`, `[AI+]`, `[HU]`, or `[HU+]`?
2. **Start at `R0`.** Every file is raw until a person reviews it.
3. **Take possession.** Read it (`R1`), test it (`R2`), document and validate
   it (`R3`).
4. **Record it.** Update the tag in the README tree and in the file header:

   ```python
   # POSSE: [AI+.R2] | Reviewed: 2026-12-29
   ```

Only the person who did the review can raise a level. _An AI tool never can._
See [POSSE.md](./POSSE.md) for the full criteria.

## License

The [POSSE protocol](./POSSE.md) is released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) —
free to use and adapt with attribution.

The code in this repository is released under the [MIT License](./LICENSE).

---

> **Note for repos created from this template:** the MIT license in `LICENSE`
> covers this template. Replace it with your project's own license (or update
> the copyright holder and year). If you keep the POSSE protocol, keep the
> CC BY 4.0 notice above. It is required attribution for that document.
