# Dokumentation zur Verwendung der Jokes API

Diese Dokumentation erläutert, wie Sie die bereitgestellte `Jokes API` lokal starten und verwenden können.

---

## Übersicht

Die `Jokes API` ist ein kleines Node.js-basiertes Webservice, das zufällige Programmierer-Witze als JSON über eine HTTP-GET-Anfrage bereitstellt.

---

## Voraussetzungen

- **Node.js und npm**: Stellen Sie sicher, dass Node.js (Version 14 oder höher empfohlen) und npm auf Ihrem System installiert sind.  
  Überprüfen können Sie das mit:

  ```bash
  node -v
  npm -v
  ```

---

## Installation & Start der API

1. **Repository / Projektordner vorbereiten**

   Wechseln Sie in den Ordner, der die Datei `jokes-api.js` enthält.

2. **Abhängigkeiten installieren**

   Führen Sie folgenden Befehl aus, um die benötigten Node.js-Pakete (insbesondere Express) zu installieren:

   ```bash
   npm install
   ```

3. **API starten**

   Starten Sie den Server mit folgendem Befehl:

   ```bash
   node jokes-api.js
   ```

   Die Konsole sollte folgende Ausgabe zeigen:

   ```
   Joke API läuft auf http://localhost:3000/api/jokes
   ```

---

## Verwendung der API

- **Endpunkt**: `GET /api/jokes`

- **URL**: `http://localhost:3000/api/jokes`

- **Beschreibung**: Liefert einen zufällig ausgewählten Witz aus der vordefinierten Liste zurück.

- **Antwortformat**: JSON-Objekt mit zwei Feldern:

  ```json
  {
    "id": 1,
    "joke": "Warum können Programmierer keine Achterbahn fahren? Zu viele Loops!"
  }
  ```

---

## Beispiel: API-Aufruf mit `curl`

Führen Sie folgenden Befehl in einem Terminal aus, um einen Witz abzurufen:

```bash
curl http://localhost:3000/api/jokes
```

Mögliche Ausgabe:

```json
{
  "id": 4,
  "joke": "Ein SQL-Statement geht in eine Bar, fragt nach einem Drink. Der Barkeeper sagt: 'Sorry, wir servieren hier keine Joins.'"
}
```

---

## Hinweise

- Die API läuft standardmäßig auf Port **3000**. Möchten Sie einen anderen Port verwenden, passen Sie die Variable `port` in der Datei `jokes-api.js` an.

- Es werden beim Start keine Datenbanken oder weitere Services benötigt – alle Witze sind im Code enthalten.

- Die `.gitignore`-Datei ist so konfiguriert, dass gängige temporäre und Log-Dateien für Node.js-Projekte ignoriert werden.

---

## Erweiterungsmöglichkeiten

- Hinzufügen weiterer Endpunkte (z.B. `/api/jokes/:id` zum gezielten Abrufen eines Witzes nach ID).

- Integration einer persistente Datenquelle statt statischer Liste.

- Deployment auf einem Webserver oder in der Cloud.

---

Damit ist die Verwendung der Jokes API beschrieben. Viel Spaß beim Abrufen und Teilen der Programmier-Witze!
