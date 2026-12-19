# Student-Academic-Performance-Analysis
Student academic performance analysis using Python, Pandas and Matplotlib.


# Student Academic Performance Analysis

## Project Overview
This project focuses on analysing student academic performance using Python. The objective is to explore academic factors, identify performance patterns, and generate meaningful insights from student data.

## Tools & Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset Description
The dataset contains student-related information, including:
- Student ID
- Gender and Age
- Study Hours Per Day
- Attendance Percentage
- Assignment Scores
- Internal Marks
- Previous Semester Scores
- Participation Level
- Final Exam Scores

## Project Workflow

### 1. Data Loading and Exploration
- Imported the dataset using Pandas.
- Examined the dataset structure, dimensions, column names and data types.
- Generated descriptive statistics.

### 2. Data Cleaning
- Identified missing values using `isnull().sum()`.
- Identified 39 missing values across six columns.
- Checked duplicate records using `duplicated().sum()`.
- No duplicate records were found.
- Used histograms and count plots to examine variable distributions.
- Applied mean imputation to numerical columns and mode imputation to the categorical column.
- Verified that missing values were handled after imputation.

### 3. Exploratory Data Analysis
- Examined numerical distributions using histograms.
- Analysed relationships between academic factors and final exam scores using Pearson correlation.
- Used scatter plots to visualise numerical relationships.
- Compared average final exam scores across participation levels.

### 4. Student Performance Analysis
- Created grade categories using conditional statements.
- Analysed grade distribution.
- Identified the top five and bottom five performers.
- Examined overall final exam score statistics.

## Key Findings
- Assignment scores had the strongest positive correlation with final exam scores (0.510).
- Internal marks and previous semester scores showed moderate positive correlations.
- Study hours showed a positive correlation (0.332).
- Attendance percentage showed a very weak positive correlation (0.094).
- Grade C represented more than 100 students.
- Average final exam scores were relatively similar across participation levels.

## Conclusion
The analysis helped identify patterns in student academic performance and explore the relationships between different academic factors and final examination scores. It also demonstrated practical applications of Python for data cleaning, exploratory data analysis and visualisation.

## Project Files
- `student_academic_performance_cleaned.csv` – Cleaned dataset.
- `.ipynb` – Google Colab notebook containing the analysis and visualisations.

## Skills Demonstrated
- Data Cleaning
- Missing Value Imputation
- Exploratory Data Analysis (EDA)
- Descriptive Statistics
- Correlation Analysis
- Data Visualisation
- Python Programming
