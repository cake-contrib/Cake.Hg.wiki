## `CaseGuardAddCommandExtensions`

This class adds extension methods to the  class, for  the CaseGuard extension.
```csharp
public static class Mercurial.Extensions.CaseGuard.CaseGuardAddCommandExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `AddCommand` | WithoutCaseGuarding(this `AddCommand` command) | Completely skip checks related to case-collision problems. | 
| `AddCommand` | WithoutWindowsFileNameChecks(this `AddCommand` command) | Do not check filenames for Windows incompatibilities. | 
| `AddCommand` | WithOverrideCaseCollision(this `AddCommand` command) | Add files regardless of possible case-collision problems. | 


## `CaseGuardAddRemoveCommandExtensions`

This class adds extension methods to the  class, for  the CaseGuard extension.
```csharp
public static class Mercurial.Extensions.CaseGuard.CaseGuardAddRemoveCommandExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `AddRemoveCommand` | WithoutCaseGuarding(this `AddRemoveCommand` command) | Completely skip checks related to case-collision problems. | 
| `AddRemoveCommand` | WithoutWindowsFileNameChecks(this `AddRemoveCommand` command) | Do not check filenames for Windows incompatibilities. | 
| `AddRemoveCommand` | WithOverrideCaseCollision(this `AddRemoveCommand` command) | Add files regardless of possible case-collision problems. | 


## `CaseGuardExtension`

This class contains logic for the caseguard Mercurial extension.
```csharp
public static class Mercurial.Extensions.CaseGuard.CaseGuardExtension

```

Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsInstalled | Gets a value indicating whether the caseguard extension is installed and active. | 


