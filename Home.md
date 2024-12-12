# Dokumentation

## Übersicht
`server.js` ist ein einfacher HTTP-Server, der zufällige Witze aus einer festen Liste von Witzen zurückgibt, wenn die `/api/jokes`-Route mit einer GET-Anfrage aufgerufen wird.

## Verwendung

### Installation und Starten des Servers
Zunächst muss Node.js auf Ihrem Rechner installiert sein. Falls du Node.js noch nicht installiert hast, kannst du es von [hier](https://nodejs.org/) herunterladen und installieren. 

Sobald Node.js installiert ist, navigiere zu dem Verzeichnis, das die `server.js`-Datei enthält, in der Konsole oder Terminal. Du kannst den Server dann mit dem folgenden Befehl starten:
```bash
node server.js
```
Der Server sendet eine Meldung an die Konsole, die besagt, dass er auf Port 3000 hört.

### API Aufruf
Du kannst die API testen, indem du in deinem Webbrowser zur Adresse `http://localhost:3000/api/jokes` navigierst. Du solltest eine JSON-Antwort mit einem zufälligen Witz erhalten.

Alternativ kannst du auch ein HTTP-Clientwerkzeug wie [curl](https://curl.se/) oder [Postman](https://www.postman.com/) verwenden, um die GET-Anfrage zu senden. Hier ist, wie man das mit curl macht:
```bash
curl http://localhost:3000/api/jokes
```

### Fehlerbehandlung
Jeder Versuch, auf eine andere Route als `/api/jokes` zuzugreifen oder eine andere Methode als GET zu verwenden, führt zu einem HTTP-404-Fehler. Der Körper der Antwort enthält den Text "Not Found". 

## Anpassung
Die Witzliste und der Port, auf dem der Server lauscht, können angepasst werden. Ändere einfach die Werte in der `jokes`-Array oder der `PORT`-Variable in der `server.js`-Datei. Restart den Server, nachdem du Änderungen vorgenommen hast, damit deine Änderungen wirksam werden.
