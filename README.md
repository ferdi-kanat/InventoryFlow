# InventoryFlow

InventoryFlow is a Windows Forms desktop application for keeping a product list, recording sales, and storing customers. It uses .NET 8, Entity Framework Core, and FluentValidation, split across four projects.

The application runs on Windows. It stores data in SQL Server LocalDB.

## Tech stack

| Piece | Used for |
| --- | --- |
| .NET 8 | `InventoryFlow.UI` targets `net8.0-windows`. The other projects target `net8.0`. |
| Windows Forms | Desktop UI (`UseWindowsForms` is enabled on the UI project). |
| Entity Framework Core 8.0.0 (SQL Server provider) | Repositories, `InventoryContext`, and the migrations under `InventoryFlow.DataAccess/Migrations`. |
| SQL Server LocalDB | Database `InventoryFlowDB` on `(localdb)\MSSQLLocalDB`. |
| FluentValidation 12.1.1 | Input rules in the business project. |
| ClosedXML 0.105.0 | Excel export of the product grid. |

Nullable reference types and implicit usings are enabled on every project. Package versions above are the ones in the project files.

## What the application does

### Products

The main window (`MainForm`) lists products joined to their category. Each row is a `ProductDetailDto`: product id, name, category name, unit price, and stock.

From that window you can:

- Add a product, or update the selected product, in `ProductForm`.
- Delete the selected product after a confirmation prompt.
- Filter the grid by product name. An empty search box loads the full list. A non-empty value calls `GetProductDetailsByName`, which keeps rows whose name contains the text (`string.Contains` in the EF query). Case sensitivity follows the SQL Server collation.
- Export the rows currently shown in the grid to an `.xlsx` file. The workbook sheet is named `Products` and has columns ID, Product Name, Category, Unit Price, and Stock Amount. An empty grid shows "No data to export!".

Saving a product requires a category, a name of at least 2 characters, a unit price greater than 0, and a stock amount that is not negative. When the selected category id is `1`, the unit price must be at least 10. New products get `AddedDate` set to the current time. Updates do not change `AddedDate`.

The product grid is an inner join from products to categories, so a product appears only when its `CategoryId` matches a category row.

### Sales

`SalesForm` records a sale and lists past sales.

- You pick a product, enter a quantity of at least 1, and optionally pick a customer.
- The customer list starts with a walk-in entry (`Id` 0, first name "Walk-in"). Choosing it stores `CustomerId` as null. Sale history shows that as "Walk-in Customer".
- `StockPolicy` loads the product, refuses the sale when quantity is greater than the current stock, and subtracts the quantity from stock.
- `PricingPolicy` sets `TotalPrice` to unit price times quantity and sets the sale date to the current time.
- The history grid is a `SaleDetailDto`: sale id, product name, category name, customer name, quantity, unit price, total price, and date.
- The form sums `TotalPrice` and shows it as "Total Revenue".

Sales history is not exported to Excel. Export covers the product grid only.

### Customers

`CustomerForm` lists customers and can add, update, and delete them. Fields are first name, last name, email, and phone. First and last name are required. Email is checked with FluentValidation's email rule only when it is not empty. New customers get `RegisteredDate` set to the current time. Updates keep the existing registered date.

### Categories

The product form fills a category dropdown from `ICategoryService.GetAll()` and shows category names. The screens do not add, edit, or delete categories.

`ICategoryService.Add` and `IProductService.GetProductsByCategory` exist in the business project. None of the forms call them. `GetProductsByProductName` (an ordinal ignore-case `Contains` on the product name) is also unused by the UI; the screen uses `GetProductDetailsByName` instead.

Migrations do not insert categories. Add at least one category before saving a product. See [Database](#database).

## Project structure

```
InventoryFlow.sln
InventoryFlow.Entities/          Marker interface, entities, and DTOs
  Abstract/IEntity.cs
  Concrete/                      Product, Category, Customer, Sale
  DTOs/                          ProductDetailDto, SaleDetailDto
InventoryFlow.DataAccess/        EF Core persistence
  Abstract/                      IEntityRepository and per-entity DAL interfaces
  Concrete/EntityFramework/      InventoryContext, EfEntityRepositoryBase, Ef*Dal
  Migrations/                    SQL Server migrations, including InventoryFlowDB schema
InventoryFlow.Business/          Services and rules
  Abstract/                      IProductService, ICategoryService, ISaleService, ICustomerService
  Concrete/                      ProductManager, CategoryManager, SaleManager, CustomerManager
  Commands/                      AddProductCommand, SellProductCommand
  Handlers/                      SellProductCommandHandler
  Policies/                      StockPolicy, PricingPolicy, CustomerLinkPolicy
  ValidationRules/               FluentValidation validators
  Utilities/ValidationTool.cs    Throws the first validation error
  DependencyResolvers/           InstanceFactory
InventoryFlow.UI/                Windows Forms application
  Forms/                         MainForm, ProductForm, SalesForm, CustomerForm
  Presentation/                  Presenters used by the product and sales screens
  Reports/ExcelReporter.cs       ClosedXML product export
  Program.cs                     Starts MainForm
```

There is no test project.

### How a call moves through the layers

Forms do not use the data-access classes directly. `InstanceFactory` constructs each service with its EF repository. Sale creation also receives `StockPolicy`, `PricingPolicy`, and `CustomerLinkPolicy`. There is no dependency-injection container.

- `MainForm` and `ProductForm` go through presenters. Product save builds an `AddProductCommand`.
- `SalesForm` builds a `SellProductCommand`. `SellProductCommandHandler` validates it and calls `ISaleService.Add`.
- `CustomerForm` calls `ICustomerService` directly.

`EfEntityRepositoryBase` opens a new `InventoryContext` for each add, update, delete, get, and get-all call, then disposes it. `Product.UnitPrice` and `Sale.TotalPrice` are mapped as `decimal(18,2)`.

`ValidationTool` runs a FluentValidation validator and throws a `ValidationException` with the first error message.

## Prerequisites

- Windows. The UI is a `WinExe` Windows Forms app.
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server Express LocalDB, with the default instance name `MSSQLLocalDB`. Visual Studio installs this with the Data storage and processing workload.
- For applying migrations from the command line, the `dotnet-ef` global tool at version 8.0.0 (the same major version as the EF Core packages).

Visual Studio 2022 can open `InventoryFlow.sln`. The repository also includes a VS Code build task and a launch configuration that point at the UI project. Launching the app still requires Windows.

## Build and run

From the repository root:

```bash
dotnet build InventoryFlow.sln
dotnet run --project InventoryFlow.UI/InventoryFlow.UI.csproj
```

On Linux, that build fails with `NETSDK1100` because `InventoryFlow.UI` targets Windows. Setting `EnableWindowsTargeting=true` compiles the solution, but it does not make the WinForms app runnable on Linux. Continuous integration uses `windows-latest` so a normal restore and build is enough. See [Continuous integration](#continuous-integration).

## Database

`InventoryContext.OnConfiguring` uses this connection string:

```text
Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=InventoryFlowDB;Integrated Security=True;TrustServerCertificate=True
```

The string is compiled into the data-access project. Changing the server or database name means editing `InventoryFlow.DataAccess/Concrete/EntityFramework/InventoryContext.cs`.

Migrations are already in the repository. On Windows, from the repository root:

```bash
dotnet tool install --global dotnet-ef --version 8.0.0
dotnet ef database update --project InventoryFlow.DataAccess --startup-project InventoryFlow.UI
```

Further migration commands use the same projects:

```bash
dotnet ef migrations add <Name> --project InventoryFlow.DataAccess --startup-project InventoryFlow.UI
dotnet ef migrations remove --project InventoryFlow.DataAccess --startup-project InventoryFlow.UI
```

`database update` creates `InventoryFlowDB` when it does not exist. The schema has no seed data. Insert a category before using the product form, for example in SQL Server:

```sql
INSERT INTO Categories (Name) VALUES (N'General');
```

Category names validated through `CategoryValidator` must be at least 3 characters. The UI never calls that validator; it only applies if something calls `ICategoryService.Add`.

## Continuous integration

[`.github/workflows/build.yml`](.github/workflows/build.yml) runs on `windows-latest` for pushes to `main` and for pull requests. It installs the .NET 8 SDK, restores `InventoryFlow.sln`, and builds the Release configuration. The solution has no tests, so the workflow does not run a test step.

## License

InventoryFlow is released under the MIT License. Copyright (c) 2025 Ferdi Kanat. See [LICENSE](LICENSE).
