# Node.js-Server Anwendungs-Dokumentation

Der folgende Leitfaden zeigt, wie Sie den in `./server.js` definierten Node.js-Server starten können.

## Voraussetzungen
Bevor Sie starten, stellen Sie sicher, dass Sie Node.js und npm auf Ihrem System installiert haben. Wenn Sie nicht sicher sind, wie Sie dies machen können, folgen Sie den Anweisungen auf der offiziellen [Node.js-Website](https://nodejs.org/).

## Get Started
Befolgen Sie diese Schritte, um den Server zu starten:

1. Navigieren Sie im Terminal oder in der Befehlszeile zu dem Verzeichnis, in dem sich die `./server.js`-Datei befindet. Sie können dies tun, indem Sie den folgenden Befehl eingeben:

 ```
 cd /path/to/server/directory
 ```

 Stellen Sie sicher, dass Sie den Platzhalter `/path/to/server/directory` durch den tatsächlichen Pfad zum Verzeichnis Ihrer `./server.js`-Datei ersetzen.

2. Geben Sie zum Starten des Servers den folgenden Befehl ein:

 ```
 node server.js
 ```

Wenn der Server erfolgreich startet, wird die folgende Ausgabe in der Konsole angezeigt:

```
Server running at http://127.0.0.1:3000/
```

Um sicherzustellen, dass der Server läuft und die Anforderungen korrekt verarbeitet, können Sie Ihren Webbrowser öffnen und zu `http://127.0.0.1:3000/` gehen. Sie sollten eine Seite sehen, die "Hello World" anzeigt.

## Konfiguration
In der aktuellen Konfiguration läuft der Server auf dem localhost (`127.0.0.1`) unter dem Port `3000`. Wenn Sie diese Einstellungen ändern möchten, ändern Sie die Werte der Variablen `hostname` und `port` in der `server.js`-Datei.

## Unterstützung
Für weitere Informationen oder Unterstützung können Sie die [Node.js-Dokumentation](https://nodejs.org/en/docs/) zu überprüfen oder ein Problem in diesem Repository zu melden.
