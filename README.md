# Amharic Social Media Sentiment Analysis: TF-IDF vs. BERT

This project classifies Amharic social media posts as **positive**, **neutral** or **negative**. It compares two models:

- **TF-IDF** (word and character n-grams) with a linear classifier
- **Amharic BERT** ([`rasyosef/bert-medium-amharic`](https://huggingface.co/rasyosef/bert-medium-amharic)), fine-tuned on the same data

It also masks personal information, checks the models for bias and includes a small web demo.

Capstone Project 6, course ArIn7017.

## Contents

- [Results](#results)
- [Dataset](#dataset)
- [Quick start](#quick-start)
- [How to read the code](#how-to-read-the-code)
- [Outputs](#outputs)
- [Data Source](#data-source)
- [Privacy and limitations](#privacy-and-limitations)

## Results

Scores on the test set (1,288 posts):

| Model | Accuracy | Macro-F1 | Weighted F1 |
| --- | --- | --- | --- |
| TF-IDF + Logistic Regression | 0.578 | 0.574 | 0.578 |
| Amharic BERT (fine-tuned) | 0.649 | 0.647 | 0.650 |

BERT results may differ slightly between GPU runs.

## Dataset

**Download:** [dataset file on Google Drive](https://drive.google.com/file/d/10EcmYKY7PfIBTqEuF98oQwZ6JWUwIBxx/view?usp=sharing) (about 1.55 MB)

The notebook downloads it automatically. To download it yourself:

```bash
pip install gdown
mkdir -p data
gdown 10EcmYKY7PfIBTqEuF98oQwZ6JWUwIBxx -O data/all_data_raw
```

| Property | Value |
| --- | --- |
| Language | Amharic, with some English words |
| Size | About 8,580 posts |
| Labels | Negative, neutral, positive |
| Split | 70% train, 15% dev, 15% test (seed 42) |

## Repository contents

| File | Purpose |
| --- | --- |
| `Amharic_Sentiment_Final.ipynb` | All the code, from loading data to the demo |
| `README.md` | This guide |

## Quick start

### Google Colab (recommended)

1. Open `Amharic_Sentiment_Final.ipynb` in [Google Colab](https://colab.research.google.com).
2. Select **Runtime > Change runtime type > T4 GPU**.
3. Select **Runtime > Restart session and run all**.
4. In Step 11, allow access to Google Drive if you want to keep the results.

### Environment

The notebook uses Python 3 with these libraries:

```bash
pip install numpy pandas matplotlib scikit-learn imbalanced-learn torch transformers gdown gradio joblib
```

Step 11 uses `google.colab`, so skip it when running outside Colab.

## How to read the code

The project is one notebook. Read it from top to bottom; each step has a short heading.

| Step | What it does |
| --- | --- |
| 0. Setup | Imports libraries and fixes the random seed (42) |
| 1. Load data | Downloads the data file and splits it 70% train, 15% dev, 15% test |
| 2. Inspect data | Shows the columns and label distribution |
| 3. Privacy | Masks links, e-mail addresses, user names, phone numbers and names that follow a title |
| 4. Preprocessing | Cleans Amharic text and merges letters that sound the same |
| 5. TF-IDF model | Trains the traditional model and picks its settings on the dev set |
| 6. BERT model | Fine-tunes Amharic BERT and keeps the best epoch |
| 7. Comparison | Compares scores and saves the errors |
| 8. Bias audit | Tests groups of posts and swaps identity words in test sentences |
| 9. Mitigation | Tries SMOTE and identity augmentation on the TF-IDF model |
| 10. Demo | Starts a Gradio page that compares both models |
| 11. Save | Copies the models and results to Google Drive |

## Outputs

Running the notebook creates:

- `data/`: anonymized train, dev and test files
- `results/`: score tables, charts, error list, bias and mitigation reports, and the saved models

## Data Source

- **Type:** publicly available **[confirm before publishing]**
- **Source:** S. M. Yimam, H. M. Alemayehu, A. A. Ayele and C. Biemann, ["Exploring Amharic Sentiment Analysis from Social Media Texts"](https://aclanthology.org/2020.coling-main.91.pdf), COLING 2020. Repository: https://github.com/uhh-lt/ASAB
- **License:** the paper is CC BY 4.0 and the repository is Apache-2.0. The repository has tweet IDs and labels, not tweet text.
- **Download:** see [Dataset](#dataset).

## Privacy and limitations

- The name masking is not complete. Some personal names remain in the data.
- Most posts are general or political, not about local products.
- Do not enter personal information in the demo, because its link is public.
- The models make mistakes and should not be used to judge individuals.
