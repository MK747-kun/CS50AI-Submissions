# CS50 AI - Project 0b: Tic-Tac-Toe

Implements an optimal Tic-Tac-Toe AI using **Minimax with Alpha-Beta Pruning**.

## Project Structure

```text
tictactoe/
├── tictactoe.py       # Complete game rules & optimal Minimax AI
├── runner.py          # Pygame graphical interface for playing against the AI
├── requirements.txt   # Python dependencies (pygame)
└── README.md          # Setup and GitHub submission guide
```

## Running Locally

Requires **Python 3.12**.

```bash
pip install -r requirements.txt
python runner.py
```

## CS50 GitHub Submission

When pushing directly via Git to `me50/MK747-kun`, **only stage and commit `tictactoe.py`**:

```bash
git init
git checkout -b ai50/projects/2024/x/tictactoe
git add tictactoe.py
git commit -m "Submit CS50 AI Tic-Tac-Toe"
git remote add origin https://github.com/me50/MK747-kun.git
git push -u origin ai50/projects/2024/x/tictactoe
```
