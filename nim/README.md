# CS50 AI - Project 4b: Nim

Reinforcement learning Q-learning agent that teaches itself optimal Nim strategy through self-play.

## Project Structure

```text
nim/
├── nim.py      # Nim environment and NimAI Q-learning implementation
├── play.py     # Training and human-vs-AI gameplay runner
└── README.md   # Setup and GitHub submission guide
```

## Setup & Running Locally

Requires **Python 3.12** (standard library only; no third-party dependencies):

```bash
python play.py
```

## CS50 GitHub Submission

When pushing directly via Git to `me50/MK747-kun`, **only stage and commit `nim.py`** (do not upload `play.py` or `README.md`):

```bash
git init
git checkout -b ai50/projects/2024/x/nim
git add nim.py
git commit -m "Submit CS50 AI Nim"
git remote add origin https://github.com/me50/MK747-kun.git
git push -u origin ai50/projects/2024/x/nim
```
