# Joke API Dokumentation

## Übersicht

Die Joke API ist eine einfache HTTP-API, die zufällige Witze bereitstellt. Sie wurde mit Node.js und Express.js implementiert und liefert bei jedem Aufruf eines bestimmten Endpunkts einen zufälligen Witz im JSON-Format.

---

## Installation

1. Repository klonen oder Quellcode herunterladen.
2. Node.js (Version 14 oder höher empfohlen) installieren.
3. Abhängigkeiten installieren:

```bash
npm install
```

---

## Nutzung

### API starten

Um die API lokal zu starten, führe folgenden Befehl im Projektverzeichnis aus:

```bash
npm start
```

Standardmäßig läuft die API auf Port `3000`. Der Port kann durch die Umgebungsvariable `PORT` überschrieben werden, z.B.:

```bash
PORT=5000 npm start
```

### API Endpoint

#### Zufälligen Witz abfragen

- URL: `/api/jokes`
- Methode: `GET`
- Antwort: JSON-Objekt mit einem einzelnen Witz.

##### Beispiel Anfrage

```bash
curl http://localhost:3000/api/jokes
```

##### Beispiel Antwort

```json
{
  "joke": "Warum können Elefanten nicht fliegen? Weil sie zu schwer für den Flugzeugmodus sind!"
}
```

Jedes Aufrufen des Endpunkts liefert einen zufälligen Witz aus der internen Sammlung.

---

## Entwicklung & Anpassung

- Die Liste der Witze befindet sich direkt in der Datei `app.js` im Array `jokes`.
- Um eigene Witze hinzuzufügen oder bestehende zu ändern, kann dieses Array bearbeitet werden.
- Die API ist bewusst simpel gehalten und kann beliebig erweitert werden (z.B. weitere Endpunkte, Datenbankanbindung, Kategorien usw.).

---

## Sonstiges

- Das Projekt nutzt `express` als Webserver-Framework, welches in den `dependencies` deklariert ist.
- Die `.gitignore` Datei sorgt dafür, dass keine unnötigen Dateien (Node-Module, Logs, IDE-Settings etc.) in das Git-Repository gelangen.

---

## Zusammenfassung

- Starte die API mittels `npm start`.
- Rufe mit `GET /api/jokes` einen zufälligen Witz ab.
- Optional kann der Port über die `PORT` Umgebungsvariable angepasst werden.
- Die Witz-Sammlung kann durch Bearbeiten des `jokes` Arrays in `app.js` erweitert oder geändert werden.

Bei Fragen oder Erweiterungswünschen kann die Basis leicht weiterentwickelt werden.
