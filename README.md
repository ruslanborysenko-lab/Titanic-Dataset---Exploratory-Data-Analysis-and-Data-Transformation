# Titanic Dataset - Exploratory Data Analysis and Data Transformation

## Project Overview

This project presents a comprehensive exploratory data analysis (EDA) of the famous Titanic passenger dataset, focusing on understanding survival patterns, demographic distributions, and data quality issues. The analysis includes extensive data cleaning, transformation, and feature engineering to prepare the dataset for potential machine learning applications.

## Dataset Description

The Titanic dataset contains information about 1,310 passengers aboard the RMS Titanic, with 14 original columns:

- **pclass**: Passenger class (1st, 2nd, 3rd)
- **survived**: Survival indicator (0 = No, 1 = Yes)
- **name**: Passenger name
- **sex**: Gender
- **age**: Age in years
- **sibsp**: Number of siblings/spouses aboard
- **parch**: Number of parents/children aboard
- **ticket**: Ticket number
- **fare**: Passenger fare
- **cabin**: Cabin number
- **embarked**: Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton)
- **boat**: Lifeboat number
- **body**: Body identification number
- **home.dest**: Home/destination

## Analysis Components

### 1. Initial Data Assessment
- Loaded and examined dataset structure
- Identified data types and basic statistics
- Assessed overall data quality

### 2. Missing Data Analysis

Significant missing values were identified:
- **age**: 264 missing values (20.2%)
- **cabin**: 1,015 missing values (77.5%)
- **boat**: 824 missing values (62.9%)
- **body**: 1,189 missing values (90.8%)
- **home.dest**: 565 missing values (43.1%)

### 3. Univariate Analysis

#### Survival Statistics
- **Survivors**: 500 passengers (38.2%)
- **Deaths**: 809 passengers (61.8%)

#### Age Distribution
- Most passengers were aged 20-30 years
- Notable concentration of children under 5 years old
- Average age: ~30 years

#### Passenger Class Distribution
- Class distribution varied with Class 3 having the most passengers
- Clear correlation between class and age (median ages: Class 1=39, Class 2=29, Class 3=24)

#### Lifeboat Analysis
- 27 lifeboats documented
- Capacity ranged from 10-40 passengers
- Average: ~20 passengers per boat

### 4. Data Transformation and Feature Engineering

#### Data Cleaning Steps:
1. Removed non-essential columns: name, ticket, fare, cabin, embarked, sibsp, parch, home.dest
2. Deleted completely empty row (index 1309)
3. Filled missing age values with median (28.0)
4. Standardized boat column with "Unknown" for missing values

#### New Features Created:
- **found_dead**: Binary indicator for recovered bodies (121 bodies)
- **missed**: Binary indicator for missing persons (688 individuals)

#### Final Dataset Structure:
- **Records**: 1,309 passengers
- **Features**: 7 columns (pclass, survived, sex, age, boat, found_dead, missed)

### 5. Multivariate Analysis

Key relationships explored:
- Passenger class vs. age
- Survival outcomes distribution
- Visual representations through bar charts, pie charts, and histograms

## Key Findings

1. **Survival Rate**: 38.2% overall survival rate
2. **Casualty Breakdown**:
   - Missing: 688 passengers (52.5%)
   - Bodies found: 121 (9.2%)
   - Survivors: 500 (38.2%)
3. **Demographic Insights**:
   - Younger passengers were more common in lower classes
   - Wealthier passengers (Class 1) were older on average
   - Most passengers traveled with family members
4. **Data Quality**: Significant missing data highlights incomplete historical documentation

## Skills Demonstrated

- **Python Programming**: Data manipulation and analysis
- **pandas**: Data cleaning, filtering, groupby operations, missing value handling
- **matplotlib**: Data visualization (histograms, bar charts, pie charts)
- **Jupyter Notebook**: Interactive data analysis
- **Statistical Analysis**: Descriptive statistics, distributions
- **Feature Engineering**: Creating meaningful derived features
- **Data Quality Assessment**: Identifying and handling data issues

## Installation

### Requirements

```bash
pip install -r requirements.txt
```

### Dependencies

- pandas
- matplotlib
- jupyter
- notebook

## Usage

1. Clone this repository
2. Install dependencies: `pip install -r requirements.txt`
3. Open Jupyter Notebook: `jupyter notebook`
4. Run `26__zadanie_domowe__modul_4_2__v2.ipynb`

## Project Structure

```
Titanic/
│
├── 26__titanic.csv                          # Dataset (106 KB)
├── 26__zadanie_domowe__modul_4_2__v2.ipynb # Analysis notebook
├── requirements.txt                         # Python dependencies
├── .gitignore                              # Git ignore rules
└── README.md                               # This file
```

## Future Improvements

Potential next steps for this project:
- Build predictive models for survival prediction
- Perform deeper feature engineering
- Conduct statistical hypothesis testing
- Compare different machine learning algorithms
- Create interactive visualizations

## Author

Educational project completed as part of data science training program.

## License

This project is available for educational purposes.

## Acknowledgments

- Dataset source: Titanic passenger records
- Educational context: Data Science Module 4
