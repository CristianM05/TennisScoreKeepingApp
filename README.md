# Match Management App

A layered ASP.NET Core Razor Pages web application for creating, scoring, and analyzing tennis matches.

Built as an individual project to demonstrate clean architecture, dependency injection, EF Core, cookie-based auth, and unit testing in .NET 8.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Database Setup](#database-setup)
- [Running the App](#running-the-app)
- [Running Tests](#running-tests)
- [Typical User Flow](#typical-user-flow)
- [Key Pages](#key-pages)
- [Contributing](#contributing)

---

## Features

- Account registration and login with cookie-based authentication
- Create singles or doubles matches with configurable rules
- Coin toss flow before a match begins
- Live point-by-point scorekeeping (winners, errors, faults, double faults)
- Automatic serve tracking and game/set/match progression
- Undo last point
- Match history with multi-criteria filtering (player name, type, surface, date / date range)
- Per-match analysis view with stats

## Tech Stack

- .NET 8
- ASP.NET Core Razor Pages
- Entity Framework Core 9 (SQL Server)
- Cookie authentication
- xUnit + Moq (unit tests)
- Bootstrap (already vendored under `wwwroot/lib`)

## Architecture

The solution follows a clean, layered design:

```
+--------------------------------------+
|          MatchManagementApp          |  Razor Pages UI
|     (Pages, ViewModels, Mappers)     |
+--------------------+-----------------+
                     |
                     v
+--------------------------------------+
|     MatchManagementApp.Business      |  Application logic
|  (Services, DTOs, Interfaces, Auth)  |
+--------------------+-----------------+
                     |
                     v
+--------------------------------------+
|       MatchManagementApp.Data        |  Persistence
|   (EF Core, Repositories, Entities)  |
+--------------------------------------+
```

- The UI layer depends on the Business and Data layers.
- The Business layer defines service and repository interfaces; the Data layer implements the repositories.
- Dependency injection wires everything together in `Program.cs`.

## Project Structure

```
.
├── MatchManagementApp/                 # ASP.NET Core Razor Pages (web UI)
│   ├── Pages/                          # Razor pages and page models
│   ├── Mappers/                        # ViewModel <-> DTO mappers
│   ├── ViewModels/                     # UI-bound view models
│   ├── wwwroot/                        # Static assets (css, js, images, libs)
│   ├── Program.cs                      # App startup / DI / pipeline
│   ├── appsettings.json                # Default configuration
│   └── appsettings.Local.example.json  # Template for local overrides
│
├── MatchManagementApp.Business/        # Business logic
│   ├── Services/                       # User, Auth, Match, Point, Scorekeeping, Analysis
│   ├── Interfaces-Services/
│   ├── Interfaces-Repositories/
│   └── DTOs/
│
├── MatchManagementApp.Data/            # Persistence layer
│   ├── Database/                       # AppDbContext + EF Core configurations
│   ├── Entities/                       # User / Match / Point entities
│   ├── Mappers/                        # Entity <-> DTO mappers
│   └── Repositories/                   # EF Core repositories
│
├── MatchManagementApp.Tests/           # xUnit + Moq tests for Business services
├── .editorconfig
├── .gitignore
└── README.md
```

## Prerequisites

- [.NET SDK 8.0+](https://dotnet.microsoft.com/download)
- A SQL Server instance, any of:
  - SQL Server LocalDB (installed with Visual Studio)
  - SQL Server Express
  - SQL Server (any edition)
- *(Optional)* Visual Studio 2022 or JetBrains Rider for the best dev experience
- *(Optional)* `dotnet-ef` CLI tool for migrations:
  ```bash
  dotnet tool install --global dotnet-ef
  ```

## Getting Started

```bash
git clone <your-repo-url>
cd Individual-Project-main
dotnet restore MatchManagementApp/MatchManagementApp.sln
dotnet build  MatchManagementApp/MatchManagementApp.sln
```

## Configuration

The app reads its connection string from `MatchManagementApp/appsettings.json`:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=TennisMatchDB;Trusted_Connection=True;TrustServerCertificate=True;"
}
```

### Overriding settings locally (recommended)

Don't commit machine-specific connection strings. Instead, copy the example file and edit the copy:

```bash
cp MatchManagementApp/appsettings.Local.example.json MatchManagementApp/appsettings.Local.json
```

Then edit `MatchManagementApp/appsettings.Local.json` with your own server, e.g.:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_PC\\SQLEXPRESS;Database=TennisMatchDB;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

`appsettings.Local.json` is gitignored and is automatically loaded by `Program.cs` when present. It overrides `appsettings.json` without affecting other contributors.

## Database Setup

The first time you run the app you must create the schema. From the repo root:

```bash
# Generate the initial migration (only if Migrations/ does not yet exist)
dotnet ef migrations add InitialCreate \
    --project MatchManagementApp.Data \
    --startup-project MatchManagementApp

# Apply pending migrations to the configured database
dotnet ef database update \
    --project MatchManagementApp.Data \
    --startup-project MatchManagementApp
```

If migrations already exist locally, just run the `database update` command.

## Running the App

From the repo root:

```bash
dotnet run --project MatchManagementApp
```

Then open one of:

- HTTPS: <https://localhost:7051>
- HTTP : <http://localhost:5256>

In Visual Studio / Rider, set `MatchManagementApp` as startup project and press F5.

## Running Tests

```bash
dotnet test MatchManagementApp.Tests/MatchManagementApp.Tests.csproj
```

To collect coverage:

```bash
dotnet test MatchManagementApp.Tests/MatchManagementApp.Tests.csproj \
    --collect:"XPlat Code Coverage"
```

## Typical User Flow

1. **Register** an account, then **log in**.
2. From the home page, **Create a new match** (singles/doubles, surface, rules).
3. Complete the **coin toss** to decide who serves first.
4. **Play the match** point-by-point. The app tracks serves, games, sets, and the winner.
5. After the match (or anytime), open **Match History** to filter past matches.
6. Open the **Analysis** page on any match to see stats.

## Key Pages

| Page                | Route               | Description                                  |
| ------------------- | ------------------- | -------------------------------------------- |
| Home                | `/`                 | Dashboard tiles for main flows               |
| Login / Register    | `/Account/Login`    | Anonymous-accessible auth pages              |
| User Profile        | `/Account/User`     | Account details and profile image            |
| Create Match        | `/CreateMatch`      | Set up players, surface, and match rules     |
| Coin Toss           | `/CoinToss`         | Decide first server                          |
| Play Match          | `/PlayMatch/{id}`   | Live point-by-point scoring                  |
| Match History       | `/MatchHistory`     | Search/filter previously played matches      |
| Analysis            | `/Analysis/{id}`    | Per-match statistical breakdown              |

## Contributing

1. Fork the repo and create a feature branch:
   ```bash
   git checkout -b feature/short-description
   ```
2. Make your changes (follow existing layering and DI conventions).
3. Run formatting/build/tests:
   ```bash
   dotnet build
   dotnet test
   ```
4. Open a pull request with a clear description of the change.
