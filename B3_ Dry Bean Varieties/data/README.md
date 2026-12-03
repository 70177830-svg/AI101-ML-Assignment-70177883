Dataset Instructions — Task A3 (Dry Bean Dataset)

Per repository guidelines (raw datasets are excluded from Git), the UCI Dry Bean dataset is not committed directly to this folder. Follow the instructions below to fetch and verify the dataset automatically or manually before running A3_Notebook.ipynb.

Dataset Details

Name: Dry Bean Dataset (UCI Machine Learning Repository ID 602)

Source: UCI ML Repository — Dry Bean Dataset

Size: 13,611 raw records (13,543 after removing 68 exact duplicates) across 16 continuous morphological features and 7 bean varieties (~2.4 MB CSV / XLSX)

Option 1: Automatic Download via Python / Google Colab (Recommended)

Install the official UCI repository package (ucimlrepo):

pip install ucimlrepo


Fetch the dataset directly in Python (already included in Cell 1 of A3_Notebook.ipynb):

from ucimlrepo import fetch_ucirepo

dry_bean = fetch_ucirepo(id=602)
X = dry_bean.data.features
y = dry_bean.data.targets
