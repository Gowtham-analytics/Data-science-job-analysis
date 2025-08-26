# Data job analysis

## 📌 Project overview
This project explores Data job postings around the world in 2023

#### - Analytics and visuals:

- 5️⃣ Top 5 in-demand skills: SQL, Python, Aws, Azure, R. 
- 💴 Top 5 high paying skills: Airflow, Aws, biggquery, C, Azure.
- 📈 Top 3 jobs and their trend over the year: Data analyst, Data engineer, Data scientist .

## 📊 Project Preview
![top_5_in_demand_skills](pngs/Top_5_in_demand_skills.png)
![Top_5_high_paying_skills](pngs/Top_5_high_paying_skills.png)
![top_3_jobs_trend](pngs/Top_3_jobs_trend.png)

## Key insights

- 🔝 **Python** and **SQL** are the most in-demand skills for data science jobs, making them essential priorties for aspiring data analysts.

- 💵 **Airflow, AWS, BigQuery, C, and Azure** rank among the top five highest-paying skills in the data science field, making them valuable to pursue after mastering Python and SQL.

- 👥 **Data Analyst, Data Scientist, and Data Engineer** had the highest job posting counts in 2023, indicating strong demand and positive career prospects for these roles.

## 🛠️ Tools used

#### - 📈 python:
- A powerful programming language used for data cleaning, analysis, and visualization (pandas, matplotlib).

#### - 📑 Jupyter Notebook:  
- interactive development & documentation.

#### - 💻 VS Code:
- A code editor used for project organization & editing.

## ⚒️ Project workflow

### 5️⃣ Top 5 in-demand skills

#### - Importing libraries:
- Imported **datasets** library(for importing data), **pandas**(for data manipulation) and **matplotlib**(for plotting the data frame into visuals).
```python
#Importing libraries
from datasets import load_dataset
import pandas as pd
import matplotlib.pyplot as plt
```

#### - Import and conversion:

- Imported the dataset from **'lukebarousse/data_jobs'** and converted in into pandas data frame.

```python
#Importing the Data set
data_set = load_dataset('lukebarousse/data_jobs')

#Data conversion(Data set to pandas Data frame)
df = data_set['train'].to_pandas()
```

#### - Date time conversion:

- Converted job_posted_date data type into pandas date time format and extracted the month names.

```python
#data type conversion
df_cleaned = df.copy()
df_cleaned['job_posted_month'] = pd.to_datetime(df_cleaned['job_posted_date']).dt.strftime('%B')
```

#### - Data cleanup:

- Used Abstract Syntax Trees module to extract python list from a string.

```python
#Data cleaup
import ast

def cleanup(skill_str):
    if pd.isna(skill_str) or skill_str == '[]':
        return []
    
    try:
        skills = ast.literal_eval(skill_str)
        return [skill.strip().title() for skill in skills]
    
    except:
        return []

df_cleaned['job_skills'] = df_cleaned['job_skills'].apply(cleanup)
```

#### - Skill evaluation:

- Used Itertools and collections module to pivot the skills and get the skill count.

```python
from itertools import chain

all_skills = list(chain.from_iterable(df_cleaned['job_skills']))

from collections import Counter

skill_count = Counter(all_skills)
skill_count
```

#### - Filtering and visualizing:

- Filtered down the top 5 jobs and ploted using matplotlib.

```python
#Filtering top5 skills and conversion to Data frame
skill_df = pd.DataFrame(skill_count.most_common(5), columns = ['skills', 'count'])
skill_df

plt.bar(skill_df['skills'], skill_df['count'])
plt.xlabel('skills')
plt.ylabel('count')
plt.title('Top 5 skill requirement for Data Science Jobs')
plt.show()
```

### 💴 top 5 high paying roles

#### - Importing libraries:
- Imported **datasets** library(for importing data), **pandas**(for data manipulation) and **matplotlib**(for plotting the data frame into visuals).

```python
#Importing libraries
from datasets import load_dataset
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
```
#### - Import and conversion:

- Imported the dataset from **'lukebarousse/data_jobs'** and converted in into pandas data frame.

```python
#Importing Data set and loading it as a Data frame
data_set = load_dataset('lukebarousse/data_jobs')
df = data_set['train'].to_pandas()
```
#### - Data cleanup:

- Removed Nan values from the salary_year_avg column.

- Used Abstract Syntax Trees module to extract python list from a string.

```python
#Making a Data frame copy to keep the original data safe
df_cleaned = df.copy()

#Removing nan values from salary_year_avg
df_cleaned = df_cleaned[df_cleaned['salary_year_avg'].notna()]

#Changing string into a actual python list
import ast

def cleanup(skill_str):
    
    if pd.isna(skill_str) or skill_str == '[]':
        return []
    
    try:
        skills = ast.literal_eval(skill_str)
        return [skill.strip().title() for skill in skills]
    
    except:
        return []

#Applying the function
df_cleaned['job_skills'] = df_cleaned['job_skills'].apply(cleanup)
```
#### - Removing outliers:

- Used Explode to split the skills across the dataset and then filtered the most frequently occuring skills.

```python
#Data explode
df_explode = df_cleaned.explode('job_skills')

#Detecting and removing outliers
all_skills = df_explode['job_skills'].value_counts()
reliable_skills = all_skills[all_skills >= 500].index
reliable_salary = df_explode[df_explode['job_skills'].isin(reliable_skills)]
```

#### - Pivorting and visuals:

- Pivoted and sorted the data to get the top 5 high paying skills.

- Visualized using matplotlib.

```python
#Pivoting and sorting
top5 = reliable_salary.pivot_table(values = 'salary_year_avg', index = 'job_skills', aggfunc = 'median').head(5)
top5 = top5.sort_values('salary_year_avg')

#Plotting bar chart
top5.plot(kind = 'barh')
plt.xlabel('Median salary($)')
plt.ylabel('Skills')
plt.title('Top 5 Skills that pays the most in Data science')
plt.legend()
plt.show()
```

### 📈 Top 3 job trends

#### - Importing libraries:
- Imported **datasets** library(for importing data), **pandas**(for data manipulation) and **matplotlib**(for plotting the data frame into visuals).
```python
#Importing libraries
from datasets import load_dataset
import pandas as pd
import matplotlib.pyplot as plt
```

#### - Import and conversion:

- Imported the dataset from **'lukebarousse/data_jobs'** and converted in into pandas data frame.

```python
#Importing the Data set
data_set = load_dataset('lukebarousse/data_jobs')

#Data conversion(Data set to pandas Data frame)
df = data_set['train'].to_pandas()
```
#### - Filtering and Pivoting:

- Filtered job_country by "United States" and then extracted month from job_posted_date column.

- Pivoted the table to get the count of individual jobs.

```python
#Data cleanup
df_US = df[df['job_country'] == 'United States'].copy()
df_US['job_posted_date'] = pd.to_datetime(df_US['job_posted_date'])
df_US['job_posted_month'] = df_US['job_posted_date'].dt.strftime('%B')

#Pivot Table
pivot_US = df_US.pivot_table(index='job_posted_month', columns='job_title_short', aggfunc='size')
```
#### - Final cleanup and sorting:

```python
#Final cleanup for plotting
pivot_US = pivot_US.reset_index()
pivot_US['month_no'] = pd.to_datetime(pivot_US['job_posted_month'], format='%B').dt.month
pivot_US

#sorting
pivot_US.sort_values('month_no', ascending=True, inplace=True)
pivot_US

#cleanup for plotting
pivot_US = pivot_US.drop('month_no', axis=1)
pivot_US

#Assigning index
pivot_US.set_index('job_posted_month', inplace=True)
pivot_US
```

#### - Filtering:

- Filtered top 3 jobs

```python
#Finding the top 3 job list
top_3 = df_US['job_title_short'].value_counts().head(3)
top_3 = top_3.index.to_list()
top_3
```

#### - Plotting:

- Plotted a line chart to see the trend patterns using matplotlib.

```python
#plotting
pivot_US[top_3].plot(kind='line')
plt.xlabel('Month')
plt.ylabel('Job count')
plt.title('Job postings per month(2023)')
plt.legend()
plt.show()
```

## Conclusion

- This analysis explores the data job postings all around the world in 2023 to find valuable insights like Top paying skills, In-demand skills and Top jobs.

- The findings shows that Python and SQL are the two most in-demand skills in data science market. While Airflow, Aws and bigguery providing the highest pay.

- This analysis helps Aspiring Data analyst, Data engineer, Data scientist and other data science job students to find identify the best job skills.