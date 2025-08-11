Titanic Dataset – Exploratory Data Analysis (EDA)
📌 Project Overview
This project performs an in-depth Exploratory Data Analysis (EDA) on the Titanic dataset to uncover key insights, patterns, and relationships that influenced passenger survival.
The analysis includes data cleaning, visualization, and summary findings, along with a PDF report containing charts and detailed observations.

📂 Dataset
File Used: train.csv

Source: Kaggle Titanic Dataset

Columns:

PassengerId – Unique ID for each passenger
Survived – Survival status (0 = No, 1 = Yes)
Pclass – Passenger class (1st, 2nd, 3rd)
Name, Sex, Age
SibSp – Siblings/Spouses aboard
Parch – Parents/Children aboard
Ticket, Fare
Cabin, Embarked (Port of Embarkation)

📊 Steps Performed
1️⃣ Data Inspection

Used .info(), .describe() to understand data structure and statistics
Checked missing values
Identified data types and outliers

2️⃣ Data Visualization

Pairplot to see overall variable relationships
Heatmap for correlation analysis
Histograms for Age, Fare, and other numeric distributions
Boxplots to check survival rate variations across features
Barplots for categorical survival patterns (Gender, Class, Embarkation)
Scatterplots for age vs fare survival trends

3️⃣ Key Observations

Gender: Females had significantly higher survival rates than males
Class: 1st class passengers survived more than 2nd or 3rd class
Age: Younger passengers had better survival odds
Fare: Higher fare passengers had slightly better chances of survival
Embarked: Passengers from 'C' port survived at higher rates

📁 Project Files

train.csv – Titanic dataset
Summary and Observation Report.pdf – Detailed PDF report with summary & findings
Task5.py – Python script for EDA (if applicable)

🚀 Tools Used

Python 3.x
Pandas – Data manipulation
Matplotlib & Seaborn – Visualization
Google Colab / Jupyter Notebook / VS Code – Development

📜 How to Run

pip install pandas matplotlib seaborn
python Task5.py
Or open the Jupyter Notebook version if provided.

📌 Conclusion
The analysis confirms that social status, gender, and age played major roles in Titanic survival. The EDA provides a strong foundation for building predictive models in the future.
