# Machine Learning Lab Journal 12

**Name:** Amna Manzoor  
**Enrollment:** 03-135232-010  
**Course:** Machine Learning Lab (AIL-301)

## Datasets
- **DS1:** German Credit (1000 records, predicts good or bad credit risk)
- **DS2:** Handwritten Digits (from scikit-learn)

## What is included
1. Data preprocessing (encoding and scaling)
2. Clustering: K-Means and Hierarchical, with validation scores
3. Feature selection using Mutual Information
4. Balancing with SMOTE and Random Oversampling
5. Classifiers: Logistic Regression, Decision Tree, Random Forest, SVM, Gradient Boosting
6. Feature extraction on DS2 using PCA

## Results
- Best on DS1: SVM with Random Oversampling (F1 = 0.624, accuracy = 0.747)
- Best on DS2: SVM after PCA (accuracy = 0.989)

## How to run
pip install pandas matplotlib scikit-learn imbalanced-learn notebook

Then open the notebook and run all cells.
