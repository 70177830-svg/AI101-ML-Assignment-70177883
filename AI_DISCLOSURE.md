## A1 - Breast Cancer Diagnosis

I used Claude (Anthropic) for explaining the assignment requirements, generating and debugging the notebook code, and drafting and polishing the wording of the report text. The following parts were generated or substantially assisted by AI: all notebook cells of the A1 notebook and the text of the report sections. I verified this content by running every cell myself in Google Colab, checking the outputs against the reported tables, and reading the library documentation. All experiments, results and analysis in this report were produced and checked by me, and I take full responsibility for this work.

## A2: Concrete Strength Modeling

I used Gemini for drafting notebook code, generating evaluation tables and plots, and assisting with report formatting and prose editing. The following parts were generated or substantially assisted by AI: model training/evaluation workflow and LaTeX report structure/drafting. I verified this content by running A2_Notebook.ipynb and cross-checking all reported dataset statistics (1,005 samples after removing 25 duplicates, 804/201 train/test split) and model metrics (MLPRegressor with engineered +2 features achieving 4.7515 test RMSE and 0.9243 test $R^2$) against the generated outputs. All experiments, results and analysis in this report were produced and checked by me, and I take full responsibility for this work.

## A3 (Dry Bean Dataset)

Per repository guidelines (raw datasets are excluded from Git), the UCI Dry Bean dataset is not committed directly to this folder. Follow the instructions below to fetch and verify the dataset automatically or manually before running A3_Notebook.ipynb.
Dataset Details
Name: Dry Bean Dataset (UCI Machine Learning Repository ID 602)
Source: UCI ML Repository — Dry Bean Dataset
Size: 13,611 raw records (13,543 after removing 68 exact duplicates) across 16 continuous morphological features and 7 bean varieties (~2.4 MB CSV / XLSX)
Automatic Download via Python / Google Colab (Recommended)
Install the official UCI repository package (ucimlrepo):
pip install ucimlrepo ,Fetch the dataset directly in Python (already included in Cell 1 of A3_Notebook.ipynb):
from ucimlrepo import fetch_ucirepo , dry_bean = fetch_ucirepo(id=602) X = dry_bean.data.features y = dry_bean.data.targets

## B1: Fake Job Postings (EMSCAD)
The raw dataset file (fake_job_postings.csv) is not committed to this repository.

Source
Dataset: Real or Fake: Fake Job Posting Prediction (EMSCAD)
Kaggle Link: https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
How to Download
Log in to Kaggle and download fake_job_postings.csv from the dataset page above, or
Configure your Kaggle API credentials (kaggle.json) and run:
kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip

## B2 : Wine reviews

Predicting Wine Critic Scores from Tasting Notes and MetadataI used Google Gemini for generating boilerplate Python code for the scikit-learn preprocessing pipeline (ColumnTransformer, TF-IDF vectorization, and top-$N$ categorical grouping), ablation experiments, diagnostic visualizations, and structuring the two-column LaTeX report. The following parts were generated or substantially assisted by AI: notebook modeling and plotting cells, and initial LaTeX report formatting. I verified this content by executing every notebook cell sequentially in Google Colab (SEED = 42), inspecting all generated figures and console outputs, and cross-checking every metric in the report against the exact notebook outputs. All experiments, results, and analysis in this report were produced and checked by me, and I take full responsibility for this work.

## B3 : E-Commerce Clothing Reviews

I used Google Gemini for generating boilerplate Python code for text cleaning, feature engineering (ColumnTransformer combining TF-IDF with numeric and one-hot encoded categorical features), multi-class and 3-class sentiment re-framing experiments, confusion matrix/diagnostic plotting, and structuring the two-column LaTeX report. The following parts were generated or substantially assisted by AI: notebook data-pipeline/evaluation cells and initial LaTeX report layout drafting. I verified this content by running all cells end-to-end in Google Colab with a fixed random seed, verifying that Recommended IND was excluded to prevent target leakage, and checking all reported metrics and error examples against notebook outputs. All experiments, results, and analysis in this report were produced and checked by me, and I take full responsibility for this work

## C1 :  English–Urdu Translation

Per repository guidelines (files > 50 MB and raw datasets are excluded from Git), the OPUS-100 parallel corpus is not committed directly to this folder. Follow the instructions below to fetch and verify the dataset locally or in Google Colab before running C1_notebook.ipynb.
Dataset Details
Name: OPUS-100 (en-ur English–Urdu parallel subset)
Source: Hugging Face Hub — Helsinki-NLP/opus-100
Size: 753,913 raw training pairs (60,000 cleaned subset used), 2,000 validation pairs, 2,000 test pairs (~125 MB Parquet)
Automatic Download via Python / Google Colab (Recommended)
Install the Hugging Face datasets library:
pip install datasets
Load the en-ur parallel splits directly in Python (already included in Cell 2 of C1_notebook.ipynb):
from datasets import load_dataset ds = load_dataset("Helsinki-NLP/opus-100", "en-ur")

## C2 : News Summerarisation

Per repository guidelines (files > 50 MB and raw datasets are excluded from Git), the BBC News XSum corpus is not committed directly to this folder. Follow the instructions below to fetch and verify the dataset locally or in Google Colab before running C2_notebook.ipynb.
Dataset DetailsName: XSum (BBC News Extreme Summarisation)
Source: Hugging Face Hub — GEM/xsum / EdinburghNLP/xsum
Size: 204,045 raw training pairs (15,000 sampled), 11,332 validation pairs (1,000 sampled), 11,334 test pairs (1,000 sampled) (~333 MB Parquet)
Automatic Download via Python / Google Colab (Recommended)
Install the Hugging Face datasets library:
pip install datasets
Load the XSum splits directly in Python (already included in Cell 2 of C2_notebook.ipynb):
from datasets import load_dataset ds = load_dataset("GEM/xsum")


## Task C3: Image Captioning (Flickr8k)

- Tool: Claude Sonnet 5.5 (Anthropic), used in the claude.ai chat.
- Used for: writing and debugging the notebook cells (C3_Image_Captioning/C3_Notebook.ipynb) and drafting the report text and LaTeX source (C3_Image_Captioning/report/C3_report.tex).
- Verification: I ran every notebook cell myself on Google Colab and checked every number in the report against the notebook output.
- All experiments, results and analysis were produced and checked by me, and I take full responsibility for this work.








