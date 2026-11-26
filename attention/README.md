# CS50 AI - Project 6b: Attention

Masked Language Modeling and BERT self-attention head visualization using Hugging Face `transformers` and TensorFlow.

## Setup & Running Locally

Requires **Python 3.12**, `Pillow`, `tensorflow`, `transformers`, and CS50's `assets/fonts/OpenSans-Regular.ttf` directory:

```bash
pip install -r requirements.txt
python mask.py
```

## CS50 GitHub Submission

When pushing directly via Git to `me50/MK747-kun`, **only stage and commit `mask.py` and `analysis.md`** (do not upload generated `.png` attention diagrams or `assets/`):

```bash
git init
git checkout -b ai50/projects/2024/x/attention
git add mask.py analysis.md
git commit -m "Submit CS50 AI Attention"
git remote add origin https://github.com/me50/MK747-kun.git
git push -u origin ai50/projects/2024/x/attention
```
