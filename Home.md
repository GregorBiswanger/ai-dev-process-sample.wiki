**Source Code**:

```python
import pandas as pd

class MyDataFrame():
 def __init__(self, data):
 '''
 Constructor for the MyDataFrame class, initializes with data input.
 Args:
 data : a list of lists where each inner list represents a row.
 '''
 self.data = pd.DataFrame(data)

 def add_column(self, column, column_name):
 '''
 Adds a column to the DataFrame.
 Args:
 column : a list of values to create the new column.
 column_name : the name to assign to the new column.
 '''
 self.data[column_name] = pd.Series(column)

 def get_column(self, column_name):
 '''
 Returns specified column from the DataFrame.
 Args:
 column_name : the name of the column to retrieve.
 Returns:
 A pandas Series object representing the column.
 '''
 return self.data[column_name]
```

# Documentation

## Class `MyDataFrame`

This class includes functionality for creating and manipulating pandas DataFrames using list inputs. You can initialize it with a list of lists, where each inner list represents a row of the DataFrame.

### Initialization

- `my_dataframe = MyDataFrame(data)`
 
Creates an instance of the `MyDataFrame` class. The `data` parameter should be a list of lists where each inner list represents a row of data.

For example: 

```python
data = [[1, 'a', 'A'], [2, 'b', 'B'], [3, 'c', 'C']]
my_dataframe = MyDataFrame(data)
```

### Methods

#### `add_column(column, column_name)` 

This method will add a new column to the DataFrame. It accepts two parameters: `column` (a list of values for the new column), and `column_name` (a string that will be the name of the new column).

For example:
```python
column = [4, 5, 6]
column_name = 'D'
my_dataframe.add_column(column, column_name)
```

#### `get_column(column_name)`

Retrieve the entire column from the DataFrame. It accepts one parameter: `column_name` (a string that identifies the column to be retrieved). The function returns a pandas `Series` object.

For example:
```python
column = my_dataframe.get_column('B')
```

### Dependencies

- `pandas` library (you can install it via pip: `pip install pandas`)

**Note:** Always be careful with your data. Make sure that the list of lists all have the same length otherwise the `MyDataFrame` class may not work as expected. Similarly, when adding new columns, ensure the column data has the same length as the existing DataFrame.
