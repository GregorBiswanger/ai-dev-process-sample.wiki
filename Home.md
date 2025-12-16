# Dokumentation zur Verwendung der Joke API mit Express.js

Dieses Projekt stellt eine einfache HTTP-API bereit, die zufällige Witze über einen Endpunkt liefert. Die API basiert auf Node.js und dem Express-Framework.

---

## Voraussetzungen

- Node.js (in Version 18 oder neuer empfohlen, da Express 5.x dies voraussetzt)
- npm oder ein kompatibler Paketmanager

---

## Installation

1. Repository/Projektverzeichnis klonen oder lokal bereitstellen.
2. Abhängigkeiten installieren:

```bash
npm install
```

Dies installiert Express und seine Abhängigkeiten gemäß der `package-lock.json`.

---

## Starten der API

Im Projektverzeichnis folgenden Befehl ausführen:

```bash
node app.js
```

Anschließend läuft ein HTTP-Server auf Port 3000. In der Konsole wird folgende Meldung angezeigt:

```
Joke API läuft auf http://localhost:3000
```

---

## API-Endpunkt

### GET `/api/jokes`

- Liefert einen zufälligen Witz als JSON zurück.
- Antwortformat:

```json
{
  "joke": "Ein zufälliger Witz als String"
}
```

### Beispiel mit `curl`:

```bash
curl http://localhost:3000/api/jokes
```

Mögliche Ausgabe:

```json
{
  "joke": "Warum können Elefanten nicht fliegen? Weil sie zu schwer für den Flugzeugmodus sind!"
}
```

---

## Weiterentwicklung / Anpassungen

- Weitere Witze können in der `app.js` im Array `jokes` hinzugefügt oder geändert werden.
- Portnummer kann bei Bedarf in der Variable `port` (aktuell 3000) angepasst werden.
- Zusätzliche Endpunkte oder Middleware können in `app.js` ergänzt werden.

---

## Hinweise

- Der Server unterstützt nur GET-Anfragen an den definierten Endpunkt.
- Es ist keine Datenbank angebunden, die Witze sind statisch im Sourcecode definiert.
- Die `.gitignore` sorgt dafür, dass keine `node_modules` oder temporären Dateien ins Git-Repository gelangen.

---

## Zusammenfassung

Diese API ist eine einfache Express.js-Anwendung zur Auslieferung zufälliger Witze. Sie eignet sich als Demo oder Grundlage für weiterführende Projekte mit HTTP-APIs in Node.js. Einfach installieren, starten und über den HTTP-Endpunkt Witze abrufen!
