```python
class Employee:
 def __init__(self, name, age, salary):
 self.name = name
 self.age = age
 self.salary = salary

 def work(self):
 return f"{self.name} is working"

 def set_salary(self, salary):
 self.salary = salary
 return f"{self.name}'s salary has been set to {self.salary}"
```

# Employee Class Documentation

## Overview
Diese Dokumentation beschreibt, wie man die `Employee` Klasse in Python verwendet. Die Klasse hat Methoden, um einen Mitarbeiter zu erstellen, Arbeit zu simulieren und das Gehalt eines Mitarbeiters zu setzen.

## Class Attributes
- `name` : Der Name des Mitarbeiters (String)
- `age` : Das Alter des Mitarbeiters (Integer)
- `salary` : Das Gehalt des Mitarbeiters (Float)

## Class Methods

### `__init__(self, name, age, salary)`: 
Der Konstruktor der Klasse. Er nimmt drei Parameter: `name`, `age` und `salary`, welche die Eigenschaften des Mitarbeiters darstellen.

Beispiel:

```python
emp1 = Employee("John", 25, 50000)
```

### `work(self)`:
Diese Funktion akzeptiert keine Parameter und gibt einen String zurück, der repräsentiert, dass der Mitarbeiter arbeitet.

Beispiel:

```python
emp1 = Employee("John", 25, 50000)
print(emp1.work()) # output: "John is working"
```

### `set_salary(self, salary)`:
Diese Methode setzt das Gehalt eines Mitarbeiters auf den übergebenen Wert und gibt eine entsprechende Botschaft zurück. Sie akzeptiert einen Parameter: `salary` - das neue Gehalt des Mitarbeiters.

Beispiel:

```python
emp1 = Employee("John", 25, 50000)
print(emp1.set_salary(60000)) # output: "John's salary has been set to 60000"
```

Zusammenfassend ermöglicht die `Employee` Klasse ein einfaches Modellieren und Manipulieren von Mitarbeitern in Python.
