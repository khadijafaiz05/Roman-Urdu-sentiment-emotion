# Sentiment and Emotion Detection in Roman Urdu–English Code-Switched Text

**AI2002 – Artificial Intelligence | Group F26-09 | Track A: Research & Development**  
FAST-NUCES, Lahore

## Project Overview

This project investigates sentiment and emotion classification in social media text written in Roman Urdu, English, or a mixture of both. Non-standard spellings, code-switching, slang, class imbalance and noisy labels make this a challenging natural language processing (NLP) task.

We compare classical machine learning, deep learning and multilingual transformer models under a common evaluation protocol to determine whether more complex models improve performance on this dataset.

## Team Members

| Name | Student ID | Role |
| --- | --- | --- |
| Eman Faisal | 24L-2514 | Group Lead |
| Mahnoor Fatima | 24L-2533 | Member |
| Khadija Faiz | 24L-2554 | Member |

## Objectives

- Develop a preprocessing pipeline for noisy Roman Urdu–English text.
- Classify sentiment into three classes and emotion into ten classes.
- Compare TF-IDF classifiers, BiLSTM and XLM-R using fixed data splits.
- Investigate class imbalance, code-mixing, model errors and feature ablations.
- Document experimental findings and support reproducibility.

## Dataset

**Source:** [Emotions Lexicons in Roman Urdu, along with Emotion Polarity and Mood categorization](https://data.mendeley.com/datasets/d5j9fgbdcn/1), Asia Siddiqui and Syed Asif Ali (2023), Mendeley Data, V1. DOI: `10.17632/d5j9fgbdcn.1`. The source dataset is licensed under CC BY 4.0.

The dataset contains 9,818 annotated tweets and 14,048 bilingual lexicon entries. After cleaning and deduplication, 9,416 tweets remain.

| Split | Samples | Approximate proportion |
| --- | ---: | ---: |
| Training | 6,591 | 70% |
| Validation | 1,412 | 15% |
| Testing | 1,413 | 15% |
| Total | 9,416 | 100% |

**Sentiment:** negative, neutral, positive.

**Emotion:** anger, anticipation, disgust, fear, interest, joy, neutral, sadness, surprise, trust.

The labels are lexicon-derived rather than independently human-verified. The original `Lexicon` and `Mood` columns are excluded from model inputs to prevent direct label leakage.

## Methodology

```mermaid
flowchart TD
    A[Raw tweets and emotion lexicon] --> B[Cleaning and deduplication]
    B --> C[Roman Urdu normalization and feature extraction]
    C --> D[Stratified train / validation / test split]
    D --> E[TF-IDF classifiers]
    D --> F[BiLSTM]
    D --> G[XLM-R]
    E --> H[Validation-based model selection]
    F --> H
    G --> H
    H --> I[Held-out test evaluation]
    I --> J[Error analysis and model comparison]
```

Preprocessing includes label cleaning, removal of conflicting and duplicate tweets, URL and mention handling, emoji conversion, spelling normalization, language tagging and lexicon feature extraction. A lightly cleaned text version is used for XLM-R. Splits are stratified by emotion with seed 42; class weights are calculated from the training set only.

### Models Implemented

| Family | Models / approach |
| --- | --- |
| Baseline | Majority-class classifier |
| Classical ML | Logistic Regression, LinearSVC, Complement Naive Bayes |
| Features | Word and character TF-IDF, optional lexicon counts |
| Deep learning | Bidirectional LSTM (BiLSTM) |
| Transformer | Fine-tuned XLM-R base |

Macro-F1 is the primary evaluation metric because of class imbalance. Hyperparameters and model selection use the validation set; final results use the held-out test set. Evaluation also includes accuracy, per-class metrics, confusion matrices, bootstrap confidence intervals, ablation studies and language-group analysis.

## Experimental Results

Held-out test macro-F1 (rounded to three decimals):

| Model | Sentiment | Emotion |
| --- | ---: | ---: |
| LinearSVC + lexicon | **0.432** | 0.180 |
| LinearSVC | 0.418 | **0.173** |
| Logistic Regression | 0.417 | 0.153 |
| Complement Naive Bayes | 0.417 | 0.161 |
| BiLSTM | 0.415 | 0.126 |
| XLM-R | 0.425 | 0.072 |
| Majority baseline | 0.204 | 0.056 |

Bold values indicate the models selected on validation, not necessarily the highest test score. The selected sentiment model has a 95% bootstrap CI of [0.405, 0.459]; the selected emotion model has a CI of [0.151, 0.192].

![Model comparison](outputs/figures/model_comparison.png)

### Key Findings

- Classical models are competitive with neural models on sentiment; differences between the three model families are not statistically significant for this task.
- LinearSVC significantly outperforms BiLSTM and XLM-R on emotion macro-F1 in the reported experiments.
- Rare emotions and lexicon-derived labels limit performance; many non-neutral emotions are predicted as neutral.
- Sentiment macro-F1 decreases from 0.440 to 0.376 between the least and most code-mixed quartiles.
- Absolute scores remain modest; the results do not establish deployment-ready emotion detection.

### Visualizations

| Sentiment confusion matrix | Emotion confusion matrix |
| --- | --- |
| ![Sentiment](outputs/figures/confusion_sentiment.webp) | ![Emotion](outputs/figures/confusion_emotion.png) |

![Training loss and validation macro-F1](outputs/figures/training_curves.webp)

## Project Phases

| Phase | Description |
| --- | --- |
| [01 – Problem Definition](01_Problem_Definition/) | Proposal, research problem, objectives and scope |
| [02 – Data Acquisition and Preprocessing](02_Data_Acquisition_Preprocessing/) | Dataset exploration, cleaning, normalization and splitting |
| [03 – Model Implementation](03_Model_Implementation/) | Model training and initial experimental results |
| [04 – Evaluation and Comparative Analysis](04_Evaluation_Comparative_Analysis/) | Statistical comparisons, error analysis, ablations and bias probes |
| [05 – Final Output and Analysis](05_Final_Output_Analysis/) | Final-results reproduction notebook and technical analysis |
| [06 – Documentation and Final Report](06_Documentation_Final_Report/) | Final methodology, architecture, findings, challenges and conclusions |

## Repository Structure

```text
Roman-Urdu-sentiment-emotion/
├── 01_Problem_Definition/
├── 02_Data_Acquisition_Preprocessing/
├── 03_Model_Implementation/
├── 04_Evaluation_Comparative_Analysis/
├── 05_Final_Output_Analysis/
├── 06_Documentation_Final_Report/
├── data/
│   ├── raw/
│   │   ├── Mendlexicons.xlsx
│   │   └── mylexi6Men.csv
│   └── processed/
│       ├── train.csv
│       ├── val.csv
│       ├── test.csv
│       └── label_meta.json
├── outputs/
│   ├── results/
│   │   ├── per_language_group.csv
│   │   ├── results_all.csv
│   │   ├── results_test.csv
│   │   └── test_predictions.csv
│   └── figures/
│       ├── confusion_emotion.png
│       ├── confusion_sentiment.webp
│       ├── model_comparison.png
│       └── training_curves.webp
├── docs/                     # Project guidelines, if included
└── README.md
```

## Technologies Used

Python, pandas, NumPy, scikit-learn, SciPy, PyTorch, Hugging Face Transformers, Matplotlib, Seaborn, Jupyter Notebook and Google Colab.

## Installation and Execution

Clone the repository:

```bash
git clone https://github.com/khadijafaiz05/Roman-Urdu-sentiment-emotion.git
cd Roman-Urdu-sentiment-emotion
python -m pip install numpy pandas scipy scikit-learn matplotlib seaborn openpyxl emoji torch transformers sentencepiece jupyter
```

Run the notebooks in phase order using Jupyter or Google Colab. A GPU runtime is recommended for neural model training, particularly XLM-R.

1. **Phase 2:** Run preprocessing using the two raw dataset files. In the notebook's `find()` helper, add `data/raw` to the search directories if running from the repository root.
2. **Phase 3:** Train the models using the fixed CSV splits and `label_meta.json` in `data/processed/`.
3. **Phase 4:** Run the evaluation notebook. Its original training sections can regenerate the Phase 3 outputs. To reuse the uploaded results for the evaluation sections, set `P3 = "outputs/results"` instead of the original `outputs_phase3` path.
4. **Phase 5:** Run the final analysis notebook to reproduce metrics and visualizations from its embedded results and predictions. It does not retrain models or perform live inference.
5. **Phase 6:** Read the final technical report for the complete methodology and additional robustness experiments.

Paths are relative to the working directory. Run from the repository root or adjust paths in the notebooks accordingly. The original notebooks generate directories such as `outputs_phase3` and `figures_phase3`; these are separate from the archived results and figures above.

The Phase 6 report describes an additional reusable Python package, saved classical models, inference scripts, web demo, cross-validation and multi-seed experiments. Those implementation files are not part of the notebook and data inventory documented here. The report also notes that XLM-R weights were not shipped, so its original predictions can be analyzed but exact retraining is not guaranteed.

## Limitations and Future Work

- Lexicon-generated labels may not reflect the actual emotion or sentiment expressed in a tweet.
- Severe emotion class imbalance makes rare-class estimates unstable.
- Code-mixing and spelling variation remain challenging.
- The XLM-R emotion model was under-trained; further tuning and GPU experiments are needed.
- Future work includes human-verified labels, more minority-class examples and independent test datasets.

## References

- Siddiqui, A. and Ali, S. A. (2023). [Roman Urdu emotion dataset](https://doi.org/10.17632/d5j9fgbdcn.1).
- [Dataset construction to detect human behavior with the help of emotions, sentiments and mood for Roman Urdu](https://doi.org/10.1016/j.dib.2023.109906).
- [Sentiment Analysis of Code-Mixed Roman Urdu-English Social Media Text using Deep Learning Approaches](https://ieeexplore.ieee.org/document/9345887/).
- Conneau et al. (2020). Unsupervised Cross-lingual Representation Learning at Scale (XLM-R).
- Hochreiter and Schmidhuber (1997). Long Short-Term Memory.

---
Academic research project developed for AI2002 – Artificial Intelligence, FAST-NUCES Lahore.
