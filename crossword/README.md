# CS50 AI - Project 3: Crossword

Generates crossword puzzle solutions using Constraint Satisfaction Problem (CSP) techniques: node consistency, AC-3 arc consistency, Minimum Remaining Values (MRV), Degree heuristic, Least-Constraining Values (LCV), and backtracking search with MAC (Maintaining Arc Consistency).

## Project Structure

```text
crossword/
├── generate.py          # CrosswordCreator CSP solver implementation
├── crossword.py         # Variable and Crossword definitions
├── README.md            # Setup and GitHub submission guide
└── data/
    ├── structure1.txt   # Sample grid layout
    └── words1.txt       # Sample vocabulary list
```

## Running Locally

Requires **Python 3.12** (standard library only for terminal solving; optional `Pillow` for PNG export).

```bash
python generate.py data/structure1.txt data/words1.txt
```

## CS50 GitHub Submission

When pushing directly via Git to `me50/MK747-kun`, **only stage and commit `generate.py`**:

```bash
git init
git checkout -b ai50/projects/2024/x/crossword
git add generate.py
git commit -m "Submit CS50 AI Crossword"
git remote add origin https://github.com/me50/MK747-kun.git
git push -u origin ai50/projects/2024/x/crossword
```
