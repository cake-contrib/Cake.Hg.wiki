## `MercurialVersion16`

This  implements version-specific methods for  Mercurial 1.6.
```csharp
public class Mercurial.Versions.MercurialVersion16
    : MercurialVersionPre18

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | MergeToolOption(`String` tool) | This method produces a collection of options and arguments to pass on the command line  to specify the merge tool. | 


## `MercurialVersionAttribute`

This attribute can be applied to  descendants  to specify which version(s) they apply to.
```csharp
public class Mercurial.Versions.MercurialVersionAttribute
    : Attribute, _Attribute, IComparable<MercurialVersionAttribute>, IEquatable<MercurialVersionAttribute>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Version` | FromVersion | Gets the  as a properly formatted , with missing  pieces appropriately set. | 
| `String` | FromVersionString | Gets the lower-bound of the supported version, inclusive. | 
| `Version` | ToVersion | Gets the  as a properly formatted , with missing  pieces appropriately set. | 
| `String` | ToVersionString | Gets the upper-bound of the supported version, inclusive. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | CompareTo(`MercurialVersionAttribute` other) | Compares the current object with another object of the same type. | 
| `Boolean` | Equals(`MercurialVersionAttribute` other) | Indicates whether the current object is equal to another object of the same type. | 
| `Boolean` | Equals(`Object` obj) | Indicates whether the current object is equal to another object of the same type. | 
| `Int32` | GetHashCode() | Returns the hash code for this instance. | 
| `Boolean` | IsMatch(`Version` version) | Determines if the specified version is a match against this attribute. | 


## `MercurialVersionBase`

This class, and its descendants implements version-specific features of Mercurial.
```csharp
public class Mercurial.Versions.MercurialVersionBase

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | MergeToolOption(`String` tool) | This method produces a collection of options and arguments to pass on the command line  to specify the merge tool. | 
| `void` | WaitForLocksToDissipate(`String` repositoryPath) | This method will wait for lingering POSIX-style file locks to dissipate before  continuing, to get around problems with such locks in pre-1.8 Mercurial. | 


Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `MercurialVersionBase` | Current | Gets the  that implements support for the current Mercurial version,  as identified by the  class. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AssignCurrent(`Version` version) | This method finds the correct  implementation,  based on the version. | 
| `MercurialVersionBase` | GetImplementationFor(`Version` version) | This method finds the correct  implementation,  based on the version. | 


## `MercurialVersionPre18`

This base class handles Mercurial < 1.8.
```csharp
public class Mercurial.Versions.MercurialVersionPre18
    : MercurialVersionBase

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | WaitForLocksToDissipate(`String` repositoryPath) | This method will wait for lingering POSIX-style file locks to dissipate before  continuing, to get around problems with such locks in pre-1.8 Mercurial. | 


