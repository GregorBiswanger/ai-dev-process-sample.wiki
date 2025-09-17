# Joke-Service Dokumentation

Der gegebene Code stellt einen Joke-Service dar, der über den `http`-Server in Node.js läuft. Bei Anforderung wird Ihnen ein zufälliger Witz aus einer festgelegten Liste von Witzen zurückgegeben. 

## Verwendung

Nachdem Sie das Skript mit `node index.js` in Ihrem Terminal gestartet haben, läuft der Joke-Service auf `http://localhost:3000/api/joke` oder auf dem von Ihnen in Ihrer Umgebungsvariable festgelegten `PORT`.

### Anfordern eines Witzes

Um einen zufälligen Witz zu erhalten, müssen Sie eine `GET`-Anforderung an den `/api/joke`-Endpunkt senden. Wenn der Endpunkt erfolgreich ist, erhalten Sie eine `200`-HTTP-Antwort und einen zufälligen Witz in JSON-Format. 

Beispiel für eine erfolgreiche Antwort:

```json
{
 "id": 1,
 "joke": "Warum können Geister so schlecht lügen? Weil man durch sie hindurchsieht."
}
```

### Behandlung von Fehlern

Wenn Sie versuchen, auf einen nicht vorhandenen Endpunkt zuzugreifen oder eine nicht unterstützte HTTP-Methode zu verwenden, erhalten Sie eine `404`-HTTP-Antwort und eine Fehlermeldung im JSON-Format.

Beispiel für eine Fehlermeldung:

```json
{
 "error": "Not found"
}
```

## Anpassungen

Sie können die `jokes`-Array in der `index.js`-Datei anpassen, um Ihre eigenen Witze hinzuzufügen oder zu entfernen. 

Jeder Witz sollte so strukturiert sein:

```json
{
 "id": unique_integer,
 "joke": "your_joke_here"
}
```

Vergewissern Sie sich dabei, dass jede ID eindeutig ist und dass der Witz ein String ist.

Sollten Sie den Port ändern wollen, auf dem der Service läuft, können Sie die `PORT` Umgebungsvariable anpassen.
