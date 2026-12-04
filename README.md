
# Coarse vs Fine-Grained Question Classification Using NLP

## 📌 Project Overview

This project investigates how the granularity of question categories affects the performance of classical Machine Learning models in Natural Language Processing (NLP).

Using the TREC Question Classification dataset, the project compares two classification approaches:

- **Coarse-Grained Classification:** Classifying questions into 6 broad categories.
- **Fine-Grained Classification:** Classifying questions into 50 specific subcategories.

Two machine learning algorithms, Complement Naive Bayes and Linear Support Vector Machine (SVM), are evaluated using TF-IDF text features.

## 🎯 Objectives

- Develop an NLP-based question classification system.
- Compare coarse-grained and fine-grained classification.
- Evaluate Complement Naive Bayes and Linear SVM.
- Study the impact of class imbalance on classification performance.
- Compare models using accuracy, precision, recall, and F1-score.

## 📂 Dataset

**Dataset:** TREC Question Classification Dataset

The dataset contains questions with two levels of labels:

- Coarse labels: 6 categories.
- Fine labels: 50 categories.

The data is divided into three subsets:

| Dataset | Records |
|---|---:|
| Training | 4,907 |
| Validation | 545 |
| Testing | 500 |
| **Total** | **5,952** |

Each question contains its text, coarse label, and fine-grained label.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- TF-IDF Vectorization
- Google Colab / Jupyter Notebook

## ⚙️ Methodology

### 1. Data Loading and Exploration
Loaded training, validation, and testing datasets and examined their structure and class distributions.

### 2. Text Vectorization
Applied TF-IDF (Term Frequency–Inverse Document Frequency) to convert text questions into numerical feature vectors.

Used:
- Word unigrams
- Word bigrams

### 3. Model Development

Two machine learning algorithms were implemented:

**Complement Naive Bayes**
- Suitable for text classification.
- Designed to work effectively with imbalanced datasets.

**Linear Support Vector Machine (SVM)**
- Uses a linear decision boundary to separate question categories.
- Class weighting was applied to address class imbalance.

### 4. Model Selection
The validation dataset was used for model and hyperparameter selection.

The test dataset remained untouched until final evaluation.

### 5. Model Evaluation
Performance was evaluated using:

- Accuracy
- Precision
- Recall
- Macro F1-score
- Weighted F1-score
- Confusion Matrix

## 📊 Results

The selected Linear SVM achieved the following results:

| Classification Task | Macro F1-Score | Weighted F1-Score |
|---|---:|---:|
| Coarse (6 Classes) | 0.882 | 0.894 |
| Fine (50 Classes) | 0.734 | 0.811 |

**Key Findings:**

- Coarse-grained classification achieved better performance than fine-grained classification.
- Moving from 6 broad classes to 50 specific classes reduced Macro F1-score by approximately 0.148.
- Fine-grained classification was more challenging due to the larger number of categories and limited observations in some classes.
- Macro F1-score highlighted the impact of underrepresented categories.

## 📈 Conclusion

The project demonstrates that increasing classification granularity makes question classification more challenging.

Linear SVM achieved strong performance, particularly for coarse-grained classification. However, performance decreased when the number of categories increased from 6 to 50.

The findings highlight the importance of class distribution, feature representation, and evaluation metrics in NLP classification tasks.

## 📁 Project Structure

```text
Coarse-vs-Fine-Grained-Question-Classification/
│
├── trec_nlp.ipynb
└── README.md
```



## 👨‍💻 Author
Prakhar Gupta 
