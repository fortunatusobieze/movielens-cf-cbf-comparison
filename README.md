# MovieLens CF vs CBF Comparison
This repository contains a mini research project comparing user‑based collaborative filtering (CF) and genre‑based content‑based filtering (CBF) on a MovieLens ratings dataset. The work includes a Python notebook for model implementation and evaluation, and academic reports discussing the methodology, results, limitations, and possible future extensions.

## Contents
- `Notebook/` – Jupyter/Colab notebook implementing CF and CBF.
- `Dataset/` – MovieLens ratings and movie metadata.
- `Reports/` – Academic report files (DOCX).
- `README.md` – Project overview.

## Methods
- User‑based CF using cosine similarity over a user–item rating matrix.
- Genre‑based CBF using TF‑IDF (term frequency–inverse document frequency) features and cosine similarity.
- Offline evaluation using RMSE for CF and precision@10 for CBF.

## Requirements
- Python 3.x
- pandas
- numpy
- scikit‑learn
- matplotlib
