# EXNO-6-DS-DATA VISUALIZATION USING SEABORN LIBRARY

# Aim:
  To Perform Data Visualization using seaborn python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
```

# Step 1: Import necessary libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# Set visualization style
sns.set(style="whitegrid")
plt.rcParams['figure.figsize'] = (10, 6)

# Step 2: Load Titanic dataset
df = sns.load_dataset("titanic")

print("Dataset Loaded Successfully!\n")
print(df.head())

# Step 3: Visualize missing values using a heatmap
plt.figure(figsize=(10, 6))
sns.heatmap(df.isnull(), cbar=False, cmap='viridis', yticklabels=False)
plt.title("Missing Values Heatmap")
plt.show()

# Step 4: Countplot - Number of passengers by gender
plt.figure(figsize=(8, 5))
sns.countplot(x='sex', data=df, palette='Set2')
plt.title("Count of Passengers by Gender")
plt.xlabel("Sex")
plt.ylabel("Count")
plt.show()

# Step 5: Countplot - Survival status by passenger class
plt.figure(figsize=(8, 5))
sns.countplot(x='survived', hue='pclass', data=df, palette='Set1')
plt.title("Survival Count by Passenger Class")
plt.xlabel("Survived (0 = No, 1 = Yes)")
plt.ylabel("Count")
plt.legend(title='Pclass')
plt.show()

# Step 6: Histogram - Distribution of passenger ages
plt.figure(figsize=(8, 5))
sns.histplot(data=df, x='age', kde=True, bins=30, color='skyblue')
plt.title("Age Distribution of Passengers")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()

# Step 7: Boxplot - Age vs Passenger Class
plt.figure(figsize=(8, 5))
sns.boxplot(x='pclass', y='age', data=df, palette='pastel')
plt.title("Age Distribution Across Passenger Classes")
plt.xlabel("Passenger Class")
plt.ylabel("Age")
plt.show()

# Step 8: Pairplot - Relationships among numerical features
sns.pairplot(
    df[['age', 'fare', 'pclass', 'survived']],
    hue='survived',
    palette='coolwarm'
)
plt.suptitle("Pairwise Relationships", y=1.02)
plt.show()

# Step 9: Correlation heatmap
corr = df.select_dtypes(include='number').corr()

plt.figure(figsize=(10, 7))
sns.heatmap(corr, annot=True, cmap='Blues', linewidths=0.5)
plt.title("Correlation Matrix Heatmap")
plt.show()

```
<img width="1090" height="342" alt="image" src="https://github.com/user-attachments/assets/bf16d372-4d26-4906-9686-10859eadfa7e" />
<img width="1006" height="762" alt="image" src="https://github.com/user-attachments/assets/b0b7aab1-0470-46ce-b6d6-f826ee21bd07" />
<img width="887" height="615" alt="image" src="https://github.com/user-attachments/assets/0a1bc8d2-ee05-4077-aa31-204f354d6242" />
<img width="892" height="600" alt="image" src="https://github.com/user-attachments/assets/c977c32d-03ed-482d-8478-bb55ebb95f6c" />
<img width="862" height="597" alt="image" src="https://github.com/user-attachments/assets/250e5f7f-36ec-4682-86f9-5cc9bb10f8a4" />
<img width="876" height="588" alt="image" src="https://github.com/user-attachments/assets/519d3d30-a2fa-48b3-b76c-74bf7e754787" />
<img width="992" height="932" alt="image" src="https://github.com/user-attachments/assets/bd81c718-ab6f-4d2c-8c99-257175f6c98c" />
<img width="977" height="765" alt="image" src="https://github.com/user-attachments/assets/5039654a-ed44-449b-966c-62ff079c037c" />


# Result:
Thus, data visualization was successfully implemented using the Seaborn library. Various visualizations, including countplots, histograms, boxplots, pairplots, and heatmaps, were generated to analyze the Titanic dataset.
