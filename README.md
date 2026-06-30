# Titanic Exploratory Data Analysis (EDA)

# Project Overview

This project is an Exploratory Data Analysis (EDA) of the famous Titanic dataset using Python and Jupyter Notebook. The main goal of this project is to explore the dataset, clean the missing values, and identify the factors that influenced passenger survival through statistical analysis and visualizations.

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure


titanic-eda/
│
├── data/
│   ├── titanic.csv
│   └── titanic_cleaned.csv
│
├── notebook/
│   └── eda_titanic.ipynb
│
├── README.md
└── requirements.txt


# What I Did

In this project, I performed the following tasks:

- Loaded the Titanic dataset into a Jupyter Notebook.
- Explored the dataset using functions like `head()`, `info()`, and `describe()`.
- Identified missing values in the dataset.
- Filled missing values in the Age column using the median.
- Filled missing values in the Embarked column using the mode.
- Removed the Cabin column because it contained too many missing values.
- Created different visualizations to understand passenger survival patterns.
- Summarized the key observations from the analysis.

# Key Findings

From the analysis, I found that:

- Around 38% of the passengers survived.
- Female passengers had a much higher survival rate than male passengers.
- First-class passengers were more likely to survive than passengers in second and third class.
- Most passengers were between 20 and 40 years of age.
- Passenger class and ticket fare appeared to have a noticeable impact on survival.

# Future Improvements

If I continue working on this project, I would like to:

- Perform more detailed feature analysis.
- Create additional visualizations for deeper insights.
- Build machine learning models to predict passenger survival.
- Compare the performance of different classification algorithms.

# Conclusion

This project helped me understand the complete process of Exploratory Data Analysis, including data loading, data cleaning, visualization, and interpretation of results. It also improved my practical skills in using Python, Pandas, Matplotlib, Seaborn, and Jupyter Notebook for real-world data analysis.