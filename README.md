# Titanic Dataset

A comprehensive dataset and analysis repository for the Titanic passenger ship disaster. This dataset contains information about passengers aboard the RMS Titanic and is commonly used for machine learning classification tasks.

## 📋 Overview

The Titanic dataset includes passenger demographic information and survival outcomes from the 1912 maritime disaster. It serves as an excellent resource for exploratory data analysis, data visualization, and predictive modeling.

## 📊 Dataset Contents

### Files
- `titanic.csv` - Main dataset file containing passenger records
- `data_dictionary.md` - Detailed description of all columns and their meanings

### Key Statistics
- **Total Records**: ~900 passengers
- **Features**: 12 columns including passenger demographics and voyage details
- **Target Variable**: Survival (binary: 0 = Did not survive, 1 = Survived)

### Columns Description

| Column | Type | Description |
|--------|------|-------------|
| `PassengerId` | Integer | Unique passenger identifier |
| `Survived` | Binary | Survival status (0 = No, 1 = Yes) |
| `Pclass` | Integer | Ticket class (1, 2, or 3) |
| `Name` | String | Passenger's name |
| `Sex` | String | Gender (male/female) |
| `Age` | Float | Age in years |
| `SibSp` | Integer | Number of siblings/spouses aboard |
| `Parch` | Integer | Number of parents/children aboard |
| `Ticket` | String | Ticket number |
| `Fare` | Float | Ticket price paid (in £) |
| `Cabin` | String | Cabin number |
| `Embarked` | String | Port of embarkation (C, Q, S) |

## 🔍 Data Quality

- **Missing Values**: Age (~20%), Cabin (~78%), Embarked (~0.2%)
- **Duplicates**: None
- **Data Types**: Mixed (integers, floats, strings)

## 📈 Common Use Cases

1. **Binary Classification**: Predict passenger survival
2. **Exploratory Data Analysis**: Understand factors influencing survival
3. **Feature Engineering**: Create new features from existing data
4. **Data Visualization**: Explore relationships between variables

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- pandas
- numpy
- matplotlib (for visualization)
- scikit-learn (for machine learning)

### Installation

```bash
pip install pandas numpy matplotlib scikit-learn
```

### Basic Usage

```python
import pandas as pd

# Load the dataset
df = pd.read_csv('titanic.csv')

# Display basic info
print(df.head())
print(df.info())
print(df.describe())
```

## 💡 Example Analysis

### Survival Rate by Gender
```python
df.groupby('Sex')['Survived'].mean()
```

### Survival Rate by Passenger Class
```python
df.groupby('Pclass')['Survived'].mean()
```

## 📚 Resources & References

- [Kaggle Titanic Dataset](https://www.kaggle.com/c/titanic)
- [Historical Information](https://en.wikipedia.org/wiki/Titanic)
- Machine Learning Tutorials using this dataset

## 📄 License

This dataset is provided for educational and research purposes. Please check the original source for specific licensing information.

## ✉️ Contact

For questions or suggestions, please open an issue in this repository.

---

**Last Updated**: 2026-05-21
