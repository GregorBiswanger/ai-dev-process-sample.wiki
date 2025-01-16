# Verwendung der `server.js` Datei

Die `server.js` Datei ist ein einfacher HTTP Server, der auf Port 3000 läuft. Er liefert einen zufälligen Witz aus einer vordefinierten Liste, wenn ein GET-Request an `/api/jokes` gesendet wird.

## Voraussetzungen
Um diese Datei zu verwenden, benötigen Sie Node.js auf Ihrem System installiert. Wenn Sie Node.js nicht haben, können Sie es [hier herunterladen](https://nodejs.org/).

## Setup und Starten des Servers
Nachdem Sie Node.js installiert haben, navigieren Sie im Terminal zu dem Ordner, in dem sich die `server.js` Datei befindet. Starten Sie den Server, indem Sie Folgendes in Ihr Terminal eingeben: 

```sh
node server.js
```

Dies startet Ihren Server und Sie sollten den Output sehen: `Server läuft auf http://localhost:3000`. 

## Benutzung des Servers

Nachdem der Server gestartet wurde, können Sie einen GET-Request an `http://localhost:3000/api/jokes` senden, um einen zufälligen Witz zu erhalten. Sie können dies in Ihrem Browser tun oder mittels cURL Befehl im Terminal ausführen:

```sh
curl http://localhost:3000/api/jokes
```

Die Antwort wird ein JSON-Objekt sein, das so aussieht:

```json
{
 "joke": "Warum können Geister so schlecht lügen? Weil man durch sie hindurchsieht!"
}
```

### Fehlerbedingungen

Wenn Sie versuchen auf eine andere Route zuzugreifen, die nicht `/api/jokes` ist oder eine andere Methode als GET verwenden, wird der Server mit einer 404-Fehlermeldung und dem Text 'Not Found' antworten.
