# Dokumentation zur Verwendung der Joke-API

Dieses Projekt stellt eine einfache REST API zur Verfügung, die zufällig einen Witz aus einer vordefinierten Liste zurückgibt. Die API basiert auf Node.js und dem Framework Express.

---

## Voraussetzungen

- Node.js (empfohlen Version 14 oder höher)
- npm (Node Package Manager)

---

## Installation

1. Repository klonen oder Dateien herunterladen.
2. Im Projektverzeichnis folgende Befehle ausführen:

```bash
npm install
```

Dadurch werden alle benötigten Abhängigkeiten wie Express und Nodemon installiert.

---

## Starten der API

- Um den Server einmalig zu starten:

```bash
npm start
```

Dies startet den Express-Webserver und macht die API unter `http://localhost:3000/api/jokes` verfügbar.

- Um den Server im Entwicklungsmodus mit automatischem Neustart bei Änderungen zu starten:

```bash
npm run dev
```

Voraussetzung: Nodemon ist installiert und wird verwendet, um den Server bei Fileänderungen neu zu starten.

---

## API-Endpunkte

### GET `/api/jokes`

- Liefert einen zufälligen Witz im JSON-Format zurück.
- Beispiel Response:

```json
{
  "id": 3,
  "joke": "Warum können Geister so schlecht lügen? Weil man durch sie hindurchsieht!"
}
```

---

## Struktur

- `src/server.js`: Hauptdatei, startet den Express-Server und bindet die Routen ein.
- `src/routes/jokes.js`: Definiert die API-Route für `/api/jokes` und liefert eine zufällige Antwort.
- `src/jokes.js`: Enthält ein Array mit 10 vordefinierten Witzen.
- `package.json`: Definiert Scripts und Abhängigkeiten.
- `package-lock.json`: Sperrt die Versionen der Node-Module.
- `.gitignore`: Ignoriert Node_Modules und andere temporäre Dateien im Git.

---

## Anpassungen und Erweiterungen

- Zusätzliche Witze können in der Datei `src/jokes.js` eingefügt werden.
- Neue Endpunkte können unter `src/routes/` hinzugefügt und in `server.js` eingebunden werden.
- Der Port kann über die Umgebungsvariable `PORT` passend zur Umgebung angepasst werden.

---

## Tipps

- Für lokale Entwicklung empfiehlt sich das `dev`-Script, damit der Server automatisch bei Quellcodeänderungen neu startet.
- Der Basis-URL-Pfad `/api` kann in `server.js` bei der Router-Einbindung geändert werden, falls eine andere API-Struktur gewünscht ist.

---

## Beispiel: Nutzung per curl

```bash
curl http://localhost:3000/api/jokes
```

---

Bei Fragen oder Problemen kann die API-Implementierung leicht im `src`-Verzeichnis nachvollzogen und erweitert werden. Viel Spaß mit der Joke-API!
