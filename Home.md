# JokeService Documentation

## Configuration
This application has configuration settings located in the `appsettings.json` and `appsettings.Development.json` files. Here, you can set the logging level for the application and any Microsoft.AspNetCore category. Currently, the application log level is set to "Information" and the Microsoft.AspNetCore category log level is set to "Warning".

## Running the Application
You can open and run this application using Microsoft Visual Studio as it is a .NET solution (`.sln`). The available configurations are Debug and Release, both targeted for any CPU architecture.

Alternatively, you can also run the application using .NET CLI. In the project directory, run the following command:
```bash
dotnet run
```

The application runs a simple joke service, which randomly picks a joke from a predefined list and returns it as a response on a `GET /joke` HTTP request.

When running in a development environment (`ASPNETCORE_ENVIRONMENT` is set to "Development"), the application also serves a Swagger documentation UI. You can view it by navigating to your service's address in a browser (the default is `http://localhost:5213/swagger`).

## Consuming the Service
To consume the JokeService, make a `GET` request to the `/joke` endpoint.
For instance, using curl:
```bash
curl -X GET http://localhost:5213/joke
```
This will return a random joke from the predefined joke list.

An example request is provided in the `JokeService.http` file. This can be used as a [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) file in Visual Studio Code.

## Ignore Files
The `.gitignore` file lists files and directories that should not be tracked by Git. This includes binary files, user-specific files, build results, log files, and more.

## Project File
The `JokeService.csproj` file describes the project and its dependencies. It specifies the target framework (`.NET 8.0`) and includes references to the `Microsoft.AspNetCore.OpenApi` and `Swashbuckle.AspNetCore` packages.

## Launch Settings
The `launchSettings.json` file under the Properties directory controls the settings for when the application is launched from the development environment. It contains profiles for running the application directly and via IIS Express, both set to launch the Swagger UI URL upon running. You can also modify environment variables during development here.
