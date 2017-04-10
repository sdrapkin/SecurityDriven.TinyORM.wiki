For **single-result** queries use `db.QueryAsync(...)` which returns `ValueTask<IReadOnlyList<dynamic>>`.<br/>
For **multi-result** queries use `db.QueryMultipleAsync(...)` which returns  `ValueTask<IReadOnlyList<IReadOnlyList<dynamic>>>`.

Each `dynamic` object is an instance of `RowStore` class.
```csharp
var db = DbContext.CreateDbContext(connString);

var results = await db.QueryMultipleAsync(@"
	SELECT TOP 4 * FROM sys.databases;
	SELECT TOP 4 * FROM sys.objects;");

foreach (var result in results)
	foreach (var row in result)
		Console.WriteLine(row);
```

## Destructuring multiple results
```csharp
var db = DbContext.CreateDbContext(connString);

var results = await db.QueryMultipleAsync(@"
	SELECT TOP 4 * FROM sys.databases;
	SELECT TOP 4 * FROM sys.objects;");

(var databases, var objects) = results; // requires "System.ValueTuple" dependency (Nuget)

foreach (var dbRow in databases) Console.WriteLine(dbRow);
foreach (var objRow in objects) Console.WriteLine(objRow);
```