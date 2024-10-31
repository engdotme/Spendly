# Spendly

<p align="center">
  <img src="./wwwroot/images/screenshot.png" alt="Spendly expense dashboard and charts" width="85%" />
</p>

**Track spending, import CSVs, and visualize your money.**

Spendly is a personal finance web app built with ASP.NET Core MVC. Sign in to manage your own transaction history, import bank exports from CSV, group spending into buckets, and explore charts that summarize where your money goes.

## Features

- **User accounts** — Register and sign in with ASP.NET Core Identity (email confirmation required).
- **Transaction history** — View and work with transactions tied to your account after login.
- **CSV import** — Upload comma-separated files to add many transactions at once; uploads are stored under `wwwroot/uploads/`.
- **Buckets** — Create and edit spending categories (buckets) used to organize transactions for reporting.
- **Reports & charts** — Generate visual summaries of categorized expenses so patterns are easy to spot.
- **REST API** — `TransactionsController` exposes transaction data under `/api/transactions` for programmatic access.

## How it works

1. **Register** an account and confirm your email.
2. **Define buckets** that match how you categorize spending (e.g. groceries, rent, transport).
3. **Import a CSV** with your bank or card export; the app parses and persists transactions.
4. **Review reports** to see tables and charts built from your bucketed data.

## Tech stack

| Layer | Technology |
|-------|------------|
| Runtime | .NET 8 |
| Web | ASP.NET Core MVC, Razor views |
| Data | Entity Framework Core, SQLite (`Expense.db`) |
| Auth | ASP.NET Core Identity with roles |
| Import | [CsvHelper](https://joshclose.github.io/CsvHelper/) |
| UI | Bootstrap (Bootswatch Minty theme on the landing page) |

## Getting started

**Prerequisites:** [.NET 8 SDK](https://dotnet.microsoft.com/download)

```bash
git clone https://github.com/engdotme/FroggyFinances.git
cd FroggyFinances
dotnet restore
dotnet run
```

Open the URL shown in the console (typically `https://localhost:7xxx`). On first run, EF Core applies migrations and seeds sample data where configured in `Program.cs`.

**Configuration:** connection strings live in `appsettings.json` (SQLite `DefaultConnection`).

## Project layout

| Area | Purpose |
|------|---------|
| `Controllers/` | MVC controllers for home, buckets, CSV upload, reports, users, and the transactions API |
| `Services/` | CSV parsing, bucket/transaction logic, upload file naming |
| `Data/` | EF Core contexts, migrations, and seed data |
| `Views/` | Razor UI for buckets, uploads, reports, and identity pages |
| `wwwroot/` | Static assets, uploaded CSV files, and screenshots |

## Maintainer

**[@engdotme](https://github.com/engdotme)** — project owner
