# JavaScript HTTP Server Dokumentation

Das vorgestellte Skript (`index.js`) ist ein einfacher httpserver, erzeugt mit dem eingebauten "http" Modul von Node.js. Das Skript gibt den Inhalt `'Hello World'` auf der Webseite aus und hört auf dem Port, der in der Umgebungsvariable `PORT` festgelegt ist. Wenn keine solche Variable vorhanden ist, wird stattdessen Port `3000` verwendet.

## Voraussetzungen

1. Installieren Sie Node.js, falls es nicht bereits auf Ihrem System installiert ist. Anleitungen zur Installation auf verschiedenen Betriebssystemen finden Sie auf der [offiziellen Website](https://nodejs.org/).

2. (Optional) Wenn Sie einen anderen Port als Port `3000` verwenden möchten, richten Sie eine Umgebungsvariable `PORT` mit dem gewünschten Port ein.

## Verwendung

Führen Sie die folgenden Schritte aus, um den Server zu starten:

1. Öffnen Sie ein Terminalfenster.
2. Navigieren Sie zum Verzeichnis, in dem die `index.js`-Datei gespeichert ist.
3. Geben Sie den folgenden Befehl ein und drücken Sie Enter: `node index.js`
4. Sie sollten die Nachricht "Server läuft auf Port 3000" (oder auf dem von Ihnen gewählten Port) sehen.
5. Der Server ist jetzt betriebsbereit. Sie können auf den Server zugreifen, indem Sie `http://localhost:3000` (oder den von Ihnen gewählten Port) in einen Webbrowser eingeben. Sie sollten die Nachricht "Hello World" sehen.

## Fehlerbehandlung

Das Skript beinhaltet bereits eine einfache Fehlerbehandlung. Sollte ein Fehler während des Auslieferungsprozesses der Seite auftreten, gibt das Skript die Nachricht 'Internal Server Error' zurück. Details zum Fehler werden im Konsolenfenster angezeigt. 

Wenn etwas schief geht, überprüfen Sie bitte die Konsolenausgabe auf Fehlerdetails. Zum Debuggen des Servers können Sie auch ein Node.js-Debugging-Tool verwenden.
