# ET0732 Lab Test Preparation Guide

---

## Part 1: Python Coding (60 marks)

### Question 1: NumPy Matrices (15 marks)

#### Key Skills Required

- Creating matrices with `np.arange()` and `reshape()`
- Matrix slicing with `[start:end, start:end]` syntax
- Understanding 0-based indexing

#### Common Matrix Creation Patterns

```python
import numpy as np

# Pattern 1: Sequential numbers starting from 1
# Example: 1 to 25 in a 5x5 matrix
G = np.arange(1, 26).reshape(5, 5)

# Pattern 2: Sequential with custom start and step
# Example: 100, 105, 110... in a 4x4 matrix
x = np.arange(100, 180, 5).reshape(4, 4)

# Pattern 3: Multiples of 10
# Example: 10, 20, 30... 200 in a 4x5 matrix
x = np.arange(10, 210, 10).reshape(4, 5)
```

#### Matrix Slicing - CRITICAL CONCEPT

**Syntax:** `matrix[row_start:row_end, col_start:col_end]`

- Indexing starts at 0
- End index is **exclusive** (not included)

```python
# Given a 5x5 matrix:
# [[ 1  2  3  4  5]
#  [ 6  7  8  9 10]
#  [11 12 13 14 15]
#  [16 17 18 19 20]
#  [21 22 23 24 25]]

# Extract center 3x3 (rows 1-3, cols 1-3)
H = G[1:4, 1:4]
# Result:
# [[ 7  8  9]
#  [12 13 14]
#  [17 18 19]]
```

#### Slicing Visualization

**Original 5x5 Matrix G:**

|       | Col 0 | Col 1 | Col 2 | Col 3 | Col 4 |
|-------|:-----:|:-----:|:-----:|:-----:|:-----:|
| Row 0 |   1   |   2   |   3   |   4   |   5   |
| Row 1 |   6   | **7** | **8** | **9** |  10   |
| Row 2 |  11   | **12**| **13**| **14**|  15   |
| Row 3 |  16   | **17**| **18**| **19**|  20   |
| Row 4 |  21   |  22   |  23   |  24   |  25   |

**Slice `G[1:4, 1:4]` extracts the bold region → Matrix H:**

|   |   |   |
|:-:|:-:|:-:|
| 7 | 8 | 9 |
| 12| 13| 14|
| 17| 18| 19|

> **Remember:** `[1:4]` means indices 1, 2, 3 (4 is excluded)

#### Practice Example (from Sample Lab Test)

**Sample Test:**
```python
# Create 5x5 with 1-25, extract center 3x3
G = np.arange(1, 26).reshape(5, 5)
H = G[1:4, 1:4]
print(f"Matrix G = {G}")
print(f"Matrix H = {H}")
```


#### Common Mistakes to Avoid

| Mistake | Example | Correction |
|---------|---------|------------|
| Forgetting 0-based indexing | Row 1 = index 1 | Row 1 = index 0 |
| Including end index | `[1:3]` gets indices 1,2,3 | `[1:3]` gets indices 1,2 only |
| Wrong reshape dimensions | `reshape(25)` | `reshape(5, 5)` |
| Confusing rows and columns | `[col, row]` | `[row, col]` |

---

### Question 2: Object-Oriented Programming (25 marks)

#### Understanding `self`

In Python classes, `self` refers to **the current object instance**. Think of it as "this specific object".

**Why do we need `self`?**
- When you create multiple objects from a class, `self` tells Python which object's data to use
- It's always the **first parameter** in every method
- When calling methods, Python passes `self` automatically - you don't type it

**Example:**
```python
class Student:
    def __init__(self, name):
        self.name = name  # Store 'name' in THIS object

    def greet(self):
        print(f"Hi, I'm {self.name}")  # Access THIS object's name

# Create two different students
alice = Student("Alice")  # self refers to alice
bob = Student("Bob")      # self refers to bob

alice.greet()  # Prints: Hi, I'm Alice (self.name = "Alice")
bob.greet()    # Prints: Hi, I'm Bob (self.name = "Bob")
```

**Key Rules:**
| Rule | Example |
|------|---------|
| `self` is always first parameter | `def __init__(self, name):` |
| Use `self.` to store attributes | `self.name = name` |
| Use `self.` to access attributes | `print(self.name)` |
| Don't pass `self` when calling | `alice.greet()` not `alice.greet(alice)` |

---

#### Universal Template

**Understand this pattern:**

```python
class Item:
    def __init__(self, attribute1, attribute2):
        self.attribute1 = attribute1
        self.attribute2 = attribute2

    def display(self):
        print(f"Item: {self.attribute1}, Value: {self.attribute2}")


class Manager:
    def __init__(self):
        self.items = []  # Always initialize as empty list

    def add_item(self, item):
        self.items.append(item)

    def remove_item(self, item):
        self.items.remove(item)

    def calculate_total(self):
        return sum(item.attribute2 for item in self.items)

    def display_all(self):
        for item in self.items:
            item.display()
        print(f"Total: {self.calculate_total()}")


# Testing Section
item1 = Item("Name1", 10)
item2 = Item("Name2", 20)

manager = Manager()
manager.add_item(item1)
manager.add_item(item2)
manager.display_all()
```

#### Example: To-Do List Application (from Sample Test)

```python
class Task:
    def __init__(self, description):
        self.description = description
        self.completed = False  # Default value

    def mark_completed(self):
        self.completed = True

    def display_task(self):
        status = "Completed" if self.completed else "Not Completed"
        print(f"Task: {self.description}, Status: {status}")


class ToDoList:
    def __init__(self):
        self.tasks = []

    def add_task(self, task):
        self.tasks.append(task)

    def remove_task(self, task):
        self.tasks.remove(task)

    def display_all_tasks(self):
        for task in self.tasks:
            task.display_task()


# Testing
task1 = Task("Buy groceries")
task2 = Task("Read a book")

todo = ToDoList()
todo.add_task(task1)
todo.add_task(task2)

task1.mark_completed()  # Mark first task as done

todo.display_all_tasks()
```

**Expected Output:**
```
Task: Buy groceries, Status: Completed
Task: Read a book, Status: Not Completed
```

#### Key OOP Concepts to Remember

| Concept | Syntax | Purpose |
|---------|--------|---------|
| Constructor | `def __init__(self, ...)` | Initialize object attributes |
| Instance attribute | `self.attribute = value` | Store data in object |
| Method | `def method_name(self):` | Define object behavior |
| Default parameter | `def __init__(self, x, y=False):` | Optional with default |
| List storage | `self.items = []` | Store multiple objects |
| Iteration | `for item in self.items:` | Loop through stored items |
| Sum with generator | `sum(x.val for x in list)` | Calculate totals |

---

### Question 3: Pandas & Data Visualization (15 marks)

#### Core Operations to Master

```python
import pandas as pd
import matplotlib.pyplot as plt

# Step 1: Read CSV file
df = pd.read_csv('filename.csv')

# Step 2: Group and aggregate data
# For totals (pie chart)
totals = df.groupby('Category')['Amount'].sum()

# For averages (bar chart)
averages = df.groupby('Genre')['Rating'].mean()

# Step 3: Create visualization
```

#### Pie Chart

```python
import pandas as pd
import matplotlib.pyplot as plt

# Read data
df = pd.read_csv('monthly_expenses.csv')

# Group by category and sum
category_totals = df.groupby('Category')['Amount'].sum()

# Create pie chart
plt.pie(category_totals,
        labels=category_totals.index,
        autopct='%1.1f%%')  # Shows percentages
plt.title('Monthly Expenses by Category')
plt.show()
```

#### Bar Chart

```python
import pandas as pd
import matplotlib.pyplot as plt

# Read data
df = pd.read_csv('data.csv')

# Group by category and calculate average
avg_values = df.groupby('Category')['Value'].mean()

# Create bar chart
plt.bar(avg_values.index, avg_values.values, color='orange')
plt.xlabel('Category')
plt.ylabel('Value')
plt.title('Average Value by Category')
plt.show()
```

#### Essential Pandas/Matplotlib Functions

| Function | Purpose | Example |
|----------|---------|---------|
| `pd.read_csv()` | Load CSV file | `df = pd.read_csv('file.csv')` |
| `df.groupby()` | Group data | `df.groupby('Category')` |
| `.sum()` | Calculate total | `grouped['Amount'].sum()` |
| `.mean()` | Calculate average | `grouped['Rating'].mean()` |
| `plt.pie()` | Create pie chart | `plt.pie(data, labels=labels)` |
| `plt.bar()` | Create bar chart | `plt.bar(x, heights)` |
| `autopct` | Show percentages | `autopct='%1.1f%%'` |
| `plt.title()` | Add title | `plt.title('My Chart')` |
| `plt.xlabel()` | X-axis label | `plt.xlabel('Category')` |
| `plt.ylabel()` | Y-axis label | `plt.ylabel('Amount')` |
| `plt.show()` | Display chart | `plt.show()` |

---

## Part 2: Practice Quiz - ML Concepts (40 marks in actual test)

Test your understanding of Machine Learning concepts. Click to reveal answers.

---

### Quiz: DataFrame Methods

**Q1.** What does `df.head()` return?
- A) Last 5 rows
- B) First 5 rows
- C) Random 5 rows
- D) All rows

<details>
<summary><b>Answer</b></summary>

**B) First 5 rows**

`head()` returns the first 5 rows by default. You can specify a different number: `df.head(10)` returns first 10 rows.
</details>

---

**Q2.** Which method shows the count of missing values per column?
- A) `df.describe()`
- B) `df.info()`
- C) `df.isnull().sum()`
- D) `df.missing()`

<details>
<summary><b>Answer</b></summary>

**C) `df.isnull().sum()`**

- `isnull()` returns True/False for each cell
- `sum()` counts the True values (missing) per column
</details>

---

**Q3.** What does `df.describe()` provide?
- A) Data types of each column
- B) Statistical summary (mean, std, min, max, etc.)
- C) Memory usage
- D) Column names only

<details>
<summary><b>Answer</b></summary>

**B) Statistical summary (mean, std, min, max, etc.)**

`describe()` returns: count, mean, std, min, 25%, 50%, 75%, max for numeric columns.
</details>

---

**Q4.** Which method shows data types and non-null counts?
- A) `df.describe()`
- B) `df.info()`
- C) `df.dtypes`
- D) `df.shape`

<details>
<summary><b>Answer</b></summary>

**B) `df.info()`**

`info()` shows:
- Column names
- Non-null counts
- Data types
- Memory usage
</details>

---

**Q5.** What does `df.shape` return?
- A) Column names
- B) Data types
- C) (rows, columns) tuple
- D) Memory size

<details>
<summary><b>Answer</b></summary>

**C) (rows, columns) tuple**

Example: `df.shape` → `(1000, 5)` means 1000 rows and 5 columns.
</details>

---

### Quiz: Data Visualization

**Q6.** What does `sns.pairplot(df)` create?
- A) A single scatter plot
- B) A scatter matrix showing relationships between all pairs of features
- C) A bar chart
- D) A pie chart

<details>
<summary><b>Answer</b></summary>

**B) A scatter matrix showing relationships between all pairs of features**

Pairplot creates a grid of scatter plots for every combination of numeric columns, with histograms on the diagonal.
</details>

---

**Q7.** What does `sns.heatmap(df.corr())` visualize?
- A) Missing values
- B) Data distribution
- C) Correlation between features
- D) Outliers

<details>
<summary><b>Answer</b></summary>

**C) Correlation between features**

- `df.corr()` calculates correlation coefficients (-1 to +1)
- `heatmap()` displays them as colors (darker = stronger correlation)
</details>

---

**Q8.** What does `sns.displot(df['Price'])` show?
- A) Scatter plot of Price vs other features
- B) Distribution/histogram of the Price column
- C) Correlation of Price with other columns
- D) Box plot of Price

<details>
<summary><b>Answer</b></summary>

**B) Distribution/histogram of the Price column**

`displot()` shows how values are distributed - useful for checking if data is normally distributed.
</details>

---

**Q9.** What does `df.corr()` calculate?
- A) Mean of each column
- B) Correlation matrix between numeric columns
- C) Count of unique values
- D) Standard deviation

<details>
<summary><b>Answer</b></summary>

**B) Correlation matrix between numeric columns**

Returns values from -1 (negative correlation) to +1 (positive correlation). 0 means no correlation.
</details>

---

### Quiz: Train-Test Split

**Q10.** If `test_size=0.3`, what percentage goes to training?
- A) 30%
- B) 70%
- C) 50%
- D) 100%

<details>
<summary><b>Answer</b></summary>

**B) 70%**

If 30% goes to testing, the remaining 70% goes to training (100% - 30% = 70%).
</details>

---

**Q11.** What is the purpose of `random_state` parameter?
- A) Set the test size
- B) Ensure reproducible results (same split every time)
- C) Shuffle the data randomly each time
- D) Set the number of features

<details>
<summary><b>Answer</b></summary>

**B) Ensure reproducible results (same split every time)**

Setting `random_state=101` (or any number) ensures you get the same train/test split each time you run the code. Useful for debugging and comparing results.
</details>

---

**Q12.** In `train_test_split(X, y, test_size=0.4)`, if the dataset has 1000 rows, how many rows go to testing?
- A) 40
- B) 100
- C) 400
- D) 600

<details>
<summary><b>Answer</b></summary>

**C) 400**

1000 rows × 0.4 (40%) = 400 rows for testing

Remaining 600 rows go to training.
</details>

---

**Q13.** What does `X_train` contain?
- A) Target values for training
- B) Feature values for training
- C) Feature values for testing
- D) All data

<details>
<summary><b>Answer</b></summary>

**B) Feature values for training**

| Variable | Contains |
|----------|----------|
| `X_train` | Features for training |
| `X_test` | Features for testing |
| `y_train` | Target for training |
| `y_test` | Target for testing |
</details>

---

### Quiz: Linear Regression

**Q14.** What does `lm.fit(X_train, y_train)` do?
- A) Makes predictions
- B) Trains/fits the model on training data
- C) Evaluates the model
- D) Splits the data

<details>
<summary><b>Answer</b></summary>

**B) Trains/fits the model on training data**

`fit()` learns the relationship between features (X) and target (y) from the training data. It calculates the coefficients and intercept.
</details>

---

**Q15.** What does `lm.predict(X_test)` return?
- A) The trained model
- B) Error metrics
- C) Predicted target values for test data
- D) Actual target values

<details>
<summary><b>Answer</b></summary>

**C) Predicted target values for test data**

`predict()` uses the trained model to estimate target values for new/unseen data (X_test).
</details>

---

**Q16.** What does `lm.intercept_` represent?
- A) The slope of the line
- B) The y-intercept (constant term)
- C) The error value
- D) The number of features

<details>
<summary><b>Answer</b></summary>

**B) The y-intercept (constant term)**

In the equation `y = mx + b`, the intercept is `b` - the value of y when all features (x) are zero.
</details>

---

**Q17.** What does `lm.coef_` contain?
- A) The y-intercept
- B) Coefficients (weights) for each feature
- C) Prediction accuracy
- D) Training data

<details>
<summary><b>Answer</b></summary>

**B) Coefficients (weights) for each feature**

In `y = b + m1*x1 + m2*x2 + ...`, the coefficients are `m1, m2, ...` - they show how much each feature affects the prediction.
</details>

---

### Quiz: Error Metrics

**Q18.** Which metric gives the average of absolute differences between predicted and actual values?
- A) MSE
- B) RMSE
- C) MAE
- D) R²

<details>
<summary><b>Answer</b></summary>

**C) MAE (Mean Absolute Error)**

MAE = average of |actual - predicted| for all samples. Easy to interpret - it's the average error in the same units as the target.
</details>

---

**Q19.** What is RMSE?
- A) Mean Squared Error
- B) Square root of Mean Squared Error
- C) Mean Absolute Error
- D) Sum of all errors

<details>
<summary><b>Answer</b></summary>

**B) Square root of Mean Squared Error**

RMSE = √MSE

This brings the error back to the same units as the target variable (MSE is in squared units).
</details>

---

**Q20.** For error metrics (MAE, MSE, RMSE), which statement is true?
- A) Higher values indicate better model
- B) Lower values indicate better model
- C) Values don't matter
- D) Only negative values are good

<details>
<summary><b>Answer</b></summary>

**B) Lower values indicate better model**

Error metrics measure how wrong the predictions are. Lower error = predictions are closer to actual values = better model.
</details>

---

**Q21.** Why is RMSE often preferred over MSE?
- A) It's always smaller
- B) It's in the same units as the target variable
- C) It's easier to calculate
- D) It ignores outliers

<details>
<summary><b>Answer</b></summary>

**B) It's in the same units as the target variable**

If predicting house prices in dollars:
- MSE is in dollars² (hard to interpret)
- RMSE is in dollars (easy to understand)
</details>

---

### Quiz: Data Preparation

**Q22.** What does `df.drop(['Address'], axis='columns', inplace=True)` do?
- A) Removes rows with 'Address'
- B) Removes the 'Address' column permanently
- C) Renames the 'Address' column
- D) Fills missing values in 'Address'

<details>
<summary><b>Answer</b></summary>

**B) Removes the 'Address' column permanently**

- `axis='columns'` means drop a column (not row)
- `inplace=True` means modify the original DataFrame (not create a copy)
</details>

---

**Q23.** In Machine Learning, what is `X` typically used for?
- A) Target variable (what we predict)
- B) Features (input variables)
- C) Error values
- D) Test results

<details>
<summary><b>Answer</b></summary>

**B) Features (input variables)**

`X` = the input data used to make predictions (e.g., house size, location, age)
</details>

---

**Q24.** In Machine Learning, what is `y` typically used for?
- A) Features (input variables)
- B) Target variable (what we predict)
- C) Model parameters
- D) Column names

<details>
<summary><b>Answer</b></summary>

**B) Target variable (what we predict)**

`y` = the output we want to predict (e.g., house price)

| Variable | Role | Example |
|----------|------|---------|
| X | Features (inputs) | Size, Bedrooms, Age |
| y | Target (output) | Price |
</details>

---

### Quick Reference Tables

#### DataFrame Methods

| Method | Returns |
|--------|---------|
| `.head()` | First 5 rows |
| `.tail()` | Last 5 rows |
| `.shape` | (rows, cols) |
| `.info()` | Data types, non-null counts |
| `.describe()` | Statistical summary |
| `.isnull().sum()` | Missing value counts |
| `.corr()` | Correlation matrix |

#### Train-Test Split

| Parameter | Purpose |
|-----------|---------|
| `test_size=0.4` | 40% test, 60% train |
| `random_state=101` | Reproducible splits |

#### Linear Regression

| Code | Purpose |
|------|---------|
| `lm.fit(X_train, y_train)` | Train the model |
| `lm.predict(X_test)` | Make predictions |
| `lm.intercept_` | Y-intercept value |
| `lm.coef_` | Feature coefficients |

#### Error Metrics

| Metric | Meaning |
|--------|---------|
| MAE | Mean Absolute Error |
| MSE | Mean Squared Error |
| RMSE | √MSE (same units as target) |

---

## Preparation Checklist

### NumPy (Question 1)
- [ ] Create matrices with `np.arange()` and `reshape()`
- [ ] Practice slicing with different start/end indices
- [ ] Understand 0-based indexing
- [ ] Extract center, corners, edges of matrices

### OOP (Question 2)
- [ ] Write class definitions from scratch
- [ ] Implement `__init__` with default parameters
- [ ] Create methods that modify and display attributes
- [ ] Use list to store multiple objects
- [ ] Calculate totals/averages from stored objects
- [ ] Match output format exactly

### Pandas/Matplotlib (Question 3)
- [ ] Read CSV files with `pd.read_csv()`
- [ ] Group data with `groupby()`
- [ ] Aggregate with `.sum()` and `.mean()`
- [ ] Create charts (could be any) with percentage labels
- [ ] Add titles to all charts

---

**Good luck with your lab test!**
