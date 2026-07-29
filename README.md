# 📊 Sentiment Analysis & SVM with RapidMiner

> A comprehensive lab project focusing on text mining, sentiment analysis, and machine learning classification using RapidMiner Studio.

---

## 🚀 Project Overview
This repository contains the complete implementation and lab report for analyzing textual reviews (Positive vs. Negative sentiment) and training a Support Vector Machine (SVM) classification model.

---

## 📈 Key Results & Optimization
The project demonstrates how parameter tuning can significantly improve model performance.

### Model Performance Summary
| Model Stage | SVM Kernel | Parameter C | Accuracy |
| :--- | :--- | :--- | :--- |
| **Baseline** | `dot` | `0` | **74.22%** |
| **Optimized** | `anova` | `1` | **81.59%** |

---

## 🛠️ Key Steps & Methodology
1. **Text Preprocessing:** Converting nominal data to text, tokenization, lowercasing, stop-words removal.
2. **Exploratory Data Analysis:** Word frequency analysis and N-grams generation.
3. **Model Training & Validation:** Implementing a 5-fold Cross-Validation process with the SVM algorithm.
4. **Performance Evaluation:** Analyzing accuracy, class precision, recall, and feature weights.

---

## 📁 Repository Contents
The complete lab assignment document including all questions, answers, and detailed step-by-step screenshots.

---

## 📸 Project Results Showcase
Here are the key outputs generated from the RapidMiner process:

### 1. Baseline SVM Results (Accuracy: 74.22%)
*Figure 1: Confusion matrix and metrics before parameter tuning.*
![Baseline SVM Results](svm_results_baseline.png)

### 2. Optimized SVM Results (Accuracy: 81.59%)
*Figure 2: Improved confusion matrix and metrics after changing kernel to 'anova' and C to '1'.*
![Optimized SVM Results](svm_results_optimized.png)

### 3. Top Sentiment Drivers
*Figure 3: Feature weights showing top positive and negative words influencing the model.*
| Top Negative Words | Top Positive Words |
| :--- | :--- |
| ![Negative Words](top_negative_words.png) | ![Positive Words](top_positive_words.png) |
