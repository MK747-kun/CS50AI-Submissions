# CS50 AI - Project 2b: Heredity

Computes posterior gene and trait probability distributions across a family Bayesian Network using exact inference by enumeration.

## Project Structure

```text
heredity/
├── heredity.py       # joint_probability, update, and normalize
├── README.md         # Setup and GitHub submission guide
└── data/
    └── family0.csv   # Sample family dataset for local testing
```

## Running Locally

Requires **Python 3.12** (standard library only).

```bash
python heredity.py data/family0.csv
```

## CS50 GitHub Submission

When pushing directly via Git to `me50/MK747-kun`, **only stage and commit `heredity.py`**:

```bash
git init
git checkout -b ai50/projects/2024/x/heredity
git add heredity.py
git commit -m "Submit CS50 AI Heredity"
git remote add origin https://github.com/me50/MK747-kun.git
git push -u origin ai50/projects/2024/x/heredity
```
