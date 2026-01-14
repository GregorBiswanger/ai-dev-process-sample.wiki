# Dokumentation für das Projekt "ai-dev-process-sample"

Dieses Projekt stellt eine einfache Web-API zur Verfügung, die zufällige Witze liefert. Es basiert auf Node.js mit dem Express-Framework.

---

## Voraussetzungen

- Node.js in Version 18 oder höher (aufgrund der verwendeten Express-Version 5.2.1)
- npm (Node Package Manager)

---

## Installation

1. Repository klonen oder den Projektordner herunterladen.

2. Im Projektordner die Abhängigkeiten installieren:

```bash
npm install
```

---

## Verwendung / Starten der Anwendung

Starte den Server mit folgendem Befehl im Projektverzeichnis:

```bash
npm start
```

Dies führt das Skript `index.js` mit Node.js aus.

Der Express-Server startet auf dem Port 3000, sofern keine Umgebungsvariable `PORT` definiert ist.

---

## API Nutzung

### Endpoint

- `GET /api/jokes`

### Beschreibung

Diese Route gibt einen zufälligen Witz als JSON-Antwort zurück.

### Beispiel-Antwort

```json
{
  "joke": "Warum können Elefanten nicht fliegen? Weil sie zu schwer für den Flugzeugmodus sind!"
}
```

---

## Konfiguration

- Port kann über Umgebungsvariable `PORT` gesetzt werden, z.B.:

```bash
PORT=8080 npm start
```

---

## Sonstiges

- Die Anwendung verwendet ausschließlich die Abhängigkeit `express`.
- Die `.gitignore`-Datei sorgt dafür, dass typische Node.js- und Entwicklungsartefakte nicht mit in das Versionskontrollsystem übernommen werden.

---

## Weiterentwicklung / Tests

- Im aktuellen Zustand ist kein Testskript implementiert.
- Erweiterungen und Tests können in der Zukunft hinzugefügt werden.

---

## Hilfe & Support

- Fehler oder Fragen können im GitHub-Issue-Tracker gemeldet werden:
  [Issues des Projekts](https://github.com/GregorBiswanger/ai-dev-process-sample/issues)

---

## Lizenz

- Das Projekt verwendet die Lizenz: ISC

---

# Zusammenfassung

Das Projekt liefert einen simplen Express-Server, der über eine HTTP-GET-Anfrage zufällig ausgewählte Witze in JSON-Form ausgibt. Es eignet sich für den Einstieg in REST-APIs mit Node.js oder als Basis für humorvolle Webdienste.
