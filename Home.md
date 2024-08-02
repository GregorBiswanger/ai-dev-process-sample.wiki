# server.js Dokumentation (Benutzerführung)
Das bereitgestellte Source-Code-File (server.js) ist ein Node.js-Server, der auf Port 3000 auf dem localhost (127.0.0.1) läuft und Programmierwitze erzeugt oder 'Hello World' ausgibt, je nachdem, welcher Endpunkt aufgerufen wird.

## Setup

1. Stellen Sie sicher, dass Node.js auf Ihrem Computer installiert ist. Sie können es [hier](https://nodejs.org) herunterladen.
2. Laden Sie die Datei server.js herunter und speichern Sie sie in einem geeigneten Verzeichnis.
3. Öffnen Sie eine Konsole oder ein Terminal.
4. Wechseln Sie in das Verzeichnis, in dem Sie die Datei server.js abgelegt haben (z.B. `cd /Pfad/zum/Verzeichnis`).
5. Starten Sie den Server mit diesem Befehl: `node server.js`.
6. Ihre Konsole sollte nun folgende Meldung anzeigen: `Server running at http://127.0.0.1:3000/`.

## Verwendung

- Greifen Sie auf `http://127.0.0.1:3000/` zu, um die Meldung "Hello World" zu erhalten.
- Greifen Sie auf `http://127.0.0.1:3000/jokes` zu, um einen zufälligen Programmierwitz zu erhalten.

Dieser Server ist sehr einfach und dient lediglich Demonstrationszwecken. Er ist nicht für den Produktionsgebrauch geeignet.

## Bekannte Einschränkungen
Dieses Beispiel besitzt keine Fehlerbehandlungen, d.h. wenn der Server abstürzt oder es einen Fehler gibt, erhalten Sie möglicherweise keine passende Rückmeldung. Außerdem gibt der Server alle Nachrichten im text/plain-Format aus. Für den professionellen Einsatz wäre es ratsam, JSON oder ein anderes gängiges Datenformat zu verwenden.
