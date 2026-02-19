
🚢 Exploratory Data Analysis (EDA) – Titanic Dataset

📌 Internship Task 5

👩‍💻 Name: Samruddhi Kapadnis

🎯 Objective:

To perform Exploratory Data Analysis (EDA) on the Titanic dataset using Python in order to identify patterns, trends, relationships, and anomalies affecting passenger survival.


---

📂 Dataset Used

Dataset: Titanic Dataset

Format: CSV

Records: 891 passengers

Features: PassengerId, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, Embarked, Survived



---

🛠 Tools & Libraries Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Jupyter Notebook



---

🔍 Steps Performed

1️⃣ Data Loading

Loaded dataset using pd.read_csv()


2️⃣ Data Understanding

Used .info() to understand structure

Used .describe() for statistical summary

Used .value_counts() to analyze categorical distribution

Checked missing values using .isnull().sum()


3️⃣ Data Cleaning

Identified missing values in Age and Cabin

Focused analysis on relevant numerical columns


4️⃣ Data Visualization

Created the following visualizations:

Histogram (Age distribution)

Countplot (Survival count)

Survival by Gender

Survival by Passenger Class

Boxplot (Fare distribution by class)

Heatmap (Correlation analysis)

Pairplot (Relationship between numeric variables)



---

📊 Key Insights

Female passengers had significantly higher survival rate than males.

1st class passengers had better survival probability compared to 2nd and 3rd class.

Higher fare passengers were more likely to survive.

Age had a weak correlation with survival.

Cabin column had many missing values.



---

📈 Outcome

This analysis helped in:

Understanding patterns affecting survival

Identifying relationships between passenger class, gender, and fare

Detecting missing values and data distribution

Improving data storytelling and visualization skills



---

📎 Deliverables

✔ Jupyter Notebook (.ipynb)

✔ PDF Report of Findings



---

🚀 Conclusion

The Exploratory Data Analysis of the Titanic dataset shows that gender and passenger class played a major role in survival outcomes. Women and higher-class passengers were prioritized during evacuation.

This project enhanced practical skills in data exploration, visualization, and analytical thinking.


---

Submitted as part of Data Analytics Internship Program – Task 5

