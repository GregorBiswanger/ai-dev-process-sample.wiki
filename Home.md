```python
# Import Required Libraries
import pandas as pd

class DataAnalysis:
 def __init__(self, filepath):
 self.data = pd.read_csv(filepath)

 def filter_by_column_value(self, column, value):
 filtered_data = self.data[self.data[column] == value]
 return filtered_data

 def compute_average(self, column): 
 avg = self.data[column].mean()
 return avg

 def save_to_csv(self, filepath):
 self.data.to_csv(filepath, index=False)
```

---

# Data Analysis Class

This Python file contains a single class, `DataAnalysis`, that provides simple data analysis methods for CSV files using the pandas library.

## Getting Started

Import the `DataAnalysis` class from the source code file.

```python
from your_file import DataAnalysis
```

## Creating an Instance

Create a new instance of the class.

```python
da = DataAnalysis('your_file.csv')
```

This will read CSV file from provided filepath and initialize DataAnalysis object with that data.

## Methods

### `filter_by_column_value(self, column, value)`

This method returns a new DataFrame filtered by `value` in the column `column`.

**Args:**

- `column` (str): The column to filter by.
- `value` (str): The value to filter by.

**Returns:**

- `filtered_data` (DataFrame): New DataFrame filtered by `value` in `column`.

```python
filtered_data = da.filter_by_column_value('column_name', 'value')
```

---

### `compute_average(self, column)`

This method computes and returns the mean of the column `column`.

**Args:**

- `column` (str): The column to compute the average.

**Returns:**

- `avg` (float): Mean of `column`.

```python
avg = da.compute_average('column_name')
```

---

### `save_to_csv(self, filepath)`

This method saves the DataFrame to a CSV file at `filepath`.

**Args:**

- `filepath` (str): The filepath to save the CSV file.

```python
da.save_to_csv('new_filepath.csv')
```

This will save your DataFrame into a new CSV file at the provided location.

---
