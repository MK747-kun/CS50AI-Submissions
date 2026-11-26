# CS50 AI - Project 4a: Shopping

Predicts online customer purchasing intent using a 1-Nearest-Neighbor (`KNeighborsClassifier(n_neighbors=1)`) classifier trained on user session metrics.

## Project Structure

```text
shopping/
├── shopping.py   # load_data, train_model, and evaluate implementations
└── README.md     # Setup, dependencies, and GitHub submission guide
```

## Setup & Running Locally

Requires **Python 3.12** and `scikit-learn`:

```bash
pip install scikit-learn
python shopping.py shopping.csv
```

*(Place CS50's `shopping.csv` dataset inside this directory when running locally.)*

## CS50 GitHub Submission

When pushing directly via Git to `me50/MK747-kun`, **only stage and commit `shopping.py`** (do not upload `shopping.csv` or `README.md`):

```bash
git init
git checkout -b ai50/projects/2024/x/shopping
git add shopping.py
git commit -m "Submit CS50 AI Shopping"
git remote add origin https://github.com/me50/MK747-kun.git
git push -u origin ai50/projects/2024/x/shopping
```
