## `LogEntryAuthorNode`

This class encapsulates a <author...> node in the log output.
```csharp
public class Mercurial.XmlSerializationTypes.LogEntryAuthorNode

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Email | Gets or sets the email address of the author of the log entry. | 
| `String` | Name | Gets or sets the name of the author of the log entry. | 


## `LogEntryCopyNode`

This class encapsulates a <copy...> node in the log output.
```csharp
public class Mercurial.XmlSerializationTypes.LogEntryCopyNode

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Destination | Gets or sets the destination of the copy. | 
| `String` | Source | Gets or sets the source of the copy. | 


## `LogEntryNode`

This class encapsulates a <logentry...> node in the log output.
```csharp
public class Mercurial.XmlSerializationTypes.LogEntryNode

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `LogEntryAuthorNode` | Author | Gets or sets the author of this log entry. | 
| `String` | Branch | Gets or sets the named branch this log entry is on. | 
| `String` | CommitMessage | Gets or sets the commit message of this log entry. | 
| `Collection<LogEntryCopyNode>` | Copies | Gets the copies, Add actions that are really copies of existing sources. | 
| `String` | Hash | Gets or sets the hash of this log entry. | 
| `Collection<LogEntryParentNode>` | Parents | Gets the collection of parents of this log entry. | 
| `Collection<LogEntryPathNode>` | PathActions | Gets the individual path actions of this log entry. | 
| `Int32` | Revision | Gets or sets the local revision number of this log entry. | 
| `Collection<LogEntryTagNode>` | Tags | Gets the tags of this log entry. | 
| `DateTime` | Timestamp | Gets or sets the timestamp of this log entry. | 


## `LogEntryParentNode`

This class encapsulates a <parent...> node in the log output.
```csharp
public class Mercurial.XmlSerializationTypes.LogEntryParentNode

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Hash | Gets or sets the hash of the parent log entry. | 
| `Int32` | Revision | Gets or sets the revision of the parent log entry. | 


## `LogEntryPathNode`

This class encapsulates a <path...> node in the log output.
```csharp
public class Mercurial.XmlSerializationTypes.LogEntryPathNode

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Action | Gets or sets the type of action performed on the path. | 
| `String` | Path | Gets or sets the path that was involved. | 


## `LogEntryTagNode`

This class encapsulates a <tag>...</tag> node in the log output.
```csharp
public class Mercurial.XmlSerializationTypes.LogEntryTagNode

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name | Gets or sets the name of the tag. | 


## `LogNode`

This class encapsulates a <log...> node in the log output.
```csharp
public class Mercurial.XmlSerializationTypes.LogNode

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Collection<LogEntryNode>` | LogEntries | Gets the collection of log entries of the log. | 


