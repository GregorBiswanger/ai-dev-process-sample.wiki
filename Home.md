# Dokumentation zur Verwendung des Projekts "ai-dev-process-sample"

Dieses Node.js-Projekt stellt mit Express eine einfache API bereit, die auf der Route `/api/jokes` zufällige Witze als JSON zurückgibt. Die folgenden Abschnitte beschreiben, wie du das Projekt installieren, ausführen und nutzen kannst.

---

## Voraussetzungen

- [Node.js](https://nodejs.org/) in Version 18 oder höher (Empfohlen, da einige Abhängigkeiten Node 18+ benötigen)
- `npm` (wird mit Node.js ausgeliefert)

---

## Installation

1. Repository klonen oder Dateien in ein Verzeichnis kopieren.

2. Im Projektverzeichnis die notwendigen Abhängigkeiten installieren:

```bash
npm install
```

Dies installiert Express und alle weiteren im `package-lock.json` spezifizierten Abhängigkeiten.

---

## Projektstruktur

```
.
├── app.js             # Hauptanwendung, startet den Express-Server
├── jokes.js           # Array mit vordefinierten Witzen
├── jokesRoute.js      # Route zur Auslieferung eines zufälligen Witzes
├── package.json       # Projektmetadaten und Dependencies
├── package-lock.json  # Lockdatei mit genauen Paketen und Versionen
└── .gitignore         # GIT Ignorier-Regeln
```

---

## Starten des Servers

Für den Start der Anwendung gibt es kein spezielles Start-Script in `package.json`, daher starte den Server direkt mit:

```bash
node app.js
```

Optional kannst du den Port über die Umgebungsvariable `PORT` anpassen, ansonsten läuft der Server standardmäßig auf Port 3000.

Beispiel für Port 8080:

```bash
PORT=8080 node app.js
```

Nach dem Start erscheint folgende Ausgabe in der Konsole:

```
Server läuft auf http://localhost:3000
```

---

## Verwendung der API

### Abruf eines zufälligen Witzes

Endpoint:

```
GET /api/jokes
```

Beispiel mit `curl`:

```bash
curl http://localhost:3000/api/jokes
```

Antwort (Beispiel):

```json
{
  "id": 4,
  "text": "Wie nennt man einen Bumerang, der nicht zurückkommt? Ein Stock."
}
```

Jeder Aufruf liefert einen zufälligen Witz aus dem Witze-Array.

---

## Entwicklung und Erweiterung

- Die Witze sind in der Datei `jokes.js` als Array hinterlegt und können dort erweitert oder angepasst werden.
- Die Logik für die API-Route befindet sich in `jokesRoute.js`. Hier kannst du weitere Endpunkte hinzufügen.
- Der Express-Server wird in `app.js` gestartet und kann beliebig erweitert werden, z.B. um weitere Middleware, Logging oder weitere Routen.

---

## Nützliche Befehle

- **Installieren der Abhängigkeiten**

  ```bash
  npm install
  ```

- **Server starten**

  ```bash
  node app.js
  ```

- **Server auf anderen Port starten**

  ```bash
  PORT=8080 node app.js
  ```

---

## Git & Versionskontrolle

Standard-Repository und Issues befinden sich unter:

- Repository: [https://github.com/GregorBiswanger/ai-dev-process-sample](https://github.com/GregorBiswanger/ai-dev-process-sample)
- Issues: [https://github.com/GregorBiswanger/ai-dev-process-sample/issues](https://github.com/GregorBiswanger/ai-dev-process-sample/issues)

`.gitignore` schließt Standard-Node.js-Dateien und Logs aus, um das Repository sauber zu halten (z.B. `node_modules/`, `.env`, `.log`-Dateien).

---

## Zusammenfassung

Dieses Projekt bietet eine einfache Express-API, die zufällige Witze zurückgibt. Ideal als Beispiel für den Aufbau einer REST-API mit Node.js und Express. Durch die klare Trennung in Routen und Daten (Witze) ist es einfach anpassbar und erweiterbar.

Bei Fragen und Problemen empfiehlt sich ein Blick in das Repository auf GitHub oder das Erstellen eines Issues.

---

**Viel Erfolg und Spaß mit der Witze-API!**
