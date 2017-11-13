## `ClientConfigurationCollection`

This class encapsulates the Mercurial command line client configuration information.
```csharp
public class Mercurial.Configuration.ClientConfigurationCollection
    : IEnumerable<ConfigurationEntry>, IEnumerable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Sections | Gets a collection of section names from the configuration. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerator<ConfigurationEntry>` | GetEnumerator() | Returns an enumerator that iterates through the collection. | 
| `IEnumerable<String>` | GetNamesForSection(`String` sectionName) | Gets a collection of configuration entry names for the given  section, or an empty collection if no such section exists. | 
| `String` | GetValue(`String` sectionName, `String` name) | Gets the value of the specified configuration entry from  the specified section. | 
| `void` | Refresh() | Refreshes the client configuration information by calling the Mercurial command line  client and asking it to report the current configuration. | 
| `Boolean` | ValueExists(`String` sectionName, `String` name) | Gets whether a specific value exists in the configuration file. Note that the value  of the configuration entry can be empty (ie. ), all this method  checks is whether there was a line with "section.name=" present. | 


