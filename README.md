# Titanic Survival Prediction Project

## Project Overview

This project aims to predict the survival of passengers on the RMS Titanic using various machine learning models. The dataset contains comprehensive information about each passenger, allowing for an in-depth analysis of factors influencing survival rates during the tragic event.

## Dataset Description

The Titanic dataset is a classic in machine learning, providing details for 891 passengers aboard the Titanic. Key features include:

*   **`PassengerId`**: Unique identifier for each passenger (dropped after initial use).
*   **`Survived`**: The target variable (0 = No, 1 = Yes). Our goal is to predict this.
*   **`Pclass`**: Passenger Class (1 = 1st, 2 = 2nd, 3 = 3rd). A proxy for socio-economic status.
*   **`Name`**: Passenger's name, used to extract `Title`.
*   **`Sex`**: Male or Female. A highly influential feature for survival.
*   **`Age`**: Age in years. Missing values were imputed, and then categorized into `AgeBand`.
*   **`SibSp`**: Number of siblings/spouses aboard.
*   **`Parch`**: Number of parents/children aboard.
*   **`Ticket`**: Ticket number (dropped due to low predictive power).
*   **`Fare`**: Passenger fare, categorized into `FareBand`.
*   **`Cabin`**: Cabin number. Many missing values, transformed into `Has_Cabin` (1 if cabin info available, 0 otherwise).
*   **`Embarked`**: Port of Embarkation (C = Cherbourg, Q = Queenstown, S = Southampton). Missing values were filled with the most frequent port.

### Engineered Features:

To enhance model performance and capture more complex relationships, the following features were engineered:

*   **`Has_Cabin`**: Binary feature indicating if a passenger had cabin information.
*   **`Title`**: Extracted from `Name` (e.g., Mr., Miss, Mrs., Master). Rare titles were grouped, and common variations normalized.
*   **`FamilySize`**: Calculated as `SibSp + Parch + 1` (including the passenger themselves).
*   **`IsAlone`**: Binary feature indicating if a passenger was traveling alone (`FamilySize == 1`).
*   **`AgeBand`**: Categorical feature created by binning `Age` into groups (e.g., 0-16, 17-32).
*   **`FareBand`**: Categorical feature created by quantiling `Fare` into groups.

## Methodology

1.  **Data Loading and Initial Inspection**: The `Titanic-Dataset.csv` was loaded using pandas, and its structure, missing values, and basic statistics were examined.
2.  **Exploratory Data Analysis (EDA)**: Visualizations (count plots, histograms) were used to understand the distribution of `Survived`, `Sex`, `Pclass`, and `Fare` and their relationships with survival.
3.  **Data Preprocessing**: 
    *   Missing `Embarked` values were filled with the mode.
    *   `Cabin` was converted to `Has_Cabin` and the original `Cabin` column dropped.
    *   `Title` was extracted from `Name`, simplified, and then one-hot encoded.
    *   `FamilySize` and `IsAlone` were created from `SibSp` and `Parch`.
    *   `Age` was binned into `AgeBand` and missing `AgeBand` values filled with the median.
    *   `Fare` was binned into `FareBand`.
    *   Irrelevant columns (`PassengerId`, `Ticket`, `Name`, original `Age`) were dropped.
    *   Categorical features (`Sex`, `Embarked`, `Title`) were one-hot encoded.
4.  **Data Splitting**: The dataset was split into training (80%) and testing (20%) sets using `train_test_split` with stratification to maintain the proportion of survivors.
5.  **Feature Scaling**: Numerical features were scaled using `StandardScaler` to ensure all features contribute equally to model training.
6.  **Model Training**: Three classification models were trained and evaluated:
    *   **Logistic Regression**: A linear model to establish a baseline.
    *   **Decision Tree Classifier**: A tree-based model to capture non-linear relationships.
    *   **Random Forest Classifier**: An ensemble method for improved robustness and accuracy.
7.  **Model Evaluation**: Accuracy scores were used to evaluate the performance of each model on the test set.
8.  **Feature Importance Analysis**: The `feature_importances_` attribute of the Random Forest model was used to identify the most influential features for survival prediction.

## Model Performance

After training and evaluating the models, here are their accuracies on the test set:

*   **Logistic Regression:** **83.80%**
*   **Random Forest:** **81.56%**
*   **Decision Tree:** **79.33%**

In this particular setup, the **Logistic Regression** model showed the highest accuracy.

## Business Insights and Improvement Opportunities

Based on our analysis, particularly from feature importance and initial EDA, here are key insights and potential actions if we were managing safety and emergency response:

1.  **Gender is a Dominant Survival Factor:** Females had a significantly higher survival rate (74.2%) compared to males (18.9%).
    *   **Insight:** Emergency response plans should explicitly prioritize and create efficient pathways for vulnerable groups, particularly women and children, during evacuations.

2.  **Passenger Class Strongly Affected Survival:** 1st class passengers had a much higher survival rate (63.0%) than 3rd class (24.2%).
    *   **Insight:** Modern safety protocols must ensure equitable access to safety resources and evacuation routes for all passengers, regardless of ticket class or location on the vessel. Drills and signage should be universally understood and accessible.

3.  **Cabin Access Correlation:** Passengers with cabin information (`Has_Cabin`) generally showed better survival rates.
    *   **Insight:** Safety designs should consider even distribution of safety features (like life raft stations) across all passenger areas, rather than concentrating them in premium sections.

4.  **Family Size Influenced Survival Chances:** `FamilySize` and `IsAlone` were important features, suggesting that extreme family sizes (very large or completely alone) had different survival probabilities.
    *   **Insight:** Emergency procedures could benefit from designated assembly points or assistance for families, and clear instructions for single travelers to prevent confusion and ensure coordinated evacuation.

5.  **Social Titles Were Useful Predictors:** The `Title` feature, representing social roles, indirectly indicated age, gender, and status, and was highly predictive.
    *   **Insight:** Recognizing diverse passenger demographics (e.g., elderly, passengers with disabilities, children) and training crew specifically for assisting these groups would be critical for improved outcomes in modern contexts.

6.  **Fare Was Linked to Survival:** Higher fares generally correlated with higher survival rates, often due to its link with `Pclass` and `Cabin`.
    *   **Insight:** Regulations should ensure minimum safety standards and access are uniform and not dependent on the price of a ticket, decoupling safety from cost.

7.  **Age Bands' Impact:** While less dominant, `AgeBand` indicated that certain age groups had different survival probabilities.
    *   **Insight:** Emergency training should account for age-specific needs, such as assisting young children or elderly passengers, who may require more time or direct help during an evacuation.

8.  **Embarked Port's Minor Role:** The port of embarkation showed a minor influence on survival, possibly due to demographic differences among boarding locations.
    *   **Insight:** Standardization of safety briefings and procedures across all embarkation points is valuable to ensure consistent passenger preparedness.

These insights, while derived from a historical event, offer valuable lessons for designing and implementing effective safety protocols and emergency responses in any context involving human safety.
