# AI Dev Process Sample

This project provides a minimal simplified example of a .NET 8.0 web application that responds with random programming-related jokes when a certain endpoint is hit. 

## Prerequisites 

This project is intended to be run with .NET 8.0 and is constructed and maintained in Visual Studio 2019. You will need to have these installed.

## Running the project

To run the project, either use Visual Studio's "Run" button, or run the command in the root directory:

```
dotnet run
```

By default, the application will launch a browser window and navigate to the swagger interface for testing the API.

## API Endpoint

There is a single GET endpoint provided:
 
- `GET /jokes`

This endpoint requires no parameters and returns a random joke from the list in the server's response.

## Configuration

Project configuration can be adjusted via the `./appsettings.json` and `./appsettings.Development.json`. 
Current configurations includes log level for verbosity of logging output.

## Further settings

User specific launch settings (e.g. launching the application, launching a browser along side the application etc.) are configured in `./Properties/launchSettings.json`.

## Issues and Contributing 

The basic structure of the project and most of its configuration should not need changing but if you encounter any issues or have any improvements, feel free to open an issue or submit a pull request.

It is has standard `.gitignore` file for dotnet projects, so it will exclude most of the files that should not be checked into git. Make sure to check it before committing your code.
