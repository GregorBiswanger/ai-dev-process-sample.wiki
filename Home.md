# JokeService Dokumentation

Dieses Projekt ist ein webbasierter Witz-Service, der durch einen HTTP-GET-Request zufällige Witze bereitstellt.

## Anforderungen

- .NET SDK 8.0 oder höher

## Anleitung

Zuerst müssen Sie das Projekt clonen:

```bash
git clone https://github.com/yourusername/JokeService.git
```

Navigieren Sie dann zum Projektverzeichnis:

```bash
cd JokeService
```

Starten Sie die Anwendung anschließend mit dotnet:

```bash
dotnet run
```

Der JokeService läuft jetzt auf `http://localhost:5198`.

## API Nutzung

Die Anwendung stellt eine API-Endpunkt `/jokes` zur Verfügung. Sie können darauf mit einem GET-Request zugreifen, um einen zufälligen Witz zu bekommen.

Beispiel für einen Request mit `curl`:

```bash
curl http://localhost:5198/jokes
```

## Konfiguration

Sie können die Konfiguration der Anwendung durch die Bearbeitung der `appsettings.json` Dateien ändern.

### Logging

Die Standard Logging-Einstellungen sind:

```json
"Logging": {
 "LogLevel": {
 "Default": "Information",
 "Microsoft.AspNetCore": "Warning"
 }
},
```
Über diese Einstellungen können sie festlegen, welche Art von Logeinträgen die Anwendung erzeugen soll.

### Anwendungsumgebung

Die Anwendung verwendet `appsettings.Development.json` für die Konfiguration in der Entwicklungsumgebung und `appsettings.json` für alle anderen Umgebungen. Sie können diese Dateien bearbeiten, um die Konfiguration basierend auf der Umgebung zu ändern.

## Exklusion von Dateien

Die `.gitignore`-Datei definiert Dateien und Verzeichnisse, die von Git ignoriert werden sollen, zum Beispiel Build-Artefakte, Benutzer-spezifische Konfigurationen, NuGet-Pakete, etc.

## Verwendung der Projektdatei

Die `JokeService.csproj`-Datei ist die MSBuild-Projektdatei, die alle erforderlichen Metadaten für das Build-System enthält, zum Beispiel die verwendete .NET SDK-Version, die verwendete TargetFramework-Version usw. Alle erforderlichen NuGet-Pakete sind ebenfalls in dieser Datei gelistet. Sie können diese Datei bearbeiten, um zum Beispiel ein NuGet-Paket hinzufügen oder entfernen. 

## Verwendung der solution-Datei

Die `JokeService.sln` Datei ist eine Visual Studio Solution Datei, die Informationen über Projekte enthält, die zur Solution gehören. Es gibt Navigations- und Build-Konfigurationsinformationen für Visual Studio.
