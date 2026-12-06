# Tech Workforce Analytics

## Developer Salary Analysis and Machine Learning

An analysis of the Stack Overflow Developer Survey 2024, exploring developer salaries, professional experience, education, employment types, and remote work patterns.

This project uses data analysis and machine learning to explore two main questions:

- Can developers be grouped into different income categories based on their professional and work-related information?
- How accurately can annual developer salaries be predicted using features such as experience, education, country, and employment type?

## Dataset

The project uses the **Stack Overflow Developer Survey 2024**.

| Dataset information | Details |
|---|---:|
| Developer responses | 65,437 |
| Original columns | 114 |
| Data source | Stack Overflow Developer Survey 2024 |

The original dataset contains information about developers' backgrounds, education, employment, programming experience, remote work preferences, and annual compensation.

The analysis focuses on the features most relevant to understanding developer income.

**Dataset source:** [Stack Overflow Developer Survey](https://survey.stackoverflow.co/)

## Project Workflow

### 1. Data Cleaning and Preprocessing

The original dataset contained missing values, different data formats, and salary values that required further processing.

The following steps were carried out:

- Selected relevant columns, including salary, age, country, education, employment, and professional coding experience.
- Checked missing values and handled them according to the selected features.
- Converted experience categories such as "Less than 1 year" and "More than 50 years" into numerical values.
- Replaced missing values in selected categorical columns with an "Unknown" category.
- Filtered out invalid or unrealistic salary records.
- Identified and removed salary outliers using the Interquartile Range (IQR) method.
- Prepared numerical and categorical features for machine learning.

### 2. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was used to understand the dataset and identify patterns in developer compensation.

Several visualisations were created using Matplotlib and Seaborn, including:

- Age and programming experience distributions.
- The relationship between professional coding experience and total work experience.
- Salary patterns across different experience levels.
- Developer distribution by country.
- Education levels and employment types.
- Remote work preferences across different groups.
- Salary outlier analysis using box plots.
- Relationships between numerical features using scatter plots and pair plots.

These visualisations helped explore how professional experience, education, location, and employment conditions relate to developer salaries.

### 3. K-Means Clustering

K-Means clustering was used to divide developers into two groups.

The clustering process used the following features:

- Annual compensation
- Years of professional coding experience
- Total work experience
- Remote work preference

Before clustering, numerical features were standardised using `StandardScaler`.

The resulting clusters were compared using their average annual compensation:

- **High-Income:** The cluster with the higher average salary.
- **Low-Income:** The cluster with the lower average salary.

This provided two income-group labels for the following classification experiments.

### 4. Classification Models

Several classification algorithms were trained and compared to predict the income groups.

The models included:

- Logistic Regression
- Decision Tree with Gini Index
- Decision Tree with Entropy
- K-Nearest Neighbours (KNN)
- AdaBoost
- Bagging with KNN

Categorical features such as education level, country, and employment type were encoded using Label Encoding.

The dataset was divided into training and testing sets, and model performance was compared using classification metrics.

### 5. Salary Prediction with Linear Regression

A separate regression task was carried out to predict annual developer compensation.

The target variable was `ConvertedCompYearly`.

The model used features including:

- Professional coding experience
- Total work experience
- Education level
- Country
- Employment type
- Remote work preference

Two feature-scaling approaches were explored:

- StandardScaler
- MinMaxScaler

Linear Regression was evaluated using Mean Squared Error (MSE) and the R² score.

### 6. Hyperparameter Tuning and Model Evaluation

`GridSearchCV` was used to explore different parameter combinations and improve model performance.

The tuning experiments included:

- Decision Tree: testing different maximum tree depths.
- KNN: testing different numbers of neighbours and weighting methods.

The best parameters reported were:

| Model | Best parameters |
|---|---|
| Decision Tree | `max_depth = 8` |
| KNN | `n_neighbors = 20`, `weights = distance` |

Classification models were evaluated using accuracy, precision, recall, F1-score, and confusion matrices.

The regression model was evaluated using MSE and R².

## Results

### Classification Performance

The following table summarises the main test results reported in the project:

| Model | Test Accuracy |
|---|---:|
| Decision Tree (Gini) | **77.76%** |
| Bagging with KNN | 77.71% |
| Decision Tree (Entropy) | 77.47% |
| KNN | 76.87% |
| AdaBoost with Decision Tree | 76.90% |
| Logistic Regression | 72.89% |

The Decision Tree using the Gini Index achieved the highest reported classification accuracy.

Bagging with KNN also produced competitive results, while Logistic Regression achieved a lower accuracy than the tree-based models.

### Regression Performance

| Metric | Result |
|---|---:|
| R² Score | 0.2403 |
| Mean Squared Error | 1954.29 |

The Linear Regression model explained approximately **24.03% of the variation** in the salary data.

This indicates that the model provided a useful baseline, but its ability to predict individual salaries was limited.

### Key Findings

- Professional coding experience and education level showed important relationships with developer compensation.
- Country and employment type were also relevant features in the salary analysis.
- Decision Tree with Gini produced the best classification accuracy among the reported models.
- Bagging improved the KNN result compared with the standalone KNN model.
- AdaBoost achieved 95.8% training accuracy but 76.9% test accuracy, indicating a possible overfitting issue.
- Linear Regression had limited predictive performance, suggesting that salary patterns may require more advanced models or additional features.

## Tools and Technologies

| Area | Tools and Libraries |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualisation | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Clustering | K-Means |
| Classification | Logistic Regression, Decision Tree, KNN |
| Ensemble Learning | AdaBoost, Bagging |
| Regression | Linear Regression |
| Data Preprocessing | Label Encoding, StandardScaler, MinMaxScaler |
| Model Optimisation | GridSearchCV |
| Model Evaluation | Accuracy, Precision, Recall, F1-score, Confusion Matrix, MSE, R² |
| Development Environment | Jupyter Notebook |

## Project Structure

```text
tech-workforce-analytics/
│
├── fo-ai-project (3).ipynb
│
└── README.md
```

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/tech-workforce-analytics.git
```

2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Download the Stack Overflow Developer Survey 2024 dataset from the official survey website.

4. Place the dataset CSV file in the appropriate location and update the file path in the notebook if needed.

5. Open the notebook using Jupyter Notebook or JupyterLab and run the cells.

**Note:** The dataset is not included in this repository. You need to download it separately before running the notebook.

## Limitations

- The income groups were created using K-Means clustering, with annual compensation included as one of the clustering features. The classification models therefore predict these cluster-derived labels rather than independently defined income categories.
- The classification results depend on the selected features and preprocessing steps.
- The Linear Regression model explained only 24.03% of salary variation.
- The difference between AdaBoost training and testing accuracy suggests that the model may not generalise equally well to unseen data.

## What I Learned

Through this project, I gained practical experience in:

- Working with a large real-world survey dataset.
- Cleaning and preparing data for analysis.
- Exploring data using statistical summaries and visualisations.
- Applying unsupervised learning with K-Means.
- Building and comparing different classification models.
- Using ensemble methods such as AdaBoost and Bagging.
- Predicting numerical values with Linear Regression.
- Improving models through hyperparameter tuning.
- Evaluating model performance and understanding its limitations.

---

**Author:** Abtin Ghorbani

**Project:** Tech Workforce Analytics

**Focus Areas:** Data Analysis | Machine Learning | Developer Salary Analysis | Predictive Modelling
