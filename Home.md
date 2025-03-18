# Jokes-API

Dies ist eine einfache Node.js-Anwendung, die eine API-Bereitstellung von zufälligen Witzen ermöglicht.

## Voraussetzungen

Stellen Sie sicher, dass Sie Node.js und npm (Node Package Manager) auf Ihrem System installiert haben. Das kann von der offiziellen Node.js Website heruntergeladen werden.

## Installation

1. Klonen Sie das Repository oder laden Sie die Dateien herunter.

 ```
 git clone https://github.com/das-repo/jokes-api.git
 ```
 
2. Wechseln Sie in das Verzeichnis der Anwendung

 ```
 cd jokes-api
 ```
 
3. Installieren Sie die benötigten Abhängigkeiten

 ```
 npm install
 ```
 
## Ausführung

Um die Anwendung zu starten, verwenden Sie den folgenden Befehl:

```
node index.js
```

Sobald der Server läuft, können Sie den Endpunkt `/api/jokes` aufrufen, um einen zufälligen Witz zu erhalten.

## API

### GET /api/jokes

Dieser Endpunkt liefert einen zufälligen Witz in JSON-Format.

Beispielantwort:

```
{
 "joke": "Warum haben Elefanten keine Computer? Weil sie Angst vor der Maus haben!"
}
```

Falls ein nicht unterstützter Endpunkt aufgerufen wird, wird eine HTTP-404-Antwort mit der Nachricht 'Not Found' geliefert.
