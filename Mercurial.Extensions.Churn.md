## `ChurnCommand`

This class implements the "hg churn" extension command ():  calculate histogram of changes to the repository.
```csharp
public class Mercurial.Extensions.Churn.ChurnCommand
    : IncludeExcludeCommandBase<ChurnCommand>, ICommand, IMercurialCommand, IMercurialCommand<IEnumerable<ChurnGroup>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Nullable<DateTime>` | Date | Gets or sets the date to show the log for, or null if no filtering on date should be done.  Default is null. | 
| `String` | GroupTemplate | Gets or sets the formatting template to group changesets/lines by. | 
| `IEnumerable<ChurnGroup>` | Result | Gets the result from the command line execution, as an appropriately typed value. | 
| `Collection<RevSpec>` | Revisions | Gets the collection of  to process/include. | 
| `Int32` | Timeout | Gets or sets the timeout to use when executing Mercurial commands, in  seconds. Default is 600 (10 minutes) for the . | 
| `ChurnUnit` | Unit | Gets or sets the unit of measurement to use when reporting. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `ChurnCommand` | WithDate(`DateTime` value) | Sets the  property to the specified value and  returns this  instance. | 
| `ChurnCommand` | WithGroupTemplate(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `ChurnCommand` | WithRevision(`RevSpec` value) | Adds the value to the  collection property and  returns this  instance. | 
| `ChurnCommand` | WithUnit(`ChurnUnit` value) | Sets the  property to the specified value and  returns this  instance. | 


## `ChurnExtension`

This class contains logic for the caseguard Mercurial extension.
```csharp
public static class Mercurial.Extensions.Churn.ChurnExtension

```

Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsInstalled | Gets a value indicating whether the caseguard extension is installed and active. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<ChurnGroup>` | Churn(this `Repository` repository, `ChurnCommand` command = null) | Calculates the churn report; a histogram of changes to the repository. | 


## `ChurnGroup`

This class is returned by the .
```csharp
public class Mercurial.Extensions.Churn.ChurnGroup

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Additions | Gets the number of lines or changesets (see ) added by the  we're reporting for. | 
| `String` | GroupName | Gets the name of the group we're reporting for. | 
| `Int32` | Removals | Gets the number of lines removed by the  we're reporting for. | 
| `Int32` | Total | Gets the number of changes (lines or changesets, see ) reported for the  we're reporting for. | 
| `ChurnUnit` | Unit | Gets the  we're reporting in. | 


## `ChurnUnit`

This enum is used by the  class to specify what unit of measurement we're going to report in.
```csharp
public enum Mercurial.Extensions.Churn.ChurnUnit
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Lines | The churn command is reporting the number of lines added and removed by each person. | 
| `1` | Changesets | The churn command is reporting the number of changesets added by each person. | 


