# Node.js HTTP Server

Dieses Projekt beinhaltet einen einfachen HTTP-Server, der auf `localhost:3000` läuft und auf Anfragen mit einem 200 HTTP Status Code antwortet. 

Dieses Dokument zeigt, wie dieser Code verwendet werden kann.

## Voraussetzungen

- [Node.js](https://nodejs.org/en/) muss auf Ihrem System installiert sein.

## Installation

1. Klonen Sie dieses Repository oder laden Sie es auf Ihren Computer herunter.
2. Navigieren Sie zum Ordner des Projekts in Ihrer Kommandozeile oder Ihrem Terminal.
3. Führen Sie die Datei `index.js` aus, indem Sie den folgenden Befehl eingeben:

```bash
node index.js
```

Ihr Server ist jetzt erreichbar under `http://localhost:3000/`

## Nutzung

Senden Sie HTTP-Anfragen an `http://localhost:3000/`. Die Antwort des Servers wird immer ein 200 HTTP Status Code sein, was bedeutet "OK".

## Konfiguration

Sie können die Port-Nummer und den Host des Servers ändern, indem Sie die entsprechenden Parameter in der `server.listen()` Funktion in der Datei `index.js` anpassen. Derzeit ist der Host auf 'localhost' und der Port auf 3000 gesetzt. Wenn Sie beispielsweise den Server über den Port 8080 laufen lassen möchten, ändern Sie die `server.listen()` Funktion wie folgt:

```javascript
server.listen(8080, 'localhost', () => {
console.log('Server running at http://localhost:8080/');
});
```

Nachdem Sie die Änderungen vorgenommen und die Datei gespeichert haben, müssen Sie den Server neu starten, um die Änderungen wirksam zu machen. 

Stoppen Sie den Server in der Kommandozeile oder im Terminal, indem Sie `CTRL + C` drücken, und starten Sie ihn dann erneut, indem Sie `node index.js` eingeben.
