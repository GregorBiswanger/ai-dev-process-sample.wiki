# MyNodeServer Documentation

## Overview

Der `server.js` ist ein einfacher HTTP-Server, der in Node.js programmiert ist. Wenn der Server ausgeführt wird, hört er auf Anfragen an der Adresse `127.0.0.1` (localhost) und am Port `3000`. Bei jedem eingehenden Request antwortet der Server mit dem Text (Content-Type: 'text/plain') "Hello World".

## Installation

Bevor Sie loslegen können, stellen Sie sicher, dass Node.js auf Ihrem System installiert ist. Falls nicht, besuchen Sie die [Node.js Website](https://nodejs.org/de/download/) und laden Sie den passenden Installer für Ihr System herunter und installieren ihn.

## Nutzung

### Schritt 1: Datei holen

Kopieren Sie die Datei `server.js` in Ihr Arbeitsverzeichnis.

### Schritt 2: Server ausführen

Öffnen Sie eine Terminalinstanz (Kommandozeile), navigieren Sie in das Verzeichnis, in welchem sich Ihre `server.js`-Datei befindet und führen Sie folgende Eingabe aus:

```sh
node server.js
```

Ihr Server ist nun online und Sie sollten folgende Ausgabe im Terminal sehen:

```sh
Server running at http://127.0.0.1:3000/
```

### Schritt 3: Server testen

Öffnen Sie einen Webbrowser und geben Sie die URL `http://127.0.0.1:3000/` ein.
Sie sollten jetzt eine Seite sehen, die "Hello World" anzeigt.

**Hinweis**: Sie können den Server anpassen, indem Sie den Port ändern (Standard ist 3000) und die Nachricht, die vom Server gesendet wird ('Hello World'), ändern.

## Fehlerbehebung

Falls Sie Probleme bei der Ausführung des Servers haben, stellen Sie sicher, dass Port 3000 auf Ihrem Gerät verfügbar ist und von keiner anderen Anwendung benutzt wird. 

Beachten Sie bitte auch, dass Node.js ordnungsgemäß installiert ist und dass der Befehl `node` in Ihrem Terminal verfügbar ist. 

## Lizenz

Dieses Projekt ist unter der MIT Lizenz lizenziert.
