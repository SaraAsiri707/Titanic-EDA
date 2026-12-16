# Titanic-EDA
Exploratory Data Analysis of the Titanic dataset using Python, Pandas, and Matplotlib.
## 1. Understanding the Data

I used Pandas to read and explore the dataset.

- Number of passengers: 891
- Number of rows: 891
- Number of columns: 12
- Duplicate rows: 0

I used `df.info()` to check the data types and `df.describe()` to view basic statistics.

## 2. Finding and Handling Missing Values

Before cleaning, the missing values were:

| Column | Missing Values | Percentage |
| Age | 177 | 19.87% |
| Cabin | 687 | 77.10% |
| Embarked | 2 | 0.22% |

### How I handled them

- **Age:** I calculated the average age for each gender and used these averages to fill missing ages.
- **Cabin:** I replaced missing values with "Unknown".
- **Embarked:** I used `bfill()` to fill missing values with the next value in the column.

Average age used for filling missing values:

- Female: 27.92 years
- Male: 30.73 years

After cleaning, there were no missing values.
Using `bfill()` filled the missing Embarked values for PassengerId 62 with `S` and PassengerId 830 with `C`. These values came from the next rows and do not confirm the passengers' actual boarding ports.

## 3. Descriptive Statistics

I used `describe()` to explore the Age and Fare columns.
### Findings

- The average passenger age was about 30 years.
- Ticket prices were very different between passengers.

## 4. Survival by Gender

I used `groupby()`, `sum()`, `count()`, and `mean()` to compare survival by gender.

| Gender | Total Passengers | Survived | Did Not Survive | Survival Rate |
|---|---:|---:|---:|---:|
| Female | 314 | 233 | 81 | 74.20% |
| Male | 577 | 109 | 468 | 18.89% |

### Findings

- Female passengers had a much higher survival rate than males.
- 468 male passengers did not survive.
- The number of female survivors was more than twice the number of male survivors.

## 5. Average Age by Gender and Survival

I also compared the average age of passengers by gender and survival status.

| Group | Average Age |
|---|---:|
| Male survivors | 27.28 |
| Male non-survivors | 31.62 |
| Female survivors | 28.85 |
| Female non-survivors | 25.05 |


## 6. Survival by Passenger Class

| Passenger Class | Total Passengers | Survived | Survival Rate |
|---|---:|---:|---:|
| First Class | 216 | 136 | 62.96% |
| Second Class | 184 | 87 | 47.28% |
| Third Class | 491 | 119 | 24.24% |

### Findings

- First Class had the highest survival rate.
- Third Class had the lowest survival rate.
- Third Class had the largest number of passengers, but not the highest number of survivors.

## 7. Survival by Family Status

I used the `SibSp` and `Parch` columns to divide passengers into two groups:

- **With family:** Passengers who had at least one family member recorded in these columns.
- **Without family:** Passengers who had zero in both columns.

| Family Status | Total Passengers | Survived | Did Not Survive | Survival Rate |
|---|---:|---:|---:|---:|
| With family | 354 | 179 | 175 | 50.56% |
| Without family | 537 | 163 | 374 | 30.35% |

### Findings

- Passengers with family had a higher survival rate by about 20.21 percentage points.
- Passengers without family had more deaths.

This shows an association between family status and survival, but it does not prove that having family caused higher survival.

## 8. Data Visualizations

I used Matplotlib to create the following charts:

- Bar chart comparing survival and death by gender.
- Pie chart showing survival rates by passenger class.
- Histogram showing the age distribution.
- Two bar charts comparing survival and death percentages for passengers with and without family.

## Final Key Findings

- Female passengers had a higher survival rate (74.20%) than male passengers (18.89%).
- First Class had the highest survival rate (62.96%), while Third Class had the lowest (24.24%).
- Passengers with family had a higher survival rate than passengers without family.
- Three columns had missing values, and I used different methods to handle them.

Overall, this project helped me practice data cleaning, data exploration, descriptive statistics, group comparisons, and data visualization using Python and Pandas.
