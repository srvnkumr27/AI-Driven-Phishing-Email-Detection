# AI-Driven Phishing Email Detection Using NLP

A machine learning project that classifies emails as **Safe** or **Phishing**. It combines TF-IDF text features with simple structural features of the email and compares four classifiers on one dataset.

Developed as part of the **Summer Internship Program in AI & ML, 2026** at the Indian Institute of Computing and Technology (IICT).

**Status:** Benchmark study in a Jupyter notebook. It is not a deployable email filter. See [Limitations](#limitations).

## Pipeline

```text
Raw emails -> Cleaning -> Feature engineering -> Model training -> Comparison -> Evaluation -> Interpretation
```

The models use two kinds of signal:

- **Text features:** TF-IDF unigrams and bigrams from the cleaned email text.
- **Structural features:** URL, punctuation, digit, length and capitalisation statistics.

## Dataset

The notebook uses a public Kaggle phishing-email dataset: https://www.kaggle.com/datasets/subhajournal/phishingemails/data

The data file is **not included** in this repository. `data/phishing_email_detection` is a text file that contains only the Kaggle link above. Check the dataset page for its terms before you download or redistribute it.

| Category | Emails | Share |
|---|---:|---:|
| Safe Email | 11,322 | 60.7% |
| Phishing Email | 7,328 | 39.3% |
| **Total** | **18,650** | **100%** |

Cleaning removed 16 records with missing text, which leaves 18,629 usable emails.

## Method

### Text cleaning

Remove HTML tags, URLs and email addresses. Lowercase the text. Remove punctuation and digits. Collapse whitespace. Drop emails that are empty after cleaning.

### Features

**TF-IDF:** unigrams and bigrams, English stopwords removed, at most 5,000 terms, minimum document frequency 3.

**Structural features** (computed from the raw text and scaled to 0 to 1 with `MinMaxScaler`):

| Feature | Description |
|---|---|
| `has_url` | Whether the email contains a URL |
| `num_urls` | Number of URLs |
| `num_exclaim` | Number of exclamation marks |
| `num_digits` | Number of digits |
| `text_length` | Length of the raw text |
| `num_words` | Number of words in the cleaned text |
| `uppercase_ratio` | Share of uppercase characters |

Together these give 5,007 features per email (5,000 TF-IDF terms and 7 structural features).

### Split and models

One stratified 80/20 split with `random_state=42`: 14,903 emails for training and 3,726 for testing (1,462 phishing and 2,264 safe).

| Model | Settings |
|---|---|
| Logistic Regression | `max_iter=1000` |
| Random Forest | 200 trees |
| Multinomial Naive Bayes | defaults |
| MLP neural network | hidden layers (64, 32), early stopping, `max_iter=200` |

## Results

Scores on the 3,726-email test set. The notebook encodes **Phishing Email = 0** and **Safe Email = 1**. scikit-learn reports precision, recall and F1 for class 1 by default, so the columns below describe the **Safe Email** class.

| Rank | Model | Accuracy | Precision (Safe) | Recall (Safe) | F1 (Safe) |
|---|---|---:|---:|---:|---:|
| 1 | Neural Network (MLP) | 97.05% | 0.9825 | 0.9686 | 0.9755 |
| 2 | Logistic Regression | 96.89% | 0.9829 | 0.9655 | 0.9742 |
| 3 | Random Forest | 96.48% | 0.9863 | 0.9554 | 0.9706 |
| 4 | Naive Bayes | 94.47% | 0.9371 | 0.9744 | 0.9554 |

For the **Phishing Email** class, the notebook's classification report for the best model (MLP) shows precision 0.95, recall 0.97 and F1 0.96 (rounded to two decimals). The notebook does not save phishing-class scores for the other models. The confusion matrices it plots contain the counts needed to compute them.

**What the ranking can and cannot show.** The first two models differ by 0.16 percentage points of accuracy, about 6 emails out of 3,726. One split cannot tell models that close apart. The notebook does not use cross-validation.

## What the models rely on

The notebook plots Logistic Regression coefficients and Random Forest importances.

- **Phishing signals:** the words `click`, `http`, `free`, `money`, `remove`, `save` and `offer`, plus higher `uppercase_ratio` and `num_exclaim`. In the Random Forest, `num_exclaim` is the most important feature.
- **Safe signals:** words such as `thanks`, `wrote`, `attached`, `university`, `language`, `linguistics` and `edu`, and the names `enron`, `vince` and `louise`.

The Safe-email names and topics look like markers of where the emails came from (for example, a corporate mailbox and an academic mailing list), not features of safe email in general. This is an inference from the charts. The notebook does not test it. In the Random Forest, `enron` ranks second overall.

## Limitations

- **Possible dataset shortcuts.** If the safe and phishing emails come from different sources, a model can score well by recognising the source. The top features above suggest this may be happening. The 97% figures may not carry over to other email collections.
- **No duplicate check.** The notebook does not remove or check for duplicate emails, so the same email could appear in both the training and test sets.
- **Single split.** There is no cross-validation, no confidence interval and no separate validation set.
- **No external test.** The models were not tested on emails from a different source.
- **Narrow feature set.** Only the email body text and the seven structural features are used. Headers, sender reputation and URL reputation are not.
- **Tuning not recorded.** The notebook contains a `GridSearchCV` cell and a cell that saves the cleaned data and a results CSV. Neither was executed in the saved notebook, so there are no tuned results and no output files from it.
- **Not validated for production.** Do not use this notebook's models to filter real mail.

## Reproduce the results

1. Download the dataset from the Kaggle link above.
2. Save it as `Phishing_email.csv` (lowercase `e`) in the folder you run the notebook from. The notebook reads that exact name.
3. Install the libraries:
   ```bash
   pip install pandas numpy scikit-learn scipy matplotlib seaborn jupyter
   ```
4. Open `notebook/project-checkpoint-checkpoint.ipynb` and run all cells. The saved notebook used a Python 3.13.9 kernel.

Running the notebook also saves chart images (`class_distribution.png`, `model_comparison.png`, `confusion_matrices.png`, `roc_curves.png` and others) in the working folder.

## Repository contents

```text
AI-Driven-Phishing-Email-Detection/
├── data/
│   └── phishing_email_detection        # text file with the Kaggle link, not the data
├── notebook/
│   └── project-checkpoint-checkpoint.ipynb
├── presentation/
│   └── Phishing_Detection_Presentation.pptx
├── report/
│   └── comparative analysis report..pdf
├── LICENSE
└── README.md
```

## Future work

- Check for duplicates and split by data source to test for shortcuts
- Cross-validation and a test set from a different email collection
- Transformer-based embeddings such as BERT
- Sender-domain, email-header and URL-level analysis
- A real-time classification API and web interface

## Author

**M. Sravan Kumar Varma**
B.Tech, Computer Science and Engineering (AI & ML)
CMR Technical Campus, Hyderabad, India

- Email: `srvnkumr27@gmail.com`
- GitHub: [srvnkumr27](https://github.com/srvnkumr27)

## License

MIT. See [LICENSE](LICENSE). The license covers this repository's own files. It does not cover the Kaggle dataset.
