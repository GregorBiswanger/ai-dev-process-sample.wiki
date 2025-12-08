# Dokumentation zur Joke API

Diese API stellt zufällige Programmierwitze über einen HTTP-Endpunkt bereit. 

---

## Schnellstart

### Voraussetzungen

- Node.js (Version 16 oder höher empfohlen)
- Ein Terminal/ Kommandozeile
- Internetzugang zum Herunterladen der Abhängigkeiten

### Installation

1. Repository klonen oder Projektdateien herunterladen.
2. Im Projektordner im Terminal folgenden Befehl ausführen, um die Abhängigkeiten zu installieren:

   ```bash
   npm install
   ```

### Starten der API

Im Projektordner die API mit folgendem Befehl starten:

```bash
node app.js
```

Standardmäßig läuft die API dann auf dem lokalen Port 3000.

---

## Verwendung der API

### Endpunkt

```
GET /api/jokes
```

- Gibt einen zufälligen Witz als JSON zurück.

### Beispiel Request

```bash
curl http://localhost:3000/api/jokes
```

### Beispiel Response

```json
{
  "joke": "Warum benutzen Programmierer keine Türme? Weil sie lieber Stacks verwenden!"
}
```

---

## Anpassung und Erweiterung

- Die Liste der Witze befindet sich in der Datei `jokes.js`. Hier können beliebig weitere Witze (in deutscher Sprache) als Array von Strings hinzugefügt oder geändert werden.
- Der Port kann über die Umgebungsvariable `PORT` konfiguriert werden, z.B.:

  ```bash
  PORT=8080 node app.js
  ```

- Mittels Express kann die API einfach um weitere Endpunkte ergänzt werden.

---

## .gitignore

Das Projekt enthält eine `.gitignore`-Datei, die Standard-Node.js-Abhängigkeiten, Logdateien, Editor-spezifische Ordner und andere temporäre Dateien vom Git-Repository ausschließt.

---

## Hinweise

- Die API hat keine Authentifizierung und sollte nur in gesicherten oder Entwicklungsszenarien genutzt werden.
- Es sind keine Tests implementiert. Ein Testskript ist als Platzhalter in `package.json` definiert.
- Für Anliegen und Fehler besteht eine Issue-Seite im GitHub-Repository:

  https://github.com/GregorBiswanger/ai-dev-process-sample/issues

---

## Zusammenfassung

Mit wenigen Schritten lässt sich die API starten und ein zufälliger Programmiererwitz über HTTP abrufen. Ideal als Beispielprojekt oder für Spaß-Integrationen in Entwickleranwendungen.

Für weitere Anpassungen erweitern Sie bitte den Witz-Array und passen die Express-Routen entsprechend an.
