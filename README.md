# Budget Manager

**A full-stack personal finance application built with .NET 8, Blazor and SQL Server.**

Budget Manager helps users record income and expenses, organize transactions into categories, set monthly spending limits, and explore spending patterns on a dashboard. It was designed, developed, and deployed as my final thesis project at VSITE (College for Information Technologies), Zagreb.

[**Live application**](https://jacksha-001-site1.ctempurl.com/) · [**Source code**](https://github.com/Jacksha/BudgetManager)

> **Project status:** Deployed and functional. Additional automated tests and UI improvements are planned.

## Screenshots

### Dashboard

Track monthly income, expenses, balance, category-level spending, and budget status, including overspending indicators.

![Budget Manager dashboard with monthly overview and expense distribution](docs/screenshots/dashboard.png)

### Transactions

Create and edit transactions, navigate between months, and filter by category, transaction type, or description.

![Budget Manager transactions with filters and entry form](docs/screenshots/transactions.png)

### Budgets

Set monthly limits by category. Budgets may apply to one month or recur until they are changed or stopped.

![Budget Manager budget editor and monthly budget list](docs/screenshots/budgets.png)

### Categories

Manage personal income and expense categories.

![Budget Manager category management page](docs/screenshots/categories.png)

<details>
<summary>Login screen</summary>

![Budget Manager login screen](docs/screenshots/login.png)

</details>

## Technology Stack

| Area | Technologies |
| --- | --- |
| Backend and UI | C#, .NET 8, ASP.NET Core, Blazor Web App (Interactive Server) |
| Data | Entity Framework Core, Microsoft SQL Server |
| Authentication | ASP.NET Core Identity |
| Frontend | Bootstrap, HTML, CSS, JavaScript interop |
| Email | MailKit, Brevo SMTP |
| Hosting | IIS / ASP.NET Core Module on SmarterASP.NET |

## Key Features

- **User accounts:** registration, email verification, sign-in and password reset with ASP.NET Core Identity.
- **Data isolation:** transactions, categories and budgets are scoped to the signed-in user.
- **Transactions:** create, update and delete income/expense records; monthly navigation, filters and search.
- **Categories:** user-defined categories for organizing financial records.
- **Budgets:** one-time and recurring monthly spending limits, with edits preserving prior periods.
- **Dashboard:** monthly totals, expense distribution, budget utilization and overspending indicators.

## Design and Architecture

The application separates Blazor UI components, business logic in services, and EF Core database access. It uses `IDbContextFactory<ApplicationDbContext>` to create database contexts, and ASP.NET Core Identity for account management.

![Logical architecture of Budget Manager](docs/screenshots/architecture.png)

One of the more interesting business rules concerns **recurring budgets**: when a recurring limit is changed, the previous rule is closed and a new rule begins, preserving the historical budget values. The end date is exclusive.

## Run Locally

**Prerequisites:** .NET 8 SDK, SQL Server or SQL Server LocalDB, and an SMTP account with a verified sender address if you want to test registration emails.

1. Clone the repository:

   ```bash
   git clone https://github.com/Jacksha/BudgetManager.git
   ```

2. Open the solution in Visual Studio or another compatible .NET development environment.
3. Set `ConnectionStrings:DefaultConnection` to your local SQL Server database.
4. Apply EF Core migrations, for example in Visual Studio's Package Manager Console:

   ```powershell
   Update-Database
   ```

5. Configure `Smtp:Host`, `Smtp:Port`, and `Smtp:FromEmail`. Store SMTP credentials in **.NET User Secrets**, not in committed configuration files. For example:

   ```json
   {
     "Smtp": {
       "Username": "YOUR_SMTP_LOGIN",
       "Password": "YOUR_SMTP_KEY"
     }
   }
   ```

6. Run the application. Account confirmation requires working SMTP settings.

**Security note:** Never commit real connection strings, SQL passwords, SMTP credentials or production configuration.

## Deployment

The deployed version uses IIS hosting with a hosted SQL Server database. The production database schema was applied through an EF Core migration SQL script. Server-specific secrets and connection strings are kept outside source control.

## Possible Improvements

- Expand automated testing coverage.
- Improve responsive layout and usability.
- Add more reporting and financial insights.

## About

Developed by **Dario Jakovljević** as a final thesis project at VSITE, Zagreb (2026).
