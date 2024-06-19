"# Joke Server
Dieses Dokument behandelt die Verwendung des bereitgestellten Sourcecodes, der einen grundlegenden HTTP-Server implementiert, welcher zufällig ausgewählte Witze bei einer GET-Anfrage an die URL `http://localhost:3000/joke` zurückgibt.

## Installation

1. Installieren Sie [Node.js](https://nodejs.org/en/) auf Ihrem Computer.
2. Klone Sie das Repository oder laden Sie das Skript `index.js` herunter.
3. Navigieren Sie zu dem Ordner, der `index.js` enthält.

## Verwendung

Führen Sie das Skript mit Node.js aus, indem Sie folgenden Befehl in Ihrer Konsole eingeben:

```bash
node index.js
```

Der HTTP-Server wird daraufhin gestartet und ist standardmäßig auf Port 3000 konfiguriert, Sie können diesen Port jedoch an Ihre Bedürfnisse anpassen, indem Sie die **PORT** Variable in Zeile 22 ändern.

Nachdem Sie den Server gestartet haben, öffnen Sie Ihren Webbrowser und navigieren Sie zu `http://localhost:3000/joke`. Der Server wird Ihnen einen zufällig ausgewählten Witz aus der "jokes" Liste in Ihrer Konsole anzeigen.

Als Beispiel:

```
'Warum können Geister so schlecht lügen? Weil sie so leicht zu durchschauen sind.'
```

## Anpassung

Die Liste der Witze kann nach Belieben erweitert oder verändert werden. Fügen Sie einfach weitere Strings zur "jokes" Array hinzu oder ersetzen Sie die vorhandenen. Der Server wählt dann bei jeder Anfrage einen Witz aus dieser Liste. 

Bitte beachten Sie, dass alle anderen Anfragen, die nicht dem Pfad `/joke` oder der Methode `GET` entsprechen, mit einem `404 Nicht gefunden` Fehler beantwortet werden.

## Lizenz

Dieses Projekt ist lizenziert unter der MIT Lizenz. Für mehr Details sehen Sie bitte die LICENSE Datei ein."
