```
/*
 * Filename: SimpleCalculator.java
 * Author: Jane Doe
 * Date: January 1, 2022
 * Purpose: Demonstrates basic calculator operations.
 */
public class SimpleCalculator {
 public double add(double a, double b) {
 return a + b;
 }

 public double subtract(double a, double b) {
 return a - b;
 }

 public double multiply(double a, double b) {
 return a * b;
 }

 public double divide(double a, double b) {
 if (b == 0) {
 throw new IllegalArgumentException("Division by zero is not allowed.");
 }
 return a / b;
 }
}
```

## Documentation

### Class SimpleCalculator

This is a simple calculator implemented in Java. The class contains methods for performing basic calculator operations including addition, subtraction, multiplication, and division.

#### Methods

##### add

```java
public double add(double a, double b)
```

This method takes two double values as parameters and returns their sum. 

Usage:

```java 
SimpleCalculator calculator = new SimpleCalculator();
double result = calculator.add(5.0, 3.0); 
```

**Parameters:**

* `a` - The first number.
* `b` - The second number.

**Returns:** 

The sum of `a` and `b`.

##### subtract

```java
public double subtract(double a, double b)
```

This method takes two double values and returns the result of `a` subtracted by `b`.

Usage:

```java 
SimpleCalculator calculator = new SimpleCalculator();
double result = calculator.subtract(7.0, 2.0); 
```

**Parameters:**

* `a` - The minuend.
* `b` - The subtrahend.

**Returns:** 

The difference between `a` and `b`.

##### multiply

```java
public double multiply(double a, double b)
```

This method takes two double values `a` and `b` as parameters and returns their product. 

Usage:

```java 
SimpleCalculator calculator = new SimpleCalculator();
double result = calculator.multiply(3.0, 4.0); 
```

**Parameters:**

* `a` - The first factor.
* `b` - The second factor.

**Returns:** 

The product of `a` and `b`.

##### divide

```java
public double divide(double a, double b)
```

This method takes two double values, and returns the quotient of `a` divided by `b`. If `b` is 0, an IllegalArgumentException is thrown.

Usage:

```java 
SimpleCalculator calculator = new SimpleCalculator();
double result = calculator.divide(10.0, 2.0); 
```

**Parameters:**

* `a` - The dividend.
* `b` - The divisor.

**Returns:** 

The quotient of `a` and `b`.

**Throws:**

`IllegalArgumentException` - If `b` is zero, as division by zero is not allowed.
