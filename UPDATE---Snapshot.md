You can create a **snapshot** of any .NET object, and compare/diff multiple snapshots. Snapshots capture values of all public properties. Snapshot comparison produces a `Predicate<string>` which returns either `true` (_a property name has different snapshot values_) or `false` (_a property name has matching snapshot values_).

The diff'ed snapshot predicate will also be reference-equal to `Snapshot.NoDifference` predicate when both snapshots are identical (_matching property names with matching values_).

The diff'ed snapshot predicate can be passed into `QB.Update(...Predicate<string> propFilter = null)` to update only those properties which have been changed between snapshots and for which `propFilter` returns `true`.