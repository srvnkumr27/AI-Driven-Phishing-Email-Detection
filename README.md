# AI-Driven Phishing Email Detection Using NLP

An end-to-end machine learning project for detecting **phishing emails** using Natural Language Processing (NLP), TF-IDF features, structural email metadata, and comparative machine learning models.

The goal is to automatically classify an email as **Safe** or **Phishing** and identify the linguistic and structural signals that contribute to the prediction.

---

## 🚀 Project Overview

Phishing emails commonly use social engineering techniques such as urgency, deceptive wording, suspicious URLs, unusual formatting, and monetary language to manipulate users.

This project builds a complete phishing-email detection pipeline:

```text
Raw Emails
    ↓
Data Cleaning
    ↓
Feature Engineering
    ↓
Model Training
    ↓
Model Comparison
    ↓
Evaluation
    ↓
Interpretation
```

The model uses two major categories of signals:

- **Linguistic features:** TF-IDF unigrams and bigrams extracted from email text.
- **Structural features:** URL-related and text-formatting statistics such as URL count, exclamation count, digit count, text length, word count, and uppercase ratio.

> Developed as part of the **Summer Internship Program in AI & ML, 2026 — Indian Institute of Computing and Technology (IICT).**

---

## 📊 Dataset

The dataset contains **18,650 labeled emails**:

| Category | Emails | Percentage |
|---|---:|---:|
| Safe Emails | 11,322 | 60.7% |
| Phishing Emails | 7,328 | 39.3% |
| **Total** | **18,650** | **100%** |

During preprocessing, **16 records with missing email text were removed**, leaving **18,629 usable records**.

---

## 🧠 Methodology

### 1. Data Preprocessing

The email text is cleaned using the following steps:

- Remove HTML tags
- Remove embedded URLs
- Remove email addresses
- Convert text to lowercase
- Remove punctuation and digits
- Remove redundant whitespace
- Remove empty records

### 2. Feature Engineering

#### TF-IDF Features

- Unigrams + bigrams
- English stopword removal
- Maximum vocabulary: **5,000 terms**
- Minimum document frequency: **3**

#### Structural Email Features

| Feature | Description |
|---|---|
| `has_url` | Whether the email contains a URL |
| `num_urls` | Number of URLs detected |
| `num_exclaim` | Number of exclamation marks |
| `num_digits` | Number of digits |
| `text_length` | Length of the email text |
| `num_words` | Number of words |
| `uppercase_ratio` | Ratio of uppercase characters |

These structural features are combined with the TF-IDF representation to provide the models with both **textual and behavioral signals**.

---

## 🤖 Models Compared

The following models were trained and evaluated:

- Logistic Regression
- Random Forest
- Multinomial Naive Bayes
- Multi-Layer Perceptron (MLP / Neural Network)

---

## 📈 Results

| Rank | Model | Accuracy | F1-Score |
|---|---|---:|---:|
| 🥇 | **Neural Network (MLP)** | **97.05%** | **0.9755** |
| 🥈 | Logistic Regression | 96.89% | 0.9742 |
| 🥉 | Random Forest | 96.48% | 0.9706 |
| 4 | Naive Bayes | 94.47% | 0.9554 |

### 🏆 Best Model

The **MLP Neural Network** achieved the best overall performance with:

- **Accuracy:** 97.05%
- **F1-score:** 0.9755

This indicates that combining TF-IDF text representations with structural email signals can provide strong performance for phishing-email classification on this dataset.

---

## 🔍 Evaluation

The project evaluates the models using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC Curve
- ROC-AUC
- Feature Importance

---

## 💡 Key Findings

The analysis found that phishing predictions were strongly influenced by **urgency and monetary language**. Structural signals such as **uppercase ratio** and **exclamation count** also provided meaningful predictive information.

The comparison also shows that the MLP performed slightly better than the other tested models on the reported accuracy and F1-score metrics.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF
- Logistic Regression
- Random Forest
- Multinomial Naive Bayes
- Multi-Layer Perceptron (MLP)
- Jupyter Notebook

---

## 📁 Project Structure

```text
AI-Driven-Phishing-Email-Detection/
│
├── data/
│   ├── Phishing_Email.csv
│   └── Phishing_Email_cleaned.csv
│
├── notebooks/
│   └── project-checkpoint.ipynb
│
├── reports/
│   └── comparative analysis report.pdf
│
├── presentation/
│   └── Phishing_Detection_Presentation.pptx
│
└── README.md
```

---

## 🔮 Future Work

Potential improvements include:

- Transformer-based embeddings
- BERT-based phishing detection
- Sender-domain reputation analysis
- Email-header analysis
- URL-level threat analysis
- Real-time classification API
- Web-based phishing detection interface
- Continuous model retraining

---

## 👨‍💻 Author

**M. Sravan Kumar Varma**  
B.Tech — Computer Science and Engineering (AI & ML)  
CMR Technical Campus, Hyderabad, India

- 📧 Email: `srvnkumr27@gmail.com`
- 💻 GitHub: [srvnkumr27](https://github.com/srvnkumr27)

---

## 🙏 Acknowledgement

Developed as part of the **Summer Internship Program in AI & ML, 2026** at the **Indian Institute of Computing and Technology (IICT)**.
