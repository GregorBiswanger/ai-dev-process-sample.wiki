```python
class Calculator:
 def __init__(self):
 self.value = 0

 def add(self, num):
 self.value += num
 return self.value

 def subtract(self, num):
 self.value -= num
 return self.value

 def multiply(self, num):
 self.value *= num
 return self.value

 def divide(self, num):
 if num != 0:
 self.value /= num
 return self.value
```

# Calculator Class Documentation

## Overview
This documentation provides instructions on how to use the `Calculator` class. This class provides basic arithmetic operations such as addition, subtraction, multiplication, and division.

## Initialization

To create an instance of the `Calculator` class, initialize it as follows:

```python
calc = Calculator()
```

This instance starts with an initial value of 0.

## Methods

The `Calculator` class contains the following methods:

### add
To add a number to the current value, use the `add` method:
 
```python
calc.add(5)
```

This increases the `calc` value by 5. The `add` method returns the new value of `calc`.

### subtract
To subtract a number from the current value, use the `subtract` method:

```python
calc.subtract(3)
```

This reduces the `calc` value by 3. The `subtract` method returns the new value of `calc`.

### multiply
To multiply the current value by a number, use the `multiply` method:

```python
calc.multiply(4)
```

This multiplies the `calc` value by 4. The `multiply` method returns the new value of `calc`.

### divide
To divide the current value by a number, use the `divide` method:

```python
calc.divide(2)
```

This divides the `calc` value by 2. If the number is 0, the value of `calc` remains unchanged. The `divide` method returns the new value of `calc`.
 
## Note
- All the methods of `Calculator` class modify the `value` attribute in place.
