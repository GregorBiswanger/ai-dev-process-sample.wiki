# Index.js Dokumentation

Dieser Sourcecode ist eine einfache Node.js Anwendung, die einen HTTP-Server auf localhost-Adresse `127.0.0.1` und Port `3000` initialisiert und beim Zugriff auf diesen Server "Hello World" in plain Text ausgibt.

## Nutzung

Um diesen Code zu nutzen, befolgen Sie bitte die folgenden Schritte:

1. Stellen Sie sicher, dass [Node.js](https://nodejs.org/) auf Ihrem Computer installiert ist.
2. Speichern Sie den gegebenen Sourcecode in einer Datei namens `index.js` in einem Verzeichnis Ihrer Wahl.
3. Öffnen Sie eine Kommandozeile (cmd, Terminal etc.) und navigieren Sie in das Verzeichnis, in dem sich die `index.js`-Datei befindet.
4. Führen Sie den Befehl `node index.js` aus. Der Server läuft nun und Sie sollten die Ausgabe sehen: 'Server läuft auf http://127.0.0.1:3000/'.
5. Öffnen Sie einen Webbrowser und geben Sie `http://127.0.0.1:3000` in die Adressleiste ein, um die Ausgabe 'Hello World' zu sehen.

## Code-Anpassungen

Wenn Sie den Code an Ihre Bedürfnisse anpassen möchten, können Sie Folgendes ändern:

- **Response Message**: Ändern Sie den String `'Hello World\\n'` in `response.end('Hello World\\n');` zu Ihrer gewünschten Antwortnachricht.
- **Response Type**: Ändern Sie `'text/plain'` in `response.setHeader('Content-Type', 'text/plain');` zu Ihrem gewünschten Inhaltstyp.
- **Server Port und Host**: Ändern Sie `3000` und `'127.0.0.1'` in `server.listen(3000, '127.0.0.1', ...);` zu Ihrem gewünschten Port und Host.

# Wichtig

Bitte beachten Sie, dass dies ein sehr einfacher HTTP-Server ist und nicht für die Produktion geeignet ist. Es fehlen viele für robuste Webanwendungen notwendige Merkmale wie Fehlerbehandlung, Routing, SSL-Unterstützung usw. Der Zweck dieses Servers ist hauptsächlich das Lernen und Testen.
