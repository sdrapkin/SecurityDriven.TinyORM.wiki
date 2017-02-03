Assume we have the following class:
```csharp
// contains "SequentialGuid" and quiery builder "QB"
using SecurityDriven.TinyORM.Helpers; 

public class Person
{
	public string Name { get; set; } = "[Default]";
	public Guid Id { get; set; } = SequentialGuid.NewSequentialGuid();
	public DateTime BirthDate { get; set;} = System.Data.SqlTypes.SqlDateTime.MinValue.Value;
}
```
Let's generate `SQL` to update a Person with a specific Id (`cf9fad7a-9775-28b9-7693-11e6ea3b1484`).
```csharp
var p = new Person()
{
	Id = new Guid("cf9fad7a-9775-28b9-7693-11e6ea3b1484"),
	Name = "John",
	BirthDate = new DateTime(1975,03,17)
};
p.Dump(); // shows nicely in LinqPad - comment out otherwise
// [Person]
//  Name      : "John"
//  Id        :  cf9fad7a-9775-28b9-7693-11e6ea3b1484
//  BirthDate :  1975-03-`7 00:00:00

var query = QB.Update(p);
query.Dump(); // shows nicely in LinqPad - comment out otherwise
// [QueryInfo]
// [SQL] : "UPDATE [Person] SET [Name]=@@Name,[Id]=@@Id,[BirthDate]=@@BirthDate WHERE Id=@w@Id"
// [ParameterMap] : [Key : Value]
//   "@@Name"      : "John"
//   "@@Id"        : cf9fad7a-9775-28b9-7693-11e6ea3b1484
//   "@@BirthDate" : 1975-03-17 00:00:00
//   "@@w@Id"      : cf9fad7a-9775-28b9-7693-11e6ea3b1484

await db.QueryAsync(query); // executing the built query
```