## `ArgumentAttribute`

This attribute can be applied to properties of command classes to provide  the Mercurial executable with options, based on the properties of  the command class.
```csharp
public abstract class Mercurial.Attributes.ArgumentAttribute
    : Attribute, _Attribute

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String[]` | GetOptions(`Object` propertyValue) | Gets a collection of options or arguments to pass to the Mercurial  executable, based on the property value from the command class. | 


## `BooleanArgumentAttribute`

This attribute can be applied to bool-properties in option classes,  to specify the option to pass to the executable in case of  a false or true value. By default, no options  will be sent for either value.
```csharp
public class Mercurial.Attributes.BooleanArgumentAttribute
    : ArgumentAttribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | FalseOption | Gets or sets the option to pass to the Mercurial executable if  the tagged bool property has a false value,  or  if no option should be passed in  that case. | 
| `String` | TrueOption | Gets or sets the option to pass to the Mercurial executable if  the tagged bool property has a true value,  or  if no option should be passed in  that case. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String[]` | GetOptions(`Object` propertyValue) | Gets a collection of options or arguments to pass to the Mercurial  executable, based on the property value from the options class. | 


## `DateTimeArgumentAttribute`

This attribute can be applied to nullable properties in option classes,  to specify the option to pass to the executable in case  of a null value, or the option to pass before the property  value itself.
```csharp
public class Mercurial.Attributes.DateTimeArgumentAttribute
    : ArgumentAttribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Format | Gets or sets the format to use for the  property value.  If null or empty string, use the default format. Default is null. | 
| `String` | NonNullOption | Gets or sets the option to specify before the property value when  passing it to the Mercurial executable. If ,  only the property value itself will be passed. | 
| `String` | NullOption | Gets or sets the option to pass to the Mercurial executable if the  property value is null. If ,  no option will be passed in this case. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String[]` | GetOptions(`Object` propertyValue) | Gets a collection of options or arguments to pass to the Mercurial  executable, based on the property value from the options class. | 


## `EnumArgumentAttribute`

This attribute can be applied to enum-properties in option classes,  to specify the arguments to pass to the executable in case of  each possible enum value for the property. Note that usage of any enum values that  don't have a corresponding  will be ignored.
```csharp
public class Mercurial.Attributes.EnumArgumentAttribute
    : ArgumentAttribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Argument1 | Gets the first argument that the  is mapped to,  or  if there is no argument. | 
| `String` | Argument2 | Gets the second argument that the  is mapped to,  or  if there is no second argument. | 
| `Boolean` | IsBitmask | Gets or sets a value indicating whether the enum value is a bitmask value (see )  or not. | 
| `Object` | Value | Gets the enum value to map the arguments to. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String[]` | GetOptions(`Object` propertyValue) | Gets a collection of options or arguments to pass to the Mercurial  executable, based on the property value from the command class. | 


## `NullableArgumentAttribute`

This attribute can be applied to nullable properties in option classes,  to specify the option to pass to the executable in case  of a null value, or the option to pass before the property  value itself.
```csharp
public class Mercurial.Attributes.NullableArgumentAttribute
    : ArgumentAttribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | NonNullOption | Gets or sets the option to specify before the property value when  passing it to the Mercurial executable. If ,  only the property value itself will be passed. | 
| `String` | NullOption | Gets or sets the option to pass to the Mercurial executable if the  property value is null. If ,  no option will be passed in this case. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String[]` | GetOptions(`Object` propertyValue) | Gets a collection of options or arguments to pass to the Mercurial  executable, based on the property value from the options class. | 


## `RepeatableArgumentAttribute`

This attribute can be applied to collection-properties in option classes,  to specify the option to prefix each element in the collection with,  when building the command line arguments for the Mercurial executable.
```csharp
public class Mercurial.Attributes.RepeatableArgumentAttribute
    : ArgumentAttribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Option | Gets or sets the option prefix to use for each element in the collection. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String[]` | GetOptions(`Object` propertyValue) | Gets a collection of options or arguments to pass to the Mercurial  executable, based on the property value from the options class. | 


