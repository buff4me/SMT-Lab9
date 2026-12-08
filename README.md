# SMT Lab 9 — Product Management System

ASP.NET Core MVC application demonstrating product CRUD operations with C#, Razor views, Bootstrap, and SQL Server LocalDB.

## Open and run in Visual Studio

1. Install Visual Studio 2022 with the **ASP.NET and web development** workload and the **.NET 10 SDK**.
2. Open `smt-lab9.sln` using **File → Open → Project/Solution**.
3. In SQL Server Object Explorer, connect to `(localdb)\MSSQLLocalDB`, open `sql_script.txt`, and execute it. The script creates `pmsdb` and the `products` table if they do not exist.
4. Press **F5** (or Ctrl+F5). The app opens on the Products page.

The connection string is in `Lab9/appsettings.json`. Change it if your SQL Server instance uses another name. The Products page requires the database to be set up first.

## Run from a terminal

From the `Lab9` directory:

```powershell
dotnet restore
dotnet run
```

Open the local URL printed by `dotnet run`.

## Project layout

- `Lab9/Controllers` — MVC routes and actions
- `Lab9/Data/ProductRepository.cs` — parameterized SQL CRUD operations
- `Lab9/Models/Product.cs` — product fields and validation
- `Lab9/Views/Products` — list, create, edit, and delete pages
- `sql_script.txt` — database table setup

