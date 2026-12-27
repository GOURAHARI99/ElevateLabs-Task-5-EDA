# Titanic Dataset -- Exploratory Data Analysis (EDA)

## Project Overview

This project explores the Titanic passenger dataset using Python. The
aim is to understand the structure of the data, identify patterns, and
examine how passenger details such as age, gender, passenger class, and
ticket fare relate to survival.

Exploratory Data Analysis (EDA) helps us understand a dataset through
summaries, visualizations, and comparisons before carrying out more
advanced analysis.

## Objectives

-   Understand the Titanic dataset and its features.
-   Identify and handle missing values.
-   Check for duplicate records and review data types.
-   Explore passenger characteristics and survival patterns.
-   Use visualizations to identify trends and relationships between
    variables.

## Dataset Description

The dataset contains passenger information, including:

  Column        Description
  ------------- ---------------------------------------
  PassengerId   Unique ID assigned to each passenger
  Pclass        Passenger class (1st, 2nd, or 3rd)
  Name          Passenger's name
  Sex           Passenger's gender
  Age           Passenger's age
  SibSp         Number of siblings and spouses aboard
  Parch         Number of parents and children aboard
  Ticket        Ticket number
  Fare          Ticket fare
  Cabin         Cabin number
  Embarked      Port where the passenger boarded
  Survived      Survival status (0 = No, 1 = Yes)

## Tools and Libraries

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Google Colab

## Data Cleaning

The following preprocessing steps were carried out:

1.  Checked the dataset for missing values.
2.  Filled missing age values with the median.
3.  Filled missing embarkation values with the mode.
4.  Created a cabin-availability indicator.
5.  Dropped the `Cabin` column because it contained many missing values.
6.  Checked for and removed duplicate records.
7.  Reviewed and updated data types where needed.

## Exploratory Data Analysis

The project includes the following visualizations:

1.  **Survival distribution -- Count Plot:** Compares the number of
    passengers who survived with those who did not.
2.  **Age distribution -- Histogram:** Shows how passenger ages are
    distributed.
3.  **Age outlier detection -- Boxplot:** Highlights unusually low or
    high age values.
4.  **Gender-wise survival -- Bar Plot:** Compares survival patterns
    across genders.
5.  **Passenger-class survival -- Bar Plot:** Compares survival patterns
    across passenger classes.
6.  **Age vs. Fare -- Scatter Plot:** Examines how age and ticket fare
    vary together.
7.  **Correlation analysis -- Heatmap:** Displays correlations between
    numerical variables.
8.  **Multiple-variable analysis -- Pairplot:** Shows pairwise
    relationships among selected variables.

## Key Observations

The analysis was used to examine the following patterns:

-   The dataset includes both survivors and non-survivors.
-   Passenger ages cover different age groups.
-   Survival patterns vary between male and female passengers.
-   Survival patterns also differ across passenger classes.
-   Ticket fares show a wide range of values.
-   Correlation analysis provides a way to examine relationships among
    numerical variables.

These are exploratory observations; the visualizations and dataset
should be consulted for the exact values and comparisons.

## How to Run

1.  Open the project notebook in **Google Colab**.
2.  Upload the Titanic dataset if it is not already available in the
    notebook environment.
3.  Update the dataset file path in the notebook, if required.
4.  Run the notebook cells in order, starting from the imports and data
    loading steps.
5.  Review the cleaning output, statistical summaries, and
    visualizations.

## Project Outcome

This project provides practical experience in loading and cleaning data,
handling missing values, exploring variables, creating visualizations,
and interpreting patterns in a real-world dataset.

## Conclusion

The Titanic dataset was explored using Python libraries such as Pandas,
NumPy, Matplotlib, and Seaborn. Data cleaning and visual analysis helped
us understand passenger information and examine how different factors
relate to survival. The project demonstrates the importance of EDA in
understanding data and preparing it for further analysis.

------------------------------------------------------------------------

**Project:** Exploratory Data Analysis (EDA) on the Titanic Dataset\
**Platform:** Google Colab\
**Language:** Python
