# Campus events API

A REST API for viewing, adding, editing and deleting campus events. I built it as university coursework.

The Angular app that uses it is in [campus-events-app](https://github.com/NomadH17/campus-events-app).

## Built with

C#, ASP.NET Core 10, Entity Framework Core, SQLite, Swagger and xUnit

## Run it locally

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download). The repo includes a SQLite database with sample events, so there's nothing to set up.

```
dotnet run --project u23707438_HW01_API.csproj --launch-profile https
```

Swagger is at `https://localhost:7284/swagger`.

## Endpoints

| Method | Route | What it does |
|---|---|---|
| GET | `/api/Event` | List all events |
| GET | `/api/Event/{id}` | Get one event |
| POST | `/api/Event` | Add an event |
| PUT | `/api/Event/{id}` | Edit an event |
| DELETE | `/api/Event/{id}` | Delete an event |

## Tests

```
dotnet test u23707438_HW01_API.Tests
```
