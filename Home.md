# Dokumentation: Simple Joke Server

Der `server.js` Code, startet einen einfachen HTTP Server, welcher je nach Request eine zufällige Programmierer-Witze generiert. Der Server ist sehr leicht zu bedienen und kann für humorvolle oder entspannte Integrationen in anderen Projekten verwendet werden.

## Installation

Zuerst muss sichergestellt werden, dass Node.js auf dem System installiert ist. Der Server wurde mit Node.js Version 12.16.1 entwickelt und getestet, andere Versionen könnten auch funktionieren, sind jedoch nicht getestet.

Der Server verwendet das eingebaute `http` Modul von Node.js, daher sind keine zusätzlichen Abhängigkeiten erforderlich.

Der Server kann gestartet werden, indem man das Terminal öffnet, zum Verzeichnis des `server.js` Datei navigiert und den folgenden Befehl eingibt:

```bash
node server.js
```

Nach erfolgreichem Start sollten Sie eine Meldung sehen, dass der Server auf `http://localhost:3000` läuft.

## Verwendung

Nach dem Starten des Servers, können Sie eine GET Anfrage an `http://localhost:3000/api/jokes` senden, um einen zufälligen Programmierer-Witz zu generieren.

Der Server antwortet mit einem JSON-Objekt, welches den Schlüssen `joke` enthält. Hier ein Beispiel:

```json
{
 "joke": "Warum benutzen Programmierer keine Sonnencreme? Weil sie nicht wollen, dass ihre Codes verbrennen."
}
```

Jede Anfrage ruft einen neuen Witz hervor.

Anfragen an alle anderen Endpunkte außer `/api/jokes` führen zu einer 404-Antwort mit dem Body `Not Found`. 
