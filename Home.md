# Dokumentation 

Dieses Dokument erklärt, wie Sie diesen Node.js-Server verwenden können, um einen einfachen HTTP-Server zu starten, der "Hello World" auf den Port 3000 liefert.

## Vorraussetzungen

Sie müssen [Node.js](https://nodejs.org/en/download/) auf Ihrem System installiert haben.

## Installation

Kopieren Sie den oben gegebenen Code und speichern Sie ihn in einer Datei namens `index.js`.

## Ausführung

Öffnen Sie eine Konsole, navigieren Sie zum Verzeichnis, in dem sich Ihre `index.js`-Datei befindet, und starten Sie den Server mit dem folgenden Befehl:

```bash
node index.js
```

Sie sollten folgende Ausgabe sehen:

```bash
Server running at http://localhost:3000/
```

## Verwendung

Öffnen Sie einen Webbrowser und gehen Sie zu `http://localhost:3000`. Sie sollten "Hello World" auf der Seite sehen.

## Anpassung

Um die Ausgabe zu ändern, ersetzen Sie `'Hello World'` in der `res.end('Hello World');` Zeile durch den gewünschten Text.

Um den Port zu ändern, auf dem der Server läuft, ändern Sie den Wert von `port` in der Zeile `const port = 3000;` auf den gewünschten Port.

Um den Content-Type zu ändern, ersetzen Sie `'text/plain'` in der `res.setHeader('Content-Type', 'text/plain');` Zeile durch den gewünschten MIME-Type. 

## Lizenz
Dieser Code ist unter der MIT-Lizenz lizenziert.
