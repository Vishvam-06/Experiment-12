# Experiment-12
## Aim
The objective of this experiment is to perform exploratory data analysis (EDA) specifically on categorical variables using the Python.

## Theory
### Categorical Data
Categorical data represents characteristics or qualitative attributes. Unlike numerical data, it cannot be measured on a continuous scale but can be grouped into distinct categories.

### Key Methodologies Used:
Frequency Counting (value_counts): Used to determine how many observations fall into each category.

Normalized Distribution: By setting normalize=True, the frequency is converted into a proportion or percentage of the total dataset.

Cross-Tabulation (pd.crosstab): A powerful tool to compute a simple cross-tabulation of two or more factors, showing the frequency distribution of variables.

Filtering and Sorting: Selecting subsets of data based on category labels (e.g., filtering only "Electronics" orders) and organizing the DataFrame by category names.

## Implementation Summary
### Dataset 1: Student Academic Records
An analysis was conducted on a student dataset containing 60 entries with columns for Gender, Department, and Grade.

Grade Distribution: Grade 'B' was the most frequent (40%), followed by 'A' (36.67%).

Departmental Performance: The CSE department showed the highest academic performance, with 65% of its students achieving an 'A' grade.

Gender Analysis: A cross-tabulation revealed that 14 females achieved an 'A' grade compared to 8 males.

### Dataset 2: E-commerce Order Data
A secondary analysis was performed on a simulated order dataset.

Payment Trends: The analysis showed a strict 1:1 correlation between Category and Payment Method in this sample: Electronics orders used UPI, Clothing used Card, and Grocery used Cash.

Category Split: Electronics made up 40% of total orders, while Clothing and Grocery each accounted for 30%.

## Conclusion
The experiment successfully demonstrates that categorical analysis is vital for identifying patterns and relationships in qualitative data.
