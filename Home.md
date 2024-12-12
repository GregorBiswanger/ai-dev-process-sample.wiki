# Server.js Dokumentation

Der `server.js`-Code startet einen HTTP-Server auf dem Port 3000 und stellt eine API zur Verfügung, die einen zufälligen Witz aus einer vorgegebenen Liste zurückgibt.

## Verwendung

### Installation 

Dieser Code benötigt Node.js. Stellen Sie sicher, dass Sie Node.js und npm (Node Package Manager) auf Ihrem System installiert haben. 

In Ihrem Terminal, navigieren Sie zu dem Verzeichnis, das den `server.js`-Code enthält und führen den folgenden Befehl aus: 

```
npm install http
```

Dieser Befehl installiert das `http`-Modul, das für die Ausführung dieses Codes benötigt wird.


### Starten des Servers 

Führen Sie diesen Befehl in Ihrem Terminal aus, um den Server zu starten:

```
node server.js
```

Nach dem Ausführen dieses Befehls sollte eine Meldung ähnlich der folgenden angezeigt werden: 

```
Server läuft auf http://localhost:3000
```


### API-Endpoint 

Der Server bietet einen einzigen API-Endpunkt:

```
GET /api/jokes
```

Dieser Endpunkt gibt einen zufälligen Witz aus der definierten Liste von Witzen zurück als JSON-Objekt zurück. 

Ein Beispiel für eine erfolgreiche Antwort ist:

```json
{
 "joke": "Warum können Programmierer keine guten Gärtner sein? Weil sie immer nur Bugs finden!"
}
```

Wenn eine unbekannte Route oder Methode angefordert wird, gibt der Server eine 404-Fehlermeldung mit dem Text 'Not Found' zurück.
