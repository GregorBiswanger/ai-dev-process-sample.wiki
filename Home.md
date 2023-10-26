```python
class Converter:

 def __init__(self, unit):
 self.unit = unit
 
 def convert_length(self, value):
 if self.unit == "cm":
 return value/2.54
 elif self.unit == "inch":
 return value*2.54
 else:
 return "Invalid unit. Please use 'cm' or 'inch'."

 def convert_weight(self, value):
 if self.unit == "lb":
 return value/2.2046
 elif self.unit =="kg":
 return value*2.2046
 else:
 return "Invalid unit. Please use 'lb' or 'kg'."
```

# Converter Class Documentation

This is a Python class designed to convert the lengths and weights between metric and imperial units. The `Converter` class supports conversion in two categories, namely weight and length. 

## Constructor

```python
def __init__(self, unit):
```

The constructor takes a single argument `unit` which refers to the unit you want to convert to. It can be any of the following:

- "cm"
- "inch"
- "kg"
- "lb"

## Methods

### convert_length

```python
def convert_length(self, value):
```
This method converts the value of length. Based on the unit which is set in constructor i.e., "cm" or "inch", it converts the given length value from inches to centimeters or vice versa.

__Arguments__:

- `value`: the length value you want to convert. It should be a positive number.

__Returns__:
- Returns the converted length.

### convert_weight

```python
def convert_weight(self, value):
```
This method converts the weight value. Based on the unit which is set in constructor i.e., "lb" or "kg", it converts the given weight value from pounds to kilograms or vice versa.

__Arguments__:

- `value`: the weight value you want to convert. It should be a positive number.

__Returns__:
- Returns the converted weight value.

__Example:__

```python
# Create a Converter instance for converting to "inch". 
conv = Converter("inch")

# Convert 10 cm to inches.
result = conv.convert_length(10)

# result should be approximately 3.937 inches.

# Create a Converter instance for kg to lb conversion.
conv = Converter("lb")

# Convert 2 kg to lbs.
result = conv.convert_weight(2)

# result should be approximately 4.409 lbs.
```
