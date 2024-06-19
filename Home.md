# Developer Jokes Server

Dies ist eine einfache Node.js-Anwendung, die mithilfe des http-Moduls einen Server erstellt. Die Anwendung liefert einen zufälligen developer joke zurück, wenn sie unter dem Pfad `/jokes` aufgerufen wird. Bei allen anderen Pfaden liefert sie den Standardtext "Hello World" zurück.

## Einrichtung

1. Installieren Sie [Node.js](https://nodejs.org/en/download/). 

2. Klonen Sie dieses Repository: `git clone repository_url`

3. Wechseln Sie in das Repository: `cd repository_directory`

4. Starten Sie den Server mit `node index.js`

### So verwenden Sie es

Wenn der Server läuft, öffnen Sie Ihren Webbrowser und navigieren Sie zu:

```plaintext
http://localhost:3000/jokes
```
Um einen zufälligen developer joke zu erhalten. Wenn Sie zu irgendeinem anderen Pfad navigieren, zum Beispiel:
```plaintext
http://localhost:3000/
```
erhalten Sie die Standardnachricht "Hello World".

## Konfiguration

Die portbezogene Konfiguration kann in der Datei `index.js` geändert werden:

```javascript
const PORT = 3000;
```
Ändern Sie einfach die Portnummer 3000 auf den gewünschten Port.

## Wie es funktioniert

Die Anwendung verwendet das http-Modul, um einen Server zu erstellen, der auf HTTP-GET-Anfragen reagiert. Bei Anfragen an den Pfad '/jokes' wählt der Server einen zufälligen Joke aus dem Jokes-Array aus und gibt ihn zurück. Bei allen anderen Anfragen gibt er den Standardtext "Hello World" zurück.
