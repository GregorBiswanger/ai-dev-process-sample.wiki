# Dokumentation zur Verwendung des Joke HTTP API Services

Dieser Service stellt eine minimalistische HTTP API bereit, die zufällig Witze (Jokes) über einen HTTP-Endpoint zurückliefert. Die API ist mit Node.js und Express.js umgesetzt.

---

## Voraussetzungen

- Node.js (Version 18 oder höher empfohlen)
- npm (Node Package Manager)

---

## Installation und Start

1. Clone das Repository oder lade den Sourcecode herunter.
2. Navigiere im Terminal in das Projektverzeichnis.
3. Installiere die Abhängigkeiten mit:

   ```bash
   npm install
   ```

4. Starte den Server:

   ```bash
   npm start
   ```

   Alternativ zum Entwickeln kann der Service mit automatischem Neustart bei Änderungen gestartet werden:

   ```bash
   npm run dev
   ```

---

## Server Details

- Standardmäßig läuft der Server auf Port `3000`.
- Der Port kann auch durch die Umgebungsvariable `PORT` überschrieben werden, z.B.:

  ```bash
  PORT=8080 npm start
  ```

---

## Verfügbare API Endpoints

### GET `/api/jokes`

- **Beschreibung:** Liefert einen zufälligen Witz als JSON.
- **Antwortformat:**

  ```json
  {
    "id": <nummer>,
    "joke": "<witz-text>"
  }
  ```

- **Beispiel Antwort:**

  ```json
  {
    "id": 4,
    "joke": "Treffen sich zwei Parallelgeraden. Sagt die eine: Wir sehen uns in der Unendlichkeit."
  }
  ```

---

## Verwendung

1. Starte die API wie oben beschrieben.
2. Rufe den Endpoint über einen Browser, curl, Postman oder einen HTTP-Client auf:

   ```bash
   curl http://localhost:3000/api/jokes
   ```

3. Du erhältst als Antwort einen zufälligen Witz im JSON-Format.

---

## Fehlerbehandlung

- Die API ist minimal gehalten und liefert bei Anforderungen an `/api/jokes` immer HTTP-Status `200` mit einem Witz.
- Andere Endpoints sind nicht definiert und liefern entsprechende 404-Fehler vom Express-Server.

---

## Erweiterung

- Weitere Endpoints können ergänzt werden.
- Die Witz-Liste ist im Code als `jokes` Array definiert und kann durch Modifikation in `server.js` angepasst werden.

---

## Lizenz & Support

- Lizenz: ISC
- Repository & Issues: [GitHub ai-dev-process-sample](https://github.com/GregorBiswanger/ai-dev-process-sample)
- Bugs und Feature Requests können im GitHub Issues Bereich gemeldet werden.

---

## Zusammenfassung

Dieses API-Projekt ermöglicht es, einfach und schnell eine HTTP REST API bereitzustellen, die zufällige Witze liefert. Es eignet sich als Beispiel für Express.js APIs oder als Basis für Spaß-Anwendungen.

---
