# Boolean Algebra: From Light Switches to Taming Monster Conditions

[![License: Personal Use](https://img.shields.io/badge/License-Personal%20Use-red.svg)](LICENSE)

A self-contained Jupyter notebook that teaches **Boolean algebra**, the mathematics of true/false
decisions, using real-life examples. Every principle comes with a story, a plain-English
explanation, commented code, and a **truth table that proves it** by checking every possible case.

No previous maths is needed.

## What's inside

1. **The building blocks**: True, False, AND, OR, NOT, and why a truth table is a complete proof
2. **The laws**: identity, domination, idempotent, complement, double negation, commutative,
   associative, distributive, absorption, redundancy, De Morgan and consensus, plus duality
3. **Catching mistakes**: using a truth table to *disprove* a common error
4. **Extra operators**: XOR, NAND, NOR and IMPLIES
5. **A warm-up** simplification
6. **The finale**: a server-room door rule with 10 clauses, 2 extra checks and 7 inputs, reduced in
   nine proven stages to `B and not L and (P or E)`, then checked in all 128 possible cases
7. **A cheat sheet** and **exercises** that mark themselves

## Requirements

- Python 3.9+
- The packages in `requirements.txt` (only Jupyter itself; the notebook's code uses just the
  standard library and Jupyter's own display tools)

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

On macOS/Linux, activate with `source .venv/bin/activate` instead.

## Running the notebook

```bash
.venv\Scripts\jupyter-lab.exe boolean_algebra_guide.ipynb
```

(macOS/Linux: `.venv/bin/jupyter-lab boolean_algebra_guide.ipynb`)

Run the cells from top to bottom. It works offline and finishes in a few seconds. The notebook is
saved with its results, so you can also read it without running anything.

## Proving your own conditions

After running the cells in Step 2, you can test any rule of your own:

```python
prove("not (tea or coffee)", "not tea and not coffee")      # stops with an error if they differ
disprove("not (tea or coffee)", "not tea or not coffee")    # highlights the rows that differ
truth_table("tea and (milk or lemon)")                      # just show the table
```

## License

Copyright © 2026 Trevor Smith. All rights reserved. Released under a [Personal Use License](LICENSE).

In plain terms:

- ✅ You **can** download it from this repository and use it for free, for personal use, study or at work (including teaching).
- ✅ You **can** change it for your own private use.
- ❌ You **can't** share, copy, upload or distribute it, modified or not. To tell someone about it, send them a link to this repository.
- ❌ You **can't** sell it, or charge for a product or service based on it.
- ❌ You **can't** remove the copyright notice or present it as your own work.

The full [LICENSE](LICENSE) text is the legally binding version; this summary is just a guide. This is proprietary material, not open source.
