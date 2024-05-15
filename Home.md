# Simple Joke Server

Dieses Python-Script stellt einen einfachen HTTP-Server bereit, der auf http://127.0.0.1:3000/ lauscht und im Zufallsprinzip programmierbezogene Witze ausgibt.

## Nutzung

Um diesen Server einzusetzen, benötigen Sie [Node.js](https://nodejs.org/) und npm. Wenn Sie diese nicht installiert haben, folgen Sie den Anweisungen auf der offiziellen Website, um sie auf Ihrem System zu installieren.

Sobald Sie Node.js und npm installiert haben, führen Sie die folgenden Schritte aus, um den Server zu starten:

1. Klone das Repository auf deinen lokalen Computer und navigiere in das Verzeichnis:

```
git clone https://github.com/your-repository-url.git
cd your-repository-name
```

2. Installieren Sie die notwendigen Abhängigkeiten:

```
npm install
```

3. Starten Sie den Server:

```
node index.js
```

Nachdem der Server erfolgreich gestartet wurde, sollten Sie die folgende Meldung in Ihrer Konsole sehen: `Server läuft auf http://127.0.0.1:3000/`.

Öffnen Sie einen Webbrowser und navigieren Sie zu http://127.0.0.1:3000/jokes, um einen zufälligen Witz zu erhalten. Wenn Sie stattdessen zu http://127.0.0.1:3000/ navigieren, erhalten Sie `Hello World\n`.

Bitte beachten Sie, dass der Server nur auf der lokalen Maschine zugänglich ist. Sollte der Zugriff von außerhalb gewünscht werden, müssen zusätzliche Maßnahmen (wie zum Beispiel Port Forwarding oder die Veränderung der IP-Adresse und Ports innerhalb des Skripts) vorgenommen werden.
