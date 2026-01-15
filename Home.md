# Dokumentation zur Verwendung der `ai-dev-process-sample` Express.js Joke API

Dieses Projekt ist eine einfache Web-API, die zufällige Programmierer-Witze bereitstellt. Die API basiert auf Express.js und kann lokal auf Ihrem Rechner gestartet und genutzt werden.

---

## Voraussetzungen

- Node.js (Version 10 oder höher empfohlen)
- npm (Node Package Manager)

---

## Installation

1. **Repository klonen** (oder die Dateien lokal bereitstellen)

```
git clone <repository-url>
cd ai-dev-process-sample
```

2. **Abhängigkeiten installieren**

```bash
npm install
```

Dies installiert alle benötigten Node.js-Pakete, insbesondere Express.

---

## Starten der API

Um die API zu starten, führen Sie im Projektverzeichnis folgenden Befehl aus:

```bash
npm start
```

Dies startet den Express Server auf dem Standard-Port **3000** (oder einem Port, der in der Umgebungsvariable `PORT` definiert ist).

Im Terminal sehen Sie eine Ausgabe wie:

```
Joke API läuft auf http://localhost:3000/api/jokes
```

---

## Nutzung der API

### Endpoint: `/api/jokes`

Die API stellt einen **GET**-Endpoint zur Verfügung:

- **URL:** `http://localhost:3000/api/jokes`
- **Methode:** GET
- **Beschreibung:** Gibt einen zufälligen Witz als JSON zurück.

### Beispielantwort

```json
{
  "joke": "Warum benutzen Programmierer immer dunkle Themes? Weil das Licht Bugs anzieht!"
}
```

### Beispielaufruf mit `curl`

```bash
curl http://localhost:3000/api/jokes
```

---

## Weiterentwicklung und Anpassung

- Die Witze sind in `app.js` im Array `jokes` definiert. Dort können Sie weitere Witze hinzufügen oder bestehende anpassen.
- Für eine produktive Nutzung können Sie den Port über die Umgebungsvariable `PORT` konfigurieren.
- Erweiterungen der API, z.B. weitere Endpoints oder Funktionen, können einfach in der Datei `app.js` implementiert werden.

---

## Dateien und deren Bedeutung

| Datei                  | Beschreibung                                                                  |
|------------------------|-------------------------------------------------------------------------------|
| `app.js`               | Hauptanwendung: Express Server mit API-Endpoint für zufällige Witze.          |
| `package.json`         | Projektmetadaten und Abhängigkeiten.                                         |
| `package-lock.json`    | Automatisch generierte Datei zur Versionssicherung der node_modules.          |
| `.gitignore`           | Definiert Dateien/Ordner, die nicht in Git verfolgt werden (z.B. node_modules).|

---

## Häufige Befehle

| Befehl         | Wirkung                       |
|----------------|------------------------------|
| `npm install`  | Abhängigkeiten installieren  |
| `npm start`    | Anwendung starten            |

---

## Lizenz & Förderungen

- Die API nutzt das Open-Source-Framework Express (MIT-Lizenz).
- Für Details zu den Lizenzen der genutzten Bibliotheken siehe die jeweiligen `node_modules` Ordner bzw. `package-lock.json`.
- Express.js wird über OpenCollective finanziert (siehe URL in package-lock.json).

---

## Support

Für Probleme oder Anregungen können Sie das Repository Issues öffnen oder kontaktieren Sie den Projektverantwortlichen.

---

Diese Dokumentation hilft Ihnen, die Joke API schnell in Betrieb zu nehmen und bei Bedarf anzupassen. Viel Spaß beim Programmieren und Witze abrufen!
