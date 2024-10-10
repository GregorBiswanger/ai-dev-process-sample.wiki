# ai-dev-process-sample

ai-dev-process-sample ist ein einfacher .NET Core Web Server, der zufällige Witze ausgibt.

## Projekt-Set-Up und Verwendung

Dieses Projekt nutzt .NET 8.0 SDK. Sie sollten das .NET 8.0 SDK auf Ihrem Computer installieren, bevor Sie mit der Arbeit an dem Projekt beginnen.

Zudem wird das Swagger UI-Modul verwendet, was durch die NuGet-Pakete `Microsoft.AspNetCore.OpenApi` und `Swashbuckle.AspNetCore` hinzugefügt wird.

Die Anwendung kann lokal auf verschiedenen Ports und mit verschiedenen Protokollen (HTTP und HTTPS) ausgeführt werden, wie in der Datei `launchSettings.json` festgelegt ist.

Die Datei `appsettings.json` und `appsettings.Development.json` definieren die Protokollierungseinstellungen der Anwendung. Standardmäßig werden alle Protokolle auf Information-Level oder höher aufgezeichnet.

Um die Anwendung zu starten, nutzen Sie den `dotnet run` Befehl in Ihrem Terminal.

## Endpunkte

Der Server stellt den folgenden Endpunkt zur Verfügung:

- `GET /joke`: Gibt einen zufälligen Witz in Form eines JSON-Objekts zurück.

Die Datei `ai-dev-process-sample.http` bietet eine einfache HTTP-Anforderung, die Sie mit jedem HTTP-Client (wie curl, Postman, etc.) an den lokal laufenden Server senden können.

## Entwicklungs-Tools

Die Entwicklung wurde mit der Lösungsdatei `ai-dev-process-sample.sln` erleichtert, die von Microsoft Visual Studio unterstützt wird, alle Teilprojekte enthalten sind.

## Git-Ignore

Die Datei `.gitignore` ignoriert automatisch viele Arten von temporären, benutzerspezifischen, log- und os-erstellten Dateien, die nicht in das Git-Repository aufgenommen werden sollten. 

**Wichtig:** Falls Sie geheime Informationen in Ihrer Anwendung speichern, sollten diese in einer `secrets.json`-Datei gespeichert und niemals im Code hartcodiert werden. Die Datei `secrets.json` ist in der `.gitignore`-Datei enthalten und wird daher nicht in das Repository aufgenommen.
