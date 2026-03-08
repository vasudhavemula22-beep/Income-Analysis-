
Income Analysis Project
 Project Overview:

This project performs Exploratory Data Analysis (EDA) on a census income dataset (income_evaluation.csv). The script loads the data, analyzes demographic distributions, visualizes key features using matplotlib, and performs basic data cleaning operations such as duplicate removal.

The goal is to understand the distribution of income levels and their relationship with various demographic factors like education, age, gender, and marital status.

 Dataset:

The analysis uses the Income Evaluation dataset (kaggle).

Source File: income_evaluation.csv

Key Attributes: Age, Workclass, Education, Marital Status, Occupation, Relationship, Race, Sex, Capital Gain/Loss, Hours per week, Native Country, and Income.

 Technologies Used:

Python 3.x

Pandas: For data manipulation, ingestion, and cleaning.

Matplotlib: For data visualization (Bar charts and Pie charts).


 Features & Analysis:

The script performs the following operations:

Data Inspection:

Loads the dataset.

Calculates dataset dimensions (Shape/Row count).

Identifies the oldest and youngest individuals in the dataset.

Univariate Analysis & Visualization:

Income Level: Bar chart distribution of income classes (<=50K vs >50K).

Education: Bar chart distribution of education levels.

Gender: Pie chart distribution of sex.

Marital Status: Pie chart distribution.

Data Cleaning:

Column re-indexing/selection.

Checking for null values (NaN).

Identifying and removing duplicate rows.


 How to Run
1. Prerequisites
Ensure you have Python installed along with the required libraries:
pip install pandas matplotlib

3. Setup
Download the income_evaluation.csv dataset.
Open the script file.

'Important: Update the file path in the code to match the location of your dataset:'

# Change this line in the code
data = pd.read_csv(r"YOUR_PATH/income_evaluation.csv")

3. Execution

Run the script in your Python environment (Jupyter Notebook, Spyder, VS Code, etc.). The script will output statistical summaries in the console and generate pop-up windows for the visualizations.

 Visualizations Included:

Income Level Counts: A bar graph showing the imbalance/balance between income groups.

Education Level Counts: A frequency plot of education backgrounds.

Demographic Composition: Pie charts representing the breakdown of Gender and Marital Status.

 Data Cleaning Results

The script includes a specific step to handle data integrity:

Duplicate Handling:  calculates the sum of duplicated rows and removes them to ensure the analysis is based on unique records.
