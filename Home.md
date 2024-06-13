# AI-Dev-Process-Sample Documentation

AI-Dev-Process-Sample ist ein einfacher Node.js-Server, der bei jedem Aufruf einen zufälligen Entwickler-Witz zurückgibt.


## Setup


### Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Node.js und npm auf Ihrem Computer installiert haben. Sie können diese über den folgenden Link herunterladen und installieren: [https://nodejs.org/](https://nodejs.org/)

### Installation

- Klonen Sie dieses Repository auf Ihren lokalen Computer oder laden Sie die Dateien herunter.
- Öffnen Sie ein Terminalfenster und navigieren Sie zum Projektverzeichnis.
- Führen Sie `npm install` aus, um die Abhängigkeiten zu installieren.


## Nutzung

- Starten Sie den Server, indem Sie `npm start` im Terminalfenster ausführen.
- Der Server läuft auf Port 3000. Sie können einen Witz abrufen, indem Sie `http://localhost:3000/joke` in einem Webbrowser öffnen oder mit einem HTTP-Client eine GET-Anfrage an die URL senden.

## Fehlerbehandlung

- Wenn Sie eine nicht unterstützte URL eingeben, sendet der Server eine 404-Fehlerantwort mit dem Text: 'Nur der Pfad /joke wird unterstützt. Bitte versuche es erneut mit diesem Pfad.' 

## Lizenz

Dieses Projekt ist lizenziert unter der ISC-Lizenz.
