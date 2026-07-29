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

## ⚙️ RapidMiner Process Design & Steps
The text mining and classification workflow implemented in RapidMiner consists of the following operators:
1. **Read CSV**: Imports the text dataset into the environment.
2. **Set Role**: Defines the target attribute (sentiment label) and regular text attributes.
3. **Nominal to Text**: Converts nominal data types into text format for processing.
4. **Process Documents from Data**: Handles text tokenization, lowercasing, stop-words removal, and N-grams generation.
5. **Cross-Validation (5-Fold)**: 
   - **Training Side**: Uses the **SVM** (Support Vector Machine) operator to train the model.
   - **Testing Side**: Uses **Apply Model** followed by **Performance** to evaluate the classification metrics.

---

## 🔍 Key Sentiment Drivers (Top Negative Words)
The model identified the following key negative words with the highest feature weights driving the sentiment:
- `bad`
- `awful`
- `worst`
- `boring`
- `waste`
- `stupid`
- `poor`
- `problem`
- `unfortunately`
- `worse`

---

## 📁 Repository Contents
- **`Proj_Ghadeer.pdf`**: The complete lab assignment document including all questions, answers, and detailed step-by-step screenshots.
- **`svm_results_baseline.png`**: Baseline confusion matrix and metrics.
- **`svm_results_optimized.png`**: Optimized confusion matrix and metrics after parameter tuning.
