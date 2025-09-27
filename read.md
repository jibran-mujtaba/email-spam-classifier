#  Email Spam Classification

This project aims to classify emails as **Spam** or **Ham (Not Spam)** using traditional Machine Learning techniques. The dataset contains real email messages and labels, allowing us to train and evaluate a text classification model.

---


##  Dataset Description

The dataset was originally collected from the [SpamAssassin Public Corpus](https://spamassassin.apache.org/old/publiccorpus/).
The dataset paths keep changing. You can Contact me for the dataset if not found. Or the emails_dataset.csv can also be used.
It contains three folders:

- `easy_ham` – legitimate emails that are easy to classify  
- `hard_ham` – legitimate emails that are harder to classify  
- `spam_2` – spam messages

After preprocessing and cleaning, the dataset was converted into a single CSV file:

- **Total samples:** 4198  
- **Ham emails:** 2801  
- **Spam emails:** 1397  

| Column | Description                     |
|--------|---------------------------------|
| text   | Raw email content               |
| label  | `ham` or `spam` classification  |

---

##  Model Training

The following steps were used to train the classifier:

1. **Data Cleaning:** Removed corrupt or unlabeled rows, cleaned headers, and formatted text.
2. **Text Vectorization:** Applied `TfidfVectorizer` to convert email text into numerical features.
3. **Model:** Trained a Logistic Regression classifier on the transformed features.
4. **Evaluation:** Split dataset into 80% training and 20% testing sets.

###  Results

| Metric       | Value |
|--------------|-------|
| Accuracy     | 94.3% |
| Precision    | 93%   |
| Recall       | 94%   |
| F1 Score     | 93%   |

**Confusion Matrix:**
[[551 29]
[ 19 241]]
👤 Author

Jibran Mujtaba
Data Scientist