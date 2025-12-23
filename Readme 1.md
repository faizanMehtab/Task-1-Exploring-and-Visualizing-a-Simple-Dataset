# Task 1: Iris Dataset Exploratory Data Analysis (EDA)

## Objective
Perform exploratory data analysis (EDA) on the Iris dataset to understand the distribution and relationships of its features.

## Dataset
The Iris dataset contains 150 samples of iris flowers with the following features:

- `sepal_length` (cm)
- `sepal_width` (cm)
- `petal_length` (cm)
- `petal_width` (cm)
- `species` (Iris-setosa, Iris-versicolor, Iris-virginica)

## Approach
1. **Data Loading**  
   Load the Iris dataset using Seaborn's `load_dataset` function.

2. **Initial Inspection**  
   - Display first few rows using `head()`.
   - Check dataset shape and column names.
   - Summarize statistics using `describe()`.

3. **Data Visualization**  
   - Scatter plot of `sepal_length` vs `sepal_width` colored by `species`.
   - Histogram of `petal_length` with KDE.
   - Box plot of `sepal_length` grouped by `species`.

## Key Observations
- Iris species show distinct patterns in sepal and petal dimensions.
- Petal lengths have a clear separation between species, useful for classification.
- Sepal dimensions overlap more, but still show species-specific trends.

## Tools Used
- Python (`pandas`, `matplotlib`, `seaborn`)
- Jupyter Notebook for interactive analysis

## Conclusion
This analysis helps visualize the relationships between features of different Iris species and provides insights for further modeling or classification tasks.
