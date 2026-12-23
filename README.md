# HRMatrix Backend

HRMatrix Backend is an ASP.NET Core 8 microservices solution for managing core human resources operations. It provides separate services for authentication, employees and departments, leave management, and payroll, with each service using Entity Framework Core and SQL Server.

## Services

| Service | Responsibility | Local port with launch profile | Default database |
| --- | --- | --- | --- |
| IdentityService | Registration, login, JWT issuance, and user management | `5177` | `HrIdentityDb` |
| EmployeeService | Employees and departments | `5053` | `HrEmployeeDb` |
| LeaveService | Leave applications, balances, approvals, and leave history | `5195` | `HrLeaveDb` |
| PayrollService | Payslips and employee loans | `5103` | `HrPayrollDb` |

Swagger UI is enabled in the Development environment for each service.

## Technology

- ASP.NET Core Web API on .NET 8
- Entity Framework Core 8 with SQL Server
- JWT Bearer authentication
- BCrypt password hashing
- Swagger/OpenAPI
- CORS support

## Project Structure

```text
HRMatrix-Backend/
├── HR_MicroServices.slnx
├── IdentityService/
│   ├── Controllers/
│   ├── Data/
│   ├── Migrations/
│   └── Models/
├── EmployeeService/
│   ├── Controllers/
│   ├── Data/
│   ├── Migrations/
│   └── Models/
├── LeaveService/
│   ├── Controllers/
│   ├── Data/
│   ├── Migrations/
│   └── Models/
└── PayrollService/
    ├── Controllers/
    ├── Data/
    ├── Migrations/
    └── Models/
```

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server or SQL Server Express
- Windows authentication enabled for the default `localhost` connection strings

## Configuration

Each service uses SQL Server and a shared JWT configuration. Update `appsettings.Development.json` or `appsettings.json` when needed.

Example connection string:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=HrIdentityDb;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

The JWT settings must match across all services:

```json
{
  "Jwt": {
    "Key": "replace-with-a-long-random-secret",
    "Issuer": "HrMicroservices",
    "Audience": "HrMicroservicesClient"
  }
}
```

Never commit real secrets or production credentials. Use environment variables or a secret manager in deployed environments.

### Environment overrides

Common environment-variable overrides include:

```bash
ConnectionStrings__DefaultConnection="Server=localhost;Database=HrIdentityDb;User Id=sa;Password=change-me;TrustServerCertificate=True;"
Jwt__Key="replace-with-a-long-random-secret"
Jwt__Issuer="HrMicroservices"
Jwt__Audience="HrMicroservicesClient"
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/riri97-igm/HRMatrix-Backend.git
cd HRMatrix-Backend
```

Restore and build the solution:

```bash
dotnet restore HR_MicroServices.slnx
dotnet build HR_MicroServices.slnx
```

Create each database using the included EF Core migrations:

```bash
dotnet ef database update --project IdentityService/IdentityService.csproj
 dotnet ef database update --project EmployeeService/EmployeeService.csproj
dotnet ef database update --project LeaveService/LeaveService.csproj
dotnet ef database update --project PayrollService/PayrollService.csproj
```

If `dotnet ef` is unavailable, install the EF Core CLI:

```bash
dotnet tool install --global dotnet-ef --version 10.0.10
```

## Run the Services

Open four terminals and start each service:

```bash
dotnet run --project IdentityService/IdentityService.csproj
```

```bash
dotnet run --project EmployeeService/EmployeeService.csproj
```

```bash
dotnet run --project LeaveService/LeaveService.csproj
```

```bash
dotnet run --project PayrollService/PayrollService.csproj
```

Each command uses its launch profile and opens Swagger at `/swagger`:

- Identity: `http://localhost:5177/swagger`
- Employee: `http://localhost:5053/swagger`
- Leave: `http://localhost:5195/swagger`
- Payroll: `http://localhost:5103/swagger`

The `appsettings.json` files also define fixed URLs on ports `5001`–`5004` when the launch profile is not used.

## API Overview

### Identity

- `POST /api/Auth/register`
- `POST /api/Auth/login`
- `GET /api/Auth/users`
- `PUT /api/Auth/users/{id}/deactivate`

### Employees

- `GET /api/Employees`
- `GET /api/Employees/team`
- `GET /api/Employees/me`
- `GET /api/Employees/{id}`
- `POST /api/Employees`
- `PUT /api/Employees/{id}`
- `DELETE /api/Employees/{id}`
- `GET /api/Department`
- `POST /api/Department`

### Leave

- `POST /api/Leave`
- `GET /api/Leave/my`
- `GET /api/Leave/balance`
- `GET /api/Leave/pending`
- `PUT /api/Leave/{id}/review`
- `GET /api/Leave/all`

### Payroll

- `POST /api/Payroll`
- `GET /api/Payroll/my`
- `GET /api/Payroll/all`
- `GET /api/Payroll/{id}`
- `GET /api/Payroll/my/recent`
- `POST /api/Loan`
- `GET /api/Loan/my`
- `GET /api/Loan/all`
- `PUT /api/Loan/{id}/settle`

Routes and behavior may require a JWT bearer token. Obtain a token through the Identity service and send it as:

```http
Authorization: Bearer <token>
```

## Development

Add a migration when an entity or database model changes:

```bash
dotnet ef migrations add <MigrationName> --project <Service>/<Service>.csproj
```

Apply it to the service database:

```bash
dotnet ef database update --project <Service>/<Service>.csproj
```

Run tests when test projects are added:

```bash
dotnet test HR_MicroServices.slnx
```
