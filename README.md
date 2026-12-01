# Sharpexample (TedarikKayit)

## Project Overview

`TedarikKayit` is a small Windows Forms application for recording purchased items ("tedarik" = supply/procurement). It stores records in a local SQL Server database file and shows them in a grid.

The UI text is in Turkish.

## Features

- List records from the `tblurun` table in a data grid.
- Add, update and delete records. Each record has: purchased item, item price, requesting person and date.
- Live search on the purchased item name as you type.
- Export the grid contents to Microsoft Excel (Excel Interop).
- Clear the input fields.

## Technologies Used

- C#, Windows Forms, .NET Framework 4.7.2
- ADO.NET (`System.Data.SqlClient`)
- SQL Server LocalDB (`database.mdf`)
- Microsoft Office Interop for Excel
- Entity Framework 6.2.0 is referenced in the project, but the form code uses ADO.NET directly.

## Project Structure

```
TedarikKayit.sln
TedarikKayit/
├── Form1.cs / Form1.Designer.cs   Main form and data access code
├── Program.cs
├── App.config
├── database.mdf                   LocalDB database file
└── Properties/
```

## Installation

Requirements: Windows, Visual Studio with the .NET desktop development workload, SQL Server LocalDB, and Microsoft Excel (only for the export feature).

1. Clone the repository.
2. Open `TedarikKayit.sln` in Visual Studio.
3. Restore NuGet packages and build.

## Configuration

The connection string is defined in `Form1.cs`. It attaches `database.mdf` from the application's data directory on `(LocalDB)\MSSQLLocalDB` using Windows integrated security, so no credentials are stored in the repository.

## Usage

Run the project from Visual Studio (F5). Use the buttons to add, update or delete records, type in the search box to filter by item name, and use the Excel button to export the grid.

## Screenshots

No screenshots are included yet.

## Testing

The project has no automated tests.

## Future Improvements

- Move the connection string to `App.config`.
- Use `using` blocks and shared helpers for connections and commands.
- Add input validation and more specific error messages.
- Add automated tests.

## License

No license has been specified for this repository.
