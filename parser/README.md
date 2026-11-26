# CS50 AI - Project 6a: Parser

Context-Free Grammar (CFG) natural language parser and Noun Phrase (NP) chunk extractor built with NLTK.

## Project Structure

```text
parser/
├── parser.py        # preprocess, NONTERMINALS CFG rules, and np_chunk implementation
├── requirements.txt # nltk dependency
└── README.md        # Setup and GitHub submission guide
```

## Setup & Running Locally

Requires **Python 3.12** and `nltk`:

```bash
pip install -r requirements.txt
python parser.py sentences/1.txt
```

*(If NLTK prompts for the `punkt` / `punkt_tab` tokenizer data on first run, execute `python -c "import nltk; nltk.download('punkt_tab')"`.)*

## CS50 GitHub Submission

When pushing directly via Git to `me50/MK747-kun`, **only stage and commit `parser.py`** (do not upload `sentences/`, `requirements.txt`, or `README.md`):

```bash
git init
git checkout -b ai50/projects/2024/x/parser
git add parser.py
git commit -m "Submit CS50 AI Parser"
git remote add origin https://github.com/me50/MK747-kun.git
git push -u origin ai50/projects/2024/x/parser
```
