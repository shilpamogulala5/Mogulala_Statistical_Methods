
# Statistical Methods<br>

**Student Name:** Shilpa Mogulala<br>
**University:** Southwest Baptist University<br>
**Assignment:** Module 8 – Portfolio Creation<br>

## Introduction<br>

Welcome to my Statistical Methods portfolio. This repository showcases the seven practical projects I completed throughout this course using Python and Google Colab. These assignments helped me develop my knowledge of statistical analysis, data visualization, predictive modeling, and machine learning through hands-on implementation.<br>

Throughout this course, I worked with different datasets related to population statistics, annual income, customer conversion rates, housing prices, loan defaults, and customer segmentation. Each project allowed me to connect statistical theory with practical applications and improve my ability to interpret data-driven results.<br>

## Reflection<br>

### Knowledge Gained Across the Course<br>

My experience in this Statistical Methods course helped me understand that data science involves much more than writing Python code or training machine learning models. It requires understanding the characteristics of data, selecting appropriate statistical techniques, evaluating assumptions, and interpreting results carefully. The seven projects gradually introduced me to these responsibilities and helped me build a strong foundation in statistical analysis.<br>

In the first project, I explored population and gun murder rate data across the 50 U.S. states. I learned the differences between the mean, median, trimmed mean, weighted mean, and weighted median. Comparing standard deviation with median absolute deviation also helped me understand how extreme observations can affect statistical measurements. Through histograms, density curves, and boxplots, I learned how visualizations can reveal patterns that are not immediately visible in numerical summaries.<br>

The second project introduced me to sampling distributions and bootstrap resampling. I worked with LendingClub annual income data and selected a sample of 20 observations. By generating 1,000 bootstrap samples, I learned how repeated sampling can help estimate the variability of a statistic. The estimated standard error was approximately $7,604.80, and the 95% confidence interval ranged from $59,195.48 to $89,565.75. This assignment improved my understanding of uncertainty and the importance of interpreting confidence intervals correctly.<br>

The third project helped me understand statistical experiments and significance testing through a comparison of conversion rates between two pricing groups. I performed 3,000 permutation tests and obtained a two-sided p-value of 0.6760. Although the conversion rate for Group A was slightly higher than Group B, the difference was not statistically significant at the 0.05 significance level. This experience taught me that an observed difference does not automatically provide sufficient evidence of a meaningful effect.<br>

The regression project introduced me to supervised learning through the King County housing dataset. I compared simple and multiple linear regression models to predict adjusted house sale prices. Adding multiple predictors improved the R-squared value from 0.4832 to 0.5406 and reduced the root mean squared error. I also learned how residual plots can reveal problems such as heteroskedasticity. This project helped me understand that model evaluation should include both numerical performance measures and diagnostic analysis.<br>

The classification and statistical machine learning projects taught me how supervised learning can be applied to financial risk assessment. I worked with Naive Bayes, Logistic Regression, Random Forest, and XGBoost classifiers to predict loan defaults. One of my most important lessons was understanding why accuracy can be misleading when datasets contain imbalanced classes. Evaluating precision, recall, and ROC-AUC helped me recognize the importance of selecting performance measures that align with the actual business problem.<br>

The final project introduced me to unsupervised learning through Principal Component Analysis and K-Means clustering. Unlike supervised learning, unsupervised learning does not require predefined target labels. I worked with a synthetic dataset containing 400 customer records and used PCA to reduce the number of dimensions. The first two principal components explained approximately 87.2% of the total variance. Using the elbow method, I identified three customer segments and interpreted their characteristics. This project helped me understand how machine learning can discover useful patterns without relying on labeled outcomes.<br>

### Technical and Analytical Skills Developed<br>

Throughout this course, I improved my Python programming skills by working with libraries such as Pandas, NumPy, Matplotlib, Seaborn, SciPy, Statsmodels, Scikit-learn, and XGBoost. I became more comfortable loading datasets, selecting relevant features, performing statistical calculations, and presenting results through meaningful visualizations.<br>

I also developed practical experience in data preprocessing. During the classification and ensemble learning projects, I worked with missing-value imputation, feature standardization, categorical variable encoding, and training and testing data preparation. These activities helped me understand why preparing data correctly is an important step before implementing machine learning algorithms.<br>

Another important skill I developed was model tuning and evaluation. In the statistical machine learning project, I used grid search and cross-validation to explore suitable hyperparameters for Random Forest and XGBoost. I learned how maximum tree depth, learning rate, and L2 regularization can influence model complexity and performance. Working with out-of-bag error estimates, feature importance, and learning curves also improved my understanding of model behavior.<br>

My data visualization skills improved significantly throughout the course. I gained experience creating histograms, boxplots, density curves, QQ-plots, regression diagnostic plots, feature importance charts, learning curves, scree plots, and cluster visualizations. These visualizations helped me communicate statistical findings more effectively and identify relationships that were difficult to understand through numerical results alone.<br>

### Preparation for Real-World Data Science Tasks<br>

The projects completed in this course helped me understand how statistical methods can support practical decision-making in different industries. Exploratory data analysis can help organizations identify unusual observations, understand performance trends, and evaluate the quality of their data. Sampling methods can support population estimates when collecting information from every individual is not practical.<br>

The statistical experiments project demonstrated how significance testing can be applied to pricing strategies, marketing campaigns, and product improvements. I learned that organizations should evaluate whether observed differences are supported by statistical evidence before making important business decisions.<br>

The housing price prediction project showed me how regression models can support real estate valuation, financial forecasting, and business planning. However, I also learned that predictive models have limitations and that assumptions should be evaluated before relying on their results.<br>

The loan default classification projects were particularly useful because they demonstrated the importance of balancing technical performance with business requirements. A financial institution may prioritize identifying potential defaults because missing a high-risk borrower can result in financial losses. However, increasing recall can also increase false positives, potentially affecting qualified applicants. This experience helped me understand that selecting a model requires considering both analytical results and the consequences of its predictions.<br>

The customer segmentation project was another valuable learning experience because it demonstrated how unsupervised learning can support marketing and customer relationship management. Identifying different customer groups based on spending patterns, age, visit frequency, and average order value can help businesses develop targeted strategies. These projects have prepared me to approach real-world data science problems with greater confidence and a more structured analytical mindset.<br>

### How Artificial Intelligence Supported My Learning<br>

Throughout this course, I used Generative AI as an additional learning and programming resource. Google Gemini helped me understand unfamiliar Python functions, develop code structures, troubleshoot errors, and explore different approaches to statistical analysis. Its explanations were particularly useful when working with bootstrap resampling, classification metrics, hyperparameter tuning, and principal component analysis.<br>

During the sampling distributions project, Gemini assisted me with organizing the bootstrap workflow and understanding how standard error and confidence intervals are calculated. In the classification project, AI assistance helped me explore why the original classifiers produced zero recall for the minority default class and how class weighting could improve the identification of default cases.<br>

In the statistical machine learning project, Gemini helped me understand the differences between bagging and boosting, configure hyperparameter searches, and explore the role of regularization. In the unsupervised learning project, it supported the development of the synthetic customer dataset, feature standardization, PCA implementation, and cluster visualization.<br>

Although AI provided useful assistance, I also recognized that relying on it too heavily could reduce opportunities to practice programming and independent problem-solving. AI-generated explanations can sometimes sound convincing even when they do not match the actual numerical results. For example, model comparisons should be based on the calculated evaluation metrics rather than accepting a generated conclusion without verification.<br>

This course helped me understand the importance of reviewing AI-generated code, checking statistical assumptions, comparing explanations with actual outputs, and consulting course materials. I believe AI is most beneficial when it supports independent learning rather than replacing critical thinking. Moving forward, I plan to continue using AI responsibly while strengthening my ability to solve statistical and programming problems independently.<br>

## AI Statement<br>

I used Google Gemini as an interactive Generative AI programming and learning assistant while completing my Statistical Methods assignments. Gemini assisted me with developing Python code, debugging programming errors, organizing notebook sections, explaining statistical concepts, and improving data visualizations. I used its assistance to understand bootstrap resampling, permutation testing, regression diagnostics, classification metrics, class weighting, Random Forest, XGBoost, principal component analysis, and K-Means clustering. I also worked with Gemini to structure analytical workflows and explore the interpretation of model results. My approach involved reviewing the suggested code, checking dataset characteristics, examining numerical outputs, and comparing the explanations with the assignment requirements. I recognize that AI-generated content may contain mistakes, so independent verification and statistical reasoning remain essential. Using Gemini helped me improve my productivity and understanding while highlighting the importance of developing my own programming and analytical skills.<br>

## Projects Completed in This Course<br>

### Project 1: Exploratory Data Analysis<br>

**Dataset:** U.S. State Population and Gun Murder Data<br>

This project focused on exploring population and gun murder rates across the 50 U.S. states. I prepared the dataset, calculated murder rates per 100,000 residents, and compared different measures of location and variability.<br>

**Techniques Applied:**<br>

- Mean, median, and 10% trimmed mean<br>
- Population-weighted mean and median<br>
- Standard deviation<br>
- Interquartile range (IQR)<br>
- Median absolute deviation (MAD)<br>
- Boxplots and outlier identification<br>
- Histograms and kernel density estimation<br>

**Key Findings:**<br>

- The average state population was approximately 6,185,250.<br>
- The median state population was approximately 4,436,370.<br>
- The population-weighted murder rate mean was 3.01 per 100,000 residents.<br>
- The population-weighted murder rate median was 3.19 per 100,000 residents.<br>
- Louisiana was identified as the only high murder rate outlier using the 1.5-IQR rule.<br>
- The murder rate distribution showed positive skewness.<br>

**Learning Outcome:** I learned how robust statistical measurements and visualizations provide a better understanding of datasets containing extreme observations.<br>

[View Project 1 – Google Colab](https://colab.research.google.com/drive/1ZX5CFA6lps7po_oNxiylJ-9N4eiBEMJR)<br>

### Project 2: Data and Sampling Distributions<br>

**Dataset:** LendingClub Annual Income Dataset<br>

This project focused on estimating population characteristics and understanding sampling variability using bootstrap resampling. I selected a random sample of 20 annual income observations and generated 1,000 bootstrap sample means.<br>

**Techniques Applied:**<br>

- Random sampling<br>
- Bootstrap resampling with replacement<br>
- Sampling distribution estimation<br>
- Standard error calculation<br>
- 95% confidence interval estimation<br>
- Histogram and density visualization<br>
- QQ-plot analysis<br>

**Key Findings:**<br>

- Initial sample size: 20 observations.<br>
- Number of bootstrap resamples: 1,000.<br>
- Estimated standard error: $7,604.80.<br>
- Lower confidence interval limit: $59,195.48.<br>
- Upper confidence interval limit: $89,565.75.<br>

**Learning Outcome:** I developed a better understanding of statistical uncertainty and how bootstrap techniques can estimate the variability of population statistics using sample data.<br>

[View Project 2 – Google Colab](https://colab.research.google.com/drive/1W48uLEYvnaBjofK9Kz7LhczN0wPQXab3)<br>

### Project 3: Statistical Experiments and Significance Testing<br>

**Dataset:** Price A and Price B Conversion Data<br>

This project involved comparing conversion rates between two pricing groups using a two-sided permutation test. I formulated null and alternative hypotheses and performed repeated randomization to determine whether the observed conversion rate difference was statistically significant.<br>

**Techniques Applied:**<br>

- Null and alternative hypothesis formulation<br>
- A/B testing<br>
- Conversion rate calculation<br>
- Permutation testing<br>
- Two-sided p-value estimation<br>
- Statistical significance evaluation<br>
- Permutation distribution visualization<br>

**Key Findings:**<br>

- Total observations: 46,327.<br>
- Total conversions: 382.<br>
- Group A conversion rate: 0.8425%.<br>
- Group B conversion rate: 0.8057%.<br>
- Observed difference: 0.0368 percentage points.<br>
- Number of permutations: 3,000.<br>
- Two-sided p-value: 0.6760.<br>
- Significance level: 0.05.<br>
- Statistical decision: Failed to reject the null hypothesis.<br>

**Learning Outcome:** I learned that an observed difference between experimental groups does not necessarily indicate a statistically significant effect.<br>

[View Project 3 – Google Colab](https://colab.research.google.com/drive/1iQRQr7q5tsBofjx62x2JUbnktG7SbKDu)<br>

### Project 4: Regression and Prediction<br>

**Dataset:** King County Housing Dataset<br>

This project focused on predicting adjusted house sale prices using simple and multiple linear regression. I examined how housing characteristics such as living area, lot size, bedrooms, bathrooms, and building grade contribute to property valuation.<br>

**Techniques Applied:**<br>

- Data cleaning and feature selection<br>
- Simple linear regression<br>
- Multiple linear regression<br>
- Ordinary Least Squares (OLS)<br>
- Regression coefficient interpretation<br>
- Root Mean Squared Error (RMSE)<br>
- R-squared evaluation<br>
- Residual analysis<br>
- Heteroskedasticity assessment<br>
- Partial residual plots<br>

**Model Performance:**<br>

| Evaluation Metric | Simple Regression | Multiple Regression |
|---|---:|---:|
| RMSE | $277,047.49 | $261,220.20 |
| R-squared | 0.4832 | 0.5406 |

**Key Findings:**<br>

- The simple regression model estimated an increase of approximately $293.20 in adjusted sale price per additional square foot of living area.<br>
- The multiple regression model explained 54.06% of the observed price variation.<br>
- Adding additional predictors reduced RMSE by $15,827.29.<br>
- Residual diagnostics indicated nonconstant error variance.<br>

**Learning Outcome:** I learned how multiple predictors can improve regression fit and why diagnostic analysis is necessary before using a model for practical predictions.<br>

[View Project 4 – Google Colab](https://colab.research.google.com/drive/1gpyXDoZUF6trH1rrnEgIqOGQrkZlTSzw)<br>

### Project 5: Classification<br>

**Project Topic:** Loan Default Prediction<br>

This project involved predicting whether a loan would default or be paid off using classification algorithms. I compared Naive Bayes, Logistic Regression, and Weighted Logistic Regression to understand the impact of imbalanced data on model performance.<br>

**Techniques Applied:**<br>

- Data preprocessing<br>
- Missing-value handling<br>
- Categorical variable encoding<br>
- Naive Bayes classification<br>
- Logistic Regression<br>
- Class-weight balancing<br>
- Confusion matrix analysis<br>
- Precision and recall evaluation<br>
- ROC curve and AUC evaluation<br>

**Model Performance:**<br>

| Classification Model | Recall | Precision | AUC |
|---|---:|---:|---:|
| Naive Bayes | 0.0% | 0.0% | 0.529 |
| Logistic Regression | 0.0% | 0.0% | 0.491 |
| Weighted Logistic Regression | 50.1% | 17.5% | 0.495 |

**Key Findings:**<br>

- The original classification models failed to identify default cases at their selected classification thresholds.<br>
- Weighted Logistic Regression improved default recall to approximately 50.1%.<br>
- Increasing recall resulted in a trade-off with precision.<br>
- The AUC values indicated weak overall discrimination between default and non-default cases.<br>

**Learning Outcome:** I learned why accuracy alone is insufficient for imbalanced classification problems and how class weighting can help improve minority-class detection. I also learned that improved recall does not necessarily mean a model is ready for real-world deployment.<br>

[View Project 5 – Google Colab](https://colab.research.google.com/drive/13U3oO_zNiN8nDwvPmItKc9QLJ0Tdge7u)<br>

### Project 6: Statistical Machine Learning<br>

**Project Topic:** Loan Default Prediction Using Ensemble Learning<br>

This project extended my classification knowledge by implementing Random Forest and XGBoost models. I explored how ensemble learning combines multiple decision trees and how hyperparameter tuning can influence model complexity and generalization.<br>

**Techniques Applied:**<br>

- Missing-value imputation<br>
- Z-score standardization<br>
- One-hot encoding<br>
- Training and testing data splitting<br>
- Random Forest classification<br>
- XGBoost classification<br>
- Bagging and boosting<br>
- Grid search and cross-validation<br>
- Maximum tree depth tuning<br>
- Learning rate optimization<br>
- L2 regularization<br>
- Out-of-bag error estimation<br>
- Feature importance analysis<br>
- Learning curve visualization<br>

**Model Performance:**<br>

| Evaluation Metric | Random Forest | XGBoost |
|---|---:|---:|
| ROC-AUC | 0.4965 | 0.4858 |
| Default Recall | 0.71% | 4.96% |

**Key Findings:**<br>

- The Random Forest model achieved an out-of-bag accuracy of 80.93%.<br>
- The Random Forest out-of-bag error rate was 19.07%.<br>
- XGBoost achieved higher default recall than Random Forest.<br>
- Random Forest achieved a slightly higher ROC-AUC than XGBoost.<br>
- Borrower score, annual income, and payment-to-income ratio were important Random Forest predictors.<br>
- Both models demonstrated limited default detection and weak discriminatory performance.<br>

**Learning Outcome:** I learned how bagging and boosting differ, how hyperparameter tuning controls model complexity, and why ensemble models should be evaluated carefully before applying them to financial risk management.<br>

[View Project 6 – Google Colab](https://colab.research.google.com/drive/1UvI7bm_bbetZifnzPBDga3ANZZxkmRhM)<br>

### Project 7: Unsupervised Learning<br>

**Project Topic:** Customer Segmentation Using PCA and K-Means Clustering<br>

This project focused on identifying customer groups using unsupervised machine learning. I worked with a synthetic dataset containing 400 customer records and analyzed customer age, total spending, visit frequency, and average order value.<br>

**Techniques Applied:**<br>

- Synthetic dataset generation<br>
- Exploratory data analysis<br>
- Z-score standardization<br>
- Principal Component Analysis (PCA)<br>
- Eigenvalue analysis<br>
- Explained variance calculation<br>
- Scree plot visualization<br>
- Principal component loading interpretation<br>
- Elbow method<br>
- K-Means clustering<br>
- Customer segment profiling<br>
- Cluster scatter plot visualization<br>

**Key Findings:**<br>

- Total customer records: 400.<br>
- Number of original numerical features: 4.<br>
- Number of selected principal components: 2.<br>
- Cumulative explained variance: approximately 87.2%.<br>
- Selected number of clusters: 3.<br>

**Identified Customer Segments:**<br>

- Cluster 0: High-Value Mature Spenders<br>
- Cluster 1: Low-Engagement Budget Shoppers<br>
- Cluster 2: High-Frequency Young Loyal Customers<br>

**Learning Outcome:** I learned how dimensionality reduction and clustering can be combined to identify customer groups and translate statistical patterns into meaningful business insights. Since the dataset was synthetic, the findings demonstrate the methodology rather than validated behavior of actual customers.<br>

[View Project 7 – Google Colab](https://colab.research.google.com/drive/1GlNN8EVBsuedCXcfCpWbAKfl9RjgW7u6)<br>

## Technical Skills and Technologies<br>

### Programming Languages and Platforms<br>

- Python<br>
- Google Colab<br>
- Jupyter Notebook<br>
- GitHub<br>
- Google Drive<br>

### Python Libraries<br>

- Pandas<br>
- NumPy<br>
- Matplotlib<br>
- Seaborn<br>
- SciPy<br>
- Statsmodels<br>
- Scikit-learn<br>
- XGBoost<br>
- Wquantiles<br>

### Statistical and Machine Learning Skills<br>

- Exploratory data analysis<br>
- Descriptive statistics<br>
- Inferential statistics<br>
- Robust statistical measurements<br>
- Bootstrap resampling<br>
- Confidence interval estimation<br>
- Hypothesis testing<br>
- Permutation testing<br>
- Regression analysis<br>
- Classification algorithms<br>
- Imbalanced data handling<br>
- Ensemble learning<br>
- Hyperparameter optimization<br>
- Cross-validation<br>
- Model performance evaluation<br>
- Dimensionality reduction<br>
- Customer segmentation<br>
- Data visualization<br>
- Statistical interpretation<br>

## Project Highlights<br>

Among the seven projects, I found the regression, classification, and unsupervised learning assignments particularly valuable. The regression project demonstrated how additional housing characteristics could improve the explanatory performance of a predictive model. The classification project helped me understand the challenges of imbalanced datasets and the importance of evaluating recall alongside other metrics.<br>

The unsupervised learning project was especially interesting because it combined statistical preprocessing, dimensionality reduction, clustering, and business interpretation. Identifying three customer groups demonstrated how machine learning techniques can uncover patterns and support potential marketing strategies. These projects represent important milestones in my development as a data science and machine learning student.<br>

## Link to the Project Notebooks<br>

All seven completed Statistical Methods projects are organized in my Google Drive portfolio folder. The notebooks contain Python implementations, statistical calculations, visualizations, analytical explanations, project reflections, and results.<br>

**Complete Google Drive Portfolio:**<br>

[Link to Projects on Google Drive](https://drive.google.com/drive/folders/1LvMEt3IgVesRgG74IG_fr447cAeXyBT0?usp=sharing)<br>

## Conclusion<br>

Completing this Statistical Methods course has improved my understanding of how statistics and machine learning can be applied to practical problems. Each project contributed to my development by introducing new analytical techniques and strengthening my Python programming abilities. I gained experience in understanding datasets, estimating uncertainty, evaluating statistical evidence, building predictive models, and discovering patterns through unsupervised learning.<br>

One of my most important takeaways is that successful data analysis requires more than obtaining numerical results. It involves understanding the problem, preparing the data, selecting appropriate techniques, evaluating limitations, and communicating findings responsibly. I also learned that artificial intelligence can be a valuable educational resource when its suggestions are reviewed and verified independently.<br>

This portfolio represents my progress throughout the course and provides a strong foundation for my future academic and professional development. I look forward to applying these skills to more complex datasets and continuing to develop my knowledge of statistics, data science, and artificial intelligence.<br>

---

**Portfolio Created By:** Shilpa Mogulala<br>
**University:** Southwest Baptist University<br>
**Course:** Statistical Methods<br>
**Year:** 2026<br>
