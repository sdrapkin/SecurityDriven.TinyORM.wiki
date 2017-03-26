For **single-result** queries use `db.QueryAsync(...)` which returns `Task<IReadOnlyList<dynamic>>`.<br/>
For **multi-result** queries use `db.QueryMultipleAsync(...)` which returns  `Task<IReadOnlyList<IReadOnlyList<dynamic>>>`.

Each `dynamic` object is an instance of `RowStore` class.
```csharp
var db = DbContext.CreateDbContext(connString);

var results = await db.QueryMultipleAsync(@"
	SELECT TOP 4 * FROM sys.databases;
	SELECT TOP 4 * FROM sys.objects");

foreach (var result in results)
	foreach (var row in result)
		Console.WriteLine(row);
```