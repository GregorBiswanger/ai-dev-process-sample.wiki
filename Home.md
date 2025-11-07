# Joke API

Dieses Projekt stellt eine kleine Server-Anwendung dar, die Witze über eine REST-Endpunkt ausgibt. Jeder Aufruf liefert dabei einen zufälligen Witz aus einem vordefinierten Array. 

Das Projekt verwendet [Express.js](http://expressjs.com), eine leistungsstarke Webanwendungsumgebung für Node.js.

## Installation
Um das Projekt zu installieren und den Server zu starten, befolgen Sie bitte die nachstehenden Anweisungen:

1. Klone dieses Repository in das gewünschte Verzeichnis auf deinem Rechner:

 ```sh
 git clone https://github.com/USERNAME/REPOSITORY.git
 ```

2. Installiere alle notwendigen Abhängigkeiten via npm (Node-Paket-Manager):

 ```sh
 cd REPOSITORY
 npm install
 ```

3. Starte den Server:

 ```sh
 node server.js
 ```

Nach erfolgreichem Start sollte sich in der Konsole folgende Meldung anzeigen: `Joke API läuft auf http://localhost:PORT/api/jokes`

## Nutzung
Öffne einen Browser oder ein Tool zur API-Abfrage (z.B: [Postman](https://www.postman.com)), und navigiere zur URL `http://localhost:PORT/api/jokes`.

Jeder Aufruf dieser URL über `GET` gibt einen JSON-Objekt aus, welcher einen zufälligen Witz aus dem Array `jokes` enthält. Die Struktur des JSON-Objekts sieht wie folgt aus: 

```json
{
 "joke": "Der ausgewählte Witz."
}
```

## .gitignore
Die `.gitignore` Datei enthält eine Auflistung von Datei- und Verzeichnispfaden, die von Git ignoriert werden sollen. Dies sind vorwiegend temporäre Dateien, Protokolldateien, Debug-Informationen, Installationsverzeichnisse von Drittanbietertools und Dateien, die vertrauliche Informationen enthalten könnten (wie die `.env` Dateien).

## Dependencies
Das Projekt verwendet `express` als einzige Abhängigkeit, welche in der `package.json` Datei aufgeführt ist. 

Beachte, bitte, dass du `node` und `npm` auf deinem Rechner installiert haben musst, um diese Anwendung auszuführen.
