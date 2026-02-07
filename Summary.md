# Lab Assignment 2 – Experimental Report

This repository contains the implementation and analysis for Assignment 2, and this README file contains the summary for the three experiment.


## Part A – Linear Regression for Citric Acid Prediction

### Objective
The goal of this experiment is to predict the citric acid content of vinho verde wine samples using linear regression based on physicochemical features.

### Methodology

A linear regression model was implemented using the least-squares method.  
Model was trained using different combination of features to determine the optimal combination and explore the impact of different features.

**Steps**:
1. Start with alcohol and density as baseline features  
2. Iteratively add one feature at a time to identify the feature that improves prediction performance the most. Extend the model to four features and then to all available features  
3. Evaluate models using mean squared error and visualize predictions versus ground truth

### Results

| Model | Features | Error |
|-------|----------|-------|
| Model 1 | alcohol, density | 0.1771 |
| Model 2 | alcohol, density, volatile_acidity | 0.1363 |
| Model 3 | alcohol, density, volatile_acidity, fixed_acidity | 0.1242 |
| Full Model | all features | 0.1062 |

### Discussion

- Which features are most important for predicting citric acid?
- Does adding more features always improve the model?
- What did you learn from this exercise?

1. Comparing the results of 2, 3, and 4 feature models, least error was achieved when alcohol, density, and volatile_acidity were used as input features. Therefore, alcohol, density, and volatile_acidity are the three most important features 
for predicting citric acid.
2. From the comparison between adding different features for predicting, we konw that it is not always the case that adding more features improves the model accuracy. For example, adding free_sulfur_dioxide (0.1363) to the three features does not impove the model error than that with three features (0.1363). However, it is more likely to improve the model, to some extent, if more features are included.
3. I learnt how to implement a linear regression model, and gain an intuitive of the features impact on model performance. Different combination of features have different impact on the model performance. In some extent, more number of features improve model performance. This assignment also shows the importance of exploring the feature combination before actually trainig the model.



## Part B – k-Nearest Neighbor Classification

### Objective
Implement a k-Nearest Neighbor classifier and evaluate its performance on a simple Lenses dataset and Credit Approval dataset with various feature types. Explore the impact of data preprocessing on the model performance.

### Methodology

- Implemented k-NN using Euclidean (L2) distance
- For the Credit Approval dataset:
  - Missing values were imputed using class-conditioned statistics (means for continuos features and modes for categorical features)
  - Features were normalized using z-score scaling
- Evaluated classification accuracy for different values of k


### Results

| Dataset | k=1 | k=3 | k=5 | k=7 |
|---------|-----|-----|-----|-----|
| Lenses | 1 | 1 | 1 | 1 |
| Credit Approval | 0.8043 | 0.7971 | 0.8116 | 0.8261 |

### Discussion

1. Which value of k works best for each dataset? Why do you think that is?<br>
The accuracy shows that for the lense datatset, any k is sufficient for accurate detection. 
For thr credit dataset which is more complicated, a k of 7 works best that yeilds the highest accuracy.
2. How did preprocessing affect your results on the Credit Approval dataset?<br>
It improves the model performance.
3. What are the trade-offs of using different values of k?<br>
Smaller values of k can capture finer patterns but are more sensitive to noise and outliers. 
Larger values of k are more robust to noise but may oversmooth decision boundaries and miss local datapoints.
4. What did you learn from this exercise?<br>
This exercise shoed how the choice of k and data preprocessing influence KNN performance. More number of features does not always work better than less number of features. The optimal k depends on the dataset.
It shows the trade-off between model specificty and robustness.

## Part C – Naive Bayes for Spam Detection

### Objective
To implement a Gaussian Naive Bayes classifier for spam email detection using the Spambase dataset.

### Methodology

- Implemented Gaussian Naive Bayes model
- Used log-probabilities to avoid numerical underflow
- Computed class priors and feature-wise likelihoods
- Evaluated the model using multiple classification metrics and identify the 5 top discriminative features by comparing the difference between means for each features.

### Results

| Metric | Value |
|--------|-------|
| Accuracy | 0.8217 |
| Precision | 0.7233 |
| Recall | 0.9385 |
| F1-Score | 0.8170 |

#### Top 5 Most Discriminative Features
1. your  
2. 000  
3. remove  
4. $  
5. you  

### Discussion & Insights

1. Why is Naive Bayes effective for spam detection despite the independence assumption?<br>
Although the independence assumption is not strictly true for spam data, Naive Bayes works well because some spam-related words are highly discriminative on their own such as '$'. The classifier only needs correct relative probabilities make accurate decisions.
2. What are the limitations of your implementation?<br>
The implementation relies on a strong independence assumption and ignores word order. It also can not capture phrase-level or semantic meaning.
3. How could you improve the classifier?<br>
Features can be pre selected to reduce noise for classification. Word counts can also be replaced with Term Frequency–Inverse Document Frequency instead.
4. What did you learn from this exercise?<br>
This exercise showed that simple probabilistic models can still be very effective when applied to appropriate problems.

## Overall Takeaways

- Simple models can achieve strong performance when implemented and analyzed carefully on suitable dataset.
- Feature selection and preprocessing are important for model training and may have significant imapact on trained model performance.
- Each algorithm demonstrates their different trade-offs between interpretability, robustness, and performance.
