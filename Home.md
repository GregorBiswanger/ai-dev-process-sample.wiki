# Dokumentation zur Verwendung der Joke API mit Express

Dieses Projekt stellt eine einfache Web-API bereit, die zufällige Witze ausgibt. Die API wurde mit Node.js und Express entwickelt.

## Voraussetzungen

- Node.js in Version 18 oder höher (da Express 5.x diese Node-Version voraussetzt)
- npm oder ein kompatibler Package Manager

## Installation

1. **Abhängigkeiten installieren**

   Im Projektverzeichnis führen Sie folgenden Befehl aus:

   ```bash
   npm install
   ```

   Das installiert Express und alle erforderlichen Pakete laut `package-lock.json`.

## Start der API

Zum Starten des Servers führen Sie im Projektverzeichnis aus:

```bash
node index.js
```

Alternativ können Sie eine Umgebungsvariable `PORT` setzen, um den Port anzupassen, zum Beispiel:

```bash
PORT=8080 node index.js
```

Falls kein `PORT` gesetzt ist, wird standardmäßig Port `3000` verwendet.

Nach dem Start sieht man die Ausgabe im Terminal, z.B.:

```
Joke API läuft auf http://localhost:3000/api/jokes
```

## API Nutzung

### Endpunkt: `/api/jokes`

- **Methode:** `GET`
- **Beschreibung:** Liefert einen zufälligen Witz als JSON zurück.

### Beispiel Request

```http
GET http://localhost:3000/api/jokes
```

### Beispiel Response

```json
{
  "joke": "Warum ging der Pilz auf die Party? Weil er ein Champignon war!"
}
```

## .gitignore Erläuterung

Die `.gitignore` Datei enthält typische Ausschlussregeln für Node.js-Projekte, z.B.:

- `node_modules/` um Abhängigkeiten nicht in das Repository aufzunehmen
- Logdateien, temporäre Dateien und IDE-spezifische Ordner
- Build- und Coverage-Verzeichnisse
- Umgebungs-Konfigurationsdateien (`.env`), die sensible Daten enthalten können

## Zusammenfassung

Dieses Projekt stellt eine minimalistische Web-API bereit, die einen zufälligen Witz liefert. Der Aufbau ist einfach und eignet sich gut als Grundlage für Web API Tutorials oder als kleines Demo-Projekt.

### Kurzanleitung

1. Node.js installieren (>= 18)
2. `npm install`
3. `node index.js`
4. Im Browser oder per HTTP-Client die URL `http://localhost:3000/api/jokes` aufrufen
5. Erfolg: JSON mit zufälligem Witz erhalten

---

Bei Fragen oder Erweiterungswünschen kann die Projektstruktur leicht um weitere Endpunkte oder Funktionen ergänzt werden!
