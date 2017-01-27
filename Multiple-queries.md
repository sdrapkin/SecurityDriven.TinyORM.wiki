For **single-result** queries use `db.QueryAsync(...)` which returns `Task<IReadOnlyList<dynamic>>`.<br/>
For **multi-result** queries use `db.QueryMultipleAsync(...)` which returns  `Task<IReadOnlyList<IReadOnlyList<dynamic>>>`.

Each `dynamic` object is an instance of `RowStore` class.
```csharp
var results = await db.QueryMultipleAsync("SELECT * FROM sys.databases; SELECT * from sys.objects");
foreach (var result in results)
	foreach (var row in result)
		Console.WriteLine(row);
```