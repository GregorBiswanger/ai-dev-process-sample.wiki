# Joke Web-App Dokumentation

Die Joke Web-App ist eine einfache Webanwendung, die zufällige Witze anzeigt, wenn der Nutzer auf den "Nächster Joke" Button klickt.

## Voraussetzungen

- Node.js und npm installiert
- Basiswissen in HTML, CSS, und JavaScript

## Installation

1. Klone das Repository auf deinen lokalen Rechner und navigiere in das Verzeichnis:

 ```
 git clone https://github.com/user/joke-web-app.git
 cd joke-web-app
 ```

2. Installiere die benötigten npm Pakete:

 ```
 npm install
 ```

## Benutzung

Um die Anwendung starten, führe den folgenden Befehl im Terminal aus:

 ```
 npm start
 ```

Daraufhin startet der Server und die Anwendung ist unter `http://localhost:3000` erreichbar. Die Witze werden aus einer festgelegten Liste von Witzen im `server.js` zufällig ausgewählt und angezeigt.

## Anpassen

Die Homepage der Anwendung kann in der `./public/index.html` Datei verändert werden. Dort können Sie HTML und CSS Regelungen anwenden, um das Design nach Ihren eigenen Vorstellungen anzupassen. 

Die Liste von Witzen befindet sich im `server.js` Datei und können beliebig erweitert oder verändert werden. Der Pfad `/api/jokes` liefert einen zufälligen Witz, wenn eine HTTP GET Anfrage erstellt wird.

## Ignorierte Dateien

Ignorierte Dateien und Verzeichnisse sind in der `.gitignore` Datei spezifiziert. Darunter gehören log Dateien, Node.js Abhängigkeiten, IDE spezifische Dateien und Umgebungsvariablen.
Die `dist/` und `build/` Verzeichnisse sind für den Output vom Projektaufbau und werden auch ignoriert.

## Verfügbare npm Befehle

Im `package.json` befinden sich konfigurierte Skripte für npm. Aktuell gibt es nur das `start` Skript, welche den `server.js` startet. 

 ```
 npm start
 ```

Kontaktieren Sie gerne den Entwickler für Anregungen oder Probleme.
