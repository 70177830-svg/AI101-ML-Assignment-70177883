Dataset Instructions — Task C1 (OPUS-100 English–Urdu)

Per repository guidelines (files > 50 MB and raw datasets are excluded from Git), the OPUS-100 parallel corpus is not committed directly to this folder. Follow the instructions below to fetch and verify the dataset locally or in Google Colab before running C1_notebook.ipynb.

Dataset Details

Name: OPUS-100 (en-ur English–Urdu parallel subset)

Source: Hugging Face Hub — Helsinki-NLP/opus-100

Size: 753,913 raw training pairs (60,000 cleaned subset used), 2,000 validation pairs, 2,000 test pairs (~125 MB Parquet)

Option 1: Automatic Download via Python / Google Colab (Recommended)

Install the Hugging Face datasets library:

pip install datasets


Load the en-ur parallel splits directly in Python (already included in Cell 2 of C1_notebook.ipynb):

from datasets import load_dataset
ds = load_dataset("Helsinki-NLP/opus-100", "en-ur")
