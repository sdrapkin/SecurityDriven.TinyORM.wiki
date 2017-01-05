## Install TinyORM From [NuGet](https://www.nuget.org/packages/TinyORM) ##
`Install-Package TinyORM`

## Write some code ##
```csharp
using SecurityDriven.TinyORM; // add "using" statement
```

```csharp
// create DbContext instance out of some connection string
var db = DbContext.CreateDbContext(connectionString:
  "Data Source=.\\SQL2012;Initial Catalog=tempdb;Integrated Security=True;Pooling=true;Max Pool Size=3000;");
```
> [..unfinished..]