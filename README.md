# Z2DataHR

HR and recruitment API covering a hiring workflow end to end: candidates and their interviews, interviewers, employees, department plans, and the shared lookup tables both sides use.

This is backend work I did at Z2Data for their HR product.

## Stack

- ASP.NET Core 5 Web API, C#
- Onion Architecture: Domain, Application, Infrastructure, API, Tests
- SQL Server through ADO.NET (System.Data.SqlClient) calling stored procedures
- FluentMediator for command and event handling
- Serilog for logging, Jaeger/OpenTracing for request tracing
- Swagger for the API surface, Dockerfile for container builds

## Layout

- src/Z2DataHR.Domain - domain model and repository contracts: the Task aggregate with its commands, events and value objects
- src/Z2DataHR.Application - services, view models, handlers and mapping profiles
- src/Z2DataHR.Infrastructure - repository and factory implementations
- src/Z2DataHR.API - controllers, dependency injection, middleware, per-environment config, Dockerfile
- tests/Z2DataHR.Tests - unit tests

## Endpoints

Employees, Candidates, Interviews, Interviewer, DepartmentPlans, GeneralTypes, Types and Tasks each have their own controller and service, resolved through dependency injection.

## What it demonstrates

- Layering that holds: controllers depend on interfaces, the domain knows nothing about data access, and the data access lives in Infrastructure.
- A mediator-based command and event path running alongside the classic service-per-resource path.
- Real SQL Server access through stored procedures and SqlDataReader, with connection strings kept per environment.
- Operational plumbing: Serilog logging, Jaeger tracing, Swagger, and a Docker build.

## Running it

1. Build: dotnet build Z2DataHR.sln (needs the .NET 5 SDK).
2. Point the API at a SQL Server database by setting ConnectionStrings:InterviewerAppCon in src/Z2DataHR.API/Config/appsettings-dev.json. The sample uses a catalog named HrInterview.
3. The stored procedures the services call, such as sp_EmployeesGetAll, live in the database, not in this repo. The API needs a database that already has them.
4. Run dotnet run --project src/Z2DataHR.API, then open /swagger for the endpoint list.

## Notes

The solution targets .NET 5, which is out of support. A current version would move to .NET 8 and swap System.Data.SqlClient for Microsoft.Data.SqlClient.
