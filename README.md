# ServiceMetrics.API

Backend service for aggregating and analyzing service usage metrics over customizable time ranges.

This project is built using Clean Architecture principles with a layered design separating Domain, Application, Infrastructure, and Presentation (UI) layers. It follows Domain-Driven Design (DDD) practices to ensure high maintainability, testability, and separation of concerns

This project provides optimized APIs for generating chart-ready analytical data such as:

- Pie Charts
- Bar Charts
- Hourly Usage Statistics
- Short Time-Range Aggregations
- Service Consumption Reports

---

## Features

- Service usage aggregation
- Time-based analytics
- Optimized statistical queries
- Chart-ready API responses
- Hourly and custom interval reporting
- JWT Authentication
- Swagger/OpenAPI documentation
- Scalable backend architecture

---

## Use Cases

This backend is designed for management dashboards and monitoring systems that require:

- Real-time service monitoring
- Usage visualization
- Traffic analysis
- Operational insights
- Consumption reporting

---

## Technologies

- ASP.NET Core
- Entity Framework Core
- SQL Server
- JWT Authentication
- Swagger / OpenAPI

---

## API Capabilities

### Supported Analytics

- Usage per hour
- Usage per service
- Custom date-range aggregation
- Pie chart datasets
- Bar chart datasets

---

## Project Structure

- Controllers
- Services
- Authentication
- Data Layer
- DTOs
- Middleware

---

## Getting Started

```bash
git clone https://github.com/m-idasa/ServiceMetrics.API.git
cd ServiceMetrics.API
```

Run the project:

```bash
dotnet restore
dotnet run
```

---

## Swagger

```txt
https://localhost:xxxx/swagger
```
