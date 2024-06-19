```
# Node.js HTTP-Server

Diese Dokumentation beschreibt, wie Sie einen einfachen HTTP-Server mit Node.js erstellen können. Der vorgegebene Quellcode in `./index.js` stellt einen minimalistischen HTTP-Server bereit, der beim Navigieren zur Serveradresse eine einfache Textantwort mit 'Hello World' sendet.

## Voraussetzungen

- Sie benötigen Node.js und npm auf Ihrem Rechner. Sie können diese von der [offiziellen Node.js Download-Seite](https://nodejs.org/en/download/) herunterladen und installieren.

## Einrichten und Ausführen des Servers

1. **Kopieren Sie den Quellcode:** Kopieren Sie den oben genannten Quellcode in eine neue Datei `index.js`.

2. **Installieren Sie die erforderlichen Abhängigkeiten:** Da der Code das `http`-Modul von Node.js verwendet und keine weiteren externen Module erforderlich sind, gibt es keine zusätzlichen Abhängigkeiten zu installieren.

3. **Starten Sie den Server:** Sie können den Server starten, indem Sie das Terminal öffnen, in das Verzeichnis wechseln, dass die `index.js`-Datei enthält und den folgenden Befehl eingeben:
 ```
 node index.js
 ```
 Nach erfolgreichem Start sollte in der Konsole eine Meldung angezeigt werden, die besagt: 
 ```
 Server läuft auf http://localhost:3000/
 ```
 
4. **Testen Sie den Server:** Öffnen Sie einen Webbrowser Ihrer Wahl und navigieren Sie zu `http://localhost:3000/`. Sie sollten eine Seite sehen, die 'Hello World' enthält.

## Anpassungen des Servers

- **Änderung des Port-Nummers:** Die Serverportnummer ist standardmäßig auf `3000` eingestellt. Sie können sie ändern, indem Sie den Wert der Konstanten `PORT` im Code ändern.

- **Anpassung der Serverantwort:** Die Serverantwort ist standardmäßig 'Hello World'. Sie können sie ändern, indem Sie den String in der `res.end()`-Methode ändern.
```
