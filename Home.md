```python
class Motor:
 def __init__(self, power=0):
 self.power = power

 def start(self):
 if self.power > 0:
 print("Motor has been started.")
 else:
 print("Cannot start the motor. Insufficient power.")
 
 def stop(self):
 if self.power > 0:
 print("Motor has been stopped.")
 self.power = 0
 else:
 print("The motor is already off.")
```

# Motor Class Documentation

This document provides a brief guide on how to use the `Motor` class in Python.

## Class Overview

The `Motor` class represents a simple model of a motor, that have power and can be started and stopped.

## Initialization

To instantiate the `Motor` class:

```python
motor_instance = Motor(power)
```
Where `power` (optional, defaults to `0`) represents the initial power of the motor.

## Methods

The `Motor` class has the following methods:

### 1. `start()`
This method starts the motor if it has power greater than 0.

Examples:
```python
motor_instance.start()
```
Output: 
```
Motor has been started.
```
### 2. `stop()`
This method stops the motor if it is running and states already off if it is not running.

Examples: 
```python
motor_instance.stop()
```
Output:
```
Motor has been stopped.
```
Please note the `power` attribute of the motor is set to `0` after this command.

## General Notes:

- The `power` attribute can be accessed directly for monitoring the motor power in real time. To change the `power` attribute of `motor_instance`, use `motor_instance.power = new_power`.
- If the `power` attribute set to `0` or less, the motor won't start.

## Troubleshooting:

- If motor does not start, ensure you have sufficient power.

Should you encounter any other issues while using this class, please raise an issue in the GitHub repository.

This guide should be sufficient to get you started with using the `Motor` class.
