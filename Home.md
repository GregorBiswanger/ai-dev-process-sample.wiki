# Dokumentation für `ai-dev-process-sample`

## Übersicht

Dieses Projekt stellt einen einfachen Webservice bereit, der zufällige Programmierer-Witze über eine HTTP-API ausliefert. Der Webservice wurde mit **Express.js** entwickelt und lauscht auf Port **3000**.

---

## Voraussetzung

- Node.js Version ab **18** (laut `package-lock.json` und `express` Engines)
- npm oder ein kompatibler Paketmanager (z.B. yarn, pnpm)

---

## Installation

1. Repository klonen:

   ```bash
   git clone https://github.com/GregorBiswanger/ai-dev-process-sample.git
   cd ai-dev-process-sample
   ```

2. Abhängigkeiten installieren:

   ```bash
   npm install
   ```

---

## Starten des Servers

Führe folgenden Befehl aus, um den Webservice zu starten:

```bash
node server.js
```

Der Server startet dann auf `http://localhost:3000` und gibt folgende Meldung in der Konsole aus:

```
Joke-Webservice läuft auf http://localhost:3000
```

---

## API Beschreibung

### Endpunkt: `/api/jokes`

- **Methode:** GET
- **Beschreibung:** Liefert einen zufälligen Programmierer-Witz zurück.
- **Antwort:** JSON-Objekt mit den folgenden Eigenschaften:

  | Schlüssel | Typ    | Beschreibung             |
  |-----------|--------|--------------------------|
  | `joke`   | String | Der zufällige Witztext   |

- **Beispiel:**

  Request:

  ```bash
  curl http://localhost:3000/api/jokes
  ```

  Response:

  ```json
  {
    "joke": "Warum benutzen Programmierer immer Brillen? Weil sie nicht C sharp sehen!"
  }
  ```

---

## Entwicklungs- und Wartungshinweise

- Die Witzliste ist im Array `jokes` in der Datei `server.js` definiert und kann dort erweitert oder geändert werden.
- Der Server verwendet Express Version 5.2.1.
- Der Server ist für einfache Demonstrationszwecke konzipiert und beinhaltet keine ausführlichen Fehlerbehandlungen oder komplexen Middleware-Funktionen.
- Für zukünftige Erweiterungen können weitere Routen oder Features in `server.js` hinzugefügt werden.

---

## Ignorierte Dateien

Das Projekt enthält eine `.gitignore`-Datei, welche folgende Dateien/Ordner vom Git-Tracking ausschließt:

- `node_modules/` (Abhängigkeiten)
- Logdateien wie `npm-debug.log*`, `yarn-debug.log*` etc.
- Build-Output Ordner (`dist/`, `build/`, `.next/`, `out/`)
- Coverage Ordner (`coverage/`)
- Umgebungsvariablen-Dateien (`.env`, `.env.*` außer `.env.example`)
- Betriebssystem- und Editor spezifische Dateien (`.DS_Store`, `.vscode/`, `.idea/`, `Thumbs.db`)
- Logs und Log-Dateien (`logs/`, `*.log`)

---

## Repository und Support

- **GitHub URL:** https://github.com/GregorBiswanger/ai-dev-process-sample
- **Issues:** https://github.com/GregorBiswanger/ai-dev-process-sample/issues

---

## Zusammenfassung

Dieses Projekt stellt einen minimalen Webservice bereit, der über einen API-Endpunkt `/api/jokes` einen zufälligen Witz zurückgibt. Die Nutzung ist einfach:

- Node.js Umgebung einrichten
- Abhängigkeiten installieren mit `npm install`
- Server starten mit `node server.js`
- API nutzen unter `http://localhost:3000/api/jokes`

Ideal als Beispiel für Express.js und einfache API-Entwicklung.
