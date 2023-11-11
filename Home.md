# JS HTTP Server Dokumentation

Diese Dokumentation zeigt, wie der bereitgestellte Node.js-HTTP-Server in `./index.js` verwendet werden kann.

## Anforderungen

Dieser HTTP-Server ist in [Node.js](https://nodejs.org/en/) geschrieben und erfordert daher Node.js auf Ihrem System. Um Node.js zu installieren, können Sie es direkt von der offiziellen Webseite herunterladen und installieren.

## Verwendung
Um diesen HTTP-Server zu verwenden, navigieren Sie zu dem Ordner, in dem sich die `index.js` befindet und führen Sie den folgenden Befehl in der Befehlszeile/Terminal aus:

```
node index.js mit diesem Befehl
```

Ihr Server läuft nun lokal auf Port 3000. Öffnen Sie einen Webbrowser und geben Sie `http://localhost:3000/` ein, um eine JSON-Antwort mit der Nachricht `"Hello World"` zu erhalten.

Dieser Server behandelt nur GET-Anfragen. Für jede andere Methode erhalten Sie eine Antwort mit dem Fehlercode 400 und der Nachricht `"Invalid request method.\n"`.

## Fehlersuche
Bei unerwarteten Fehlern stoppt der Server und gibt den Fehler in der Konsole aus. Der Prozess wird mit dem Statuscode 1 beendet, der auf einen allgemeinen Fehler hinweist.

## Anpassungen
Bitte ändern Sie den `SERVER_PORT` konstanten Wert, um den Port zu ändern, auf dem der Server laufen soll. Passen Sie die `handleIncomingRequest` Funktion an, um Ihre eigene Logik für die Serverantwort zu implementieren.
