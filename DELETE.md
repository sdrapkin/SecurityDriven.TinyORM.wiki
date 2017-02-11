Signature:
```csharp
QueryInfo QB.Delete(
    string tableName = null,
    string whereSql = null,
    TParamType whereParam = null
)
```

Getting the `tableName` from an existing class name:
```csharp
public class Person { ... }

string tableName = typeof(Person).Name.AsSqlName(); // .AsSqlName() is an extension method
```