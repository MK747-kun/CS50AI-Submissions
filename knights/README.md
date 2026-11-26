# CS50 AI - Project 1a: Knights

Solves Raymond Smullyan's Knights and Knaves logic puzzles using propositional logic and model checking.

## Project Structure

```text
knights/
├── puzzle.py   # Propositional logic knowledge bases for Puzzles 0-3
├── logic.py    # Logical connectives and model_check engine
└── README.md   # Setup and GitHub submission guide
```

## Running Locally

Requires **Python 3.12** (standard library only).

```bash
python puzzle.py
```

### Expected Deductions
- **Puzzle 0:** `A is a Knave`
- **Puzzle 1:** `A is a Knave`, `B is a Knight`
- **Puzzle 2:** `A is a Knave`, `B is a Knight`
- **Puzzle 3:** `A is a Knight`, `B is a Knave`, `C is a Knight`

## CS50 GitHub Submission

When pushing directly via Git to `me50/MK747-kun`, **only stage and commit `puzzle.py`**:

```bash
git init
git checkout -b ai50/projects/2024/x/knights
git add puzzle.py
git commit -m "Submit CS50 AI Knights"
git remote add origin https://github.com/me50/MK747-kun.git
git push -u origin ai50/projects/2024/x/knights
```
