**TinyORM** has full support for [**Table-Valued Parameters**](https://docs.microsoft.com/en-us/sql/relational-databases/tables/use-table-valued-parameters-database-engine) (**TVP**), supported by [**User-Defined Table Types**](https://docs.microsoft.com/en-us/sql/t-sql/statements/create-type-transact-sql) (UDTT).

Creating a single-column UDTT:
```sql
CREATE TYPE GuidTable AS TABLE
(
	Id UNIQUEIDENTIFIER PRIMARY KEY CLUSTERED
)
```
Once you have a suitable UDTT defined within a SQL Server database, you can use **TinyORM** to send arrays or lists of values as TVPs, which will be accessible as table variables:
```csharp
var db = DbContext.CreateDbContext(connString);

var data = Enumerable.Range(0,1000).Select(i=> Guid.NewGuid()).ToArray(); // let's generate some data
var tvp = data.AsTVP("GuidTable"); // using "GuidTable" UDTT created above
var result = await db.QueryAsync("select * from @tvp", new { tvp });
result.Select(row => row.Id).Dump(); // displays 1000 guids
```

Complex multi-column TVPs can be sent via a custom-built `DataTable` instance, instead of `.AsTVP()` helper.<br/>
[Memory-optimized](https://msdn.microsoft.com/en-us/library/dn535766.aspx) UDTTs have been tested to work as well.