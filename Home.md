```python
# Import der benötigten Bibliotheken
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression

# Liest eine CSV-Datei und speichert die Daten in einem DataFrame 
df = pd.read_csv('your_data.csv')

# Bestimmt die Zielvariable und die Feature-Variablen
y = df['TargetColumn']
X = df.drop('TargetColumn', axis=1)

# Teilt die Daten in Trainings- und Testdaten auf
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Erstellt ein lineares Regressionsmodell und trainiert es mit den Trainingsdaten
model = LinearRegression()
model.fit(X_train, y_train)

# Prognostiziert Zielwerte für die Testdaten
predictions = model.predict(X_test)
```

# Dokumentation

## Voraussetzungen

Um diesen Python-Code auszuführen, müssen Sie die Bibliotheken `pandas`, `sklearn.model_selection` und `sklearn.linear_model` installiert haben.

Installationsbefehl:

```
pip install pandas scikit-learn
```

## Datei einrichten

Ändern Sie den Namen der Datei `'your_data.csv'` in den Namen der tatsächlichen CSV-Datei, die Sie verwenden möchten. Das DataFrame `df` speichert den Inhalt Ihrer CSV-Datei.

## Features und Target-Variable festlegen

Ersetzen Sie `'TargetColumn'` durch den Namen der Ziel-Spalte (abhängige Variable) in Ihrem Datensatz. Der Code erstellt die Zielvariable `y` und die Feature-Variablen `X`.

## Trainings- und Testset erstellen

Der Code teilt die Daten automatisch in ein Trainingsset und ein Testset auf, wobei das Testset 20% der ursprünglichen Datenmenge enthält. Wenn Sie den Testset-Anteil ändern möchten, ändern Sie den Parameter `test_size` entsprechend. Der Parameter `random_state` wird auf 42 gesetzt, um die Reproduzierbarkeit zu gewährleisten.

## Modelltraining

Der Code erstellt ein lineares Regressionsmodell und trainiert es mit dem Trainingsset. Der trainierte Regressor wird in der Variable `model` gespeichert.

## Prognose

Zuletzt verwendet der Code das erstellte und trainierte Modell, um Zielwerte für die Testdaten zu prognostizieren. Diese Prognosen werden in der Variable `predictions` gespeichert.
