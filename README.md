# Programming Assignment 4

## ECE BOARD EXAM PROBLEM: Using data wrangling and data visualization technique with storytelling, analyze the data and present different (i) data frames; and (ii) visuals using the dataset given.

### 1. Create the following data frames based on the format provided:

### a. Filename: Instru = [“Name”, “GEAS”, “Electronics >70”]; where track is constant as
Instrumentation and hometown Luzon

```py
import pandas as pd
```
Step 1: We import the pandas library as pd in order to access the syntaxes that are contained within the library.

```py
df = pd.read_excel("board2.xlsx")
df
```
Step 2: We use "pd.read_excel" to read the excel file provideed which contains the data we need to manipulate and then store it into variable df. We then print "df" in order to check if the values from the xlsx file has been loaded into the variable.

```py
Instru = df.loc[(df['Electronics']>70)&(df['Hometown']=='Luzon')&(df['Track']=='Instrumentation')]
```
Step 3: Using loc on the variable df with the conditions set for the elements within "df", the conditions set are shown as; the grades greater than 70 in the Electronics column, the Hometown is equal to "Luzon", then last is setting loc to find "Instrumentation" element in column "Track", get those rows and store them into variable "Instru"

```py
pd.DataFrame(Instru, columns = ['Name', 'GEAS', 'Electronics'])
```
Step 4: After that, we arrange the rows stored in variable "Instru" into a DataFrame using "pd.DataFrame" and then set the columns of that DataFrame to "Name", "GEAS", "Electronics" so that only these three selected columns would be outputted when printing the DataFrame

b. Filename: Mindy = [ “Name”, “Track”, “Electronics”, “Average >=55”]; where hometown is
constant as Mindanao and gender Female

```py
Mindy1 = df.loc[(df['Hometown']=='Mindanao')&(df['Gender']=='Female')&(df[["Math", "Electronics", "GEAS", "Communication"]].mean(axis=1) >= 55)]
```
Step 1: Using the same data stoored in "df", we use loc to find the rows that satisfy the condition that was set which is "Gender" column is in "Female", "Hometown" column is in "Mindanao", and their average which is below or equal to 55.

```py
Mindy2 = Mindy1.assign(Average = df[["Math", "Electronics", "GEAS", "Communication"]].mean(axis=1))
```
Step 2: Using ".assign" let's us assign another column into the dataframedata from "Mindy1" and then store it to "Mindy2". The column added entails the desciription for finding the mean/average of the four subjects at (axis = 1) which means it is taken per row.

```py
pd.DataFrame(Mindy2, columns = ['Name', 'Track', 'Electronics', 'Average'])
```
Step 3: We can also create a DataFrame with the data stored in Mindy2, which the columns being, "Name", "Track", "Electronics", and "Average"

```py
import matplotlib.pyplot as plt
```
### 2. Create a visualization that shows how the different features contributes to average grade. Does chosen track in college, gender, or hometown contributes to a higher average score?

```py
import matplotlib.pyplot as plt
```
Step 1: Import the matplotly.pyplot lihrary into the code to access the syntaxes available within.

```py
df['Average'] = df[['Math', 'Electronics', 'GEAS', 'Communication']].mean(axis=1)
```
Step 2: Add an "Average" column to the given DataFrame for further data analysisi with figures.

```py
plt.figure(figsize=(5, 5))
trackgraph = plt.bar(df.groupby('Track')['Average'].mean().index, df.groupby('Track')['Average'].mean().values)
plt.xlabel('Track')
plt.ylabel('Average')

trackgraph
```
Step 3: Using plt.figure(figisze(5, 5,)) we were able to set a canvas so the team had to simply set a bar graph while
