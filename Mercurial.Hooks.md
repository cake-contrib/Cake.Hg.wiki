## `IMercurialControllingHook`

This interface must be implementing by all controlling hooks.
```csharp
public interface Mercurial.Hooks.IMercurialControllingHook

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | TerminateHookAndCancelCommand(`Int32` exitCode, `String` message) | Terminates the hook and cancels the Mercurial command being executed. | 
| `void` | TerminateHookAndCancelCommand() | Terminates the hook and cancels the Mercurial command being executed. | 
| `void` | TerminateHookAndCancelCommand(`Int32` exitCode) | Terminates the hook and cancels the Mercurial command being executed. | 
| `void` | TerminateHookAndProceed() | Terminates the hook program and allows the Mercurial command being hooked to proceed as normal. | 


## `MercurialChangeGroupHook`

This  descendant implements the  code necessary to handle the "changegroup" hook:  This is run after a group of changesets has been brought into the repository from elsewhere.
```csharp
public class Mercurial.Hooks.MercurialChangeGroupHook
    : MercurialHookBase

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | FirstRevision | Gets the  of the first changeset. | 
| `String` | Source | Gets the source type of the incoming changesets. | 
| `String` | Url | Gets the source of the incoming changesets. | 


## `MercurialCommandHookArgumentsCollection`

This class is used by  and  to  hold the positional arguments to the Mercurial command.
```csharp
public class Mercurial.Hooks.MercurialCommandHookArgumentsCollection
    : IEnumerable<String>, IEnumerable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count | Gets the number of positional arguments to the Mercurial command. | 
| `String` | Item | Gets the positional argument to the Mercurial command by its index, 0-based. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerator<String>` | GetEnumerator() | Returns an enumerator that iterates through the collection. | 


## `MercurialCommandHookDataStructureBase`

This is the base class for  and
```csharp
public class Mercurial.Hooks.MercurialCommandHookDataStructureBase

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | ParseValue(`String` optionsCombined, `Int32&` index) | Parses the value at the given position and returns it. | 


## `MercurialCommandHookDictionary`

This class is used by  and  to  hold the options to the Mercurial command.
```csharp
public class Mercurial.Hooks.MercurialCommandHookDictionary
    : MercurialCommandHookDataStructureBase, IDictionary<String, Object>, ICollection<KeyValuePair<String, Object>>, IEnumerable<KeyValuePair<String, Object>>, IEnumerable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count | Gets the number of elements contained in the . | 
| `Boolean` | IsReadOnly | Gets a value indicating whether the  is read-only. | 
| `Object` | Item | Gets or sets the element with the specified key. | 
| `ICollection<String>` | Keys | Gets an  containing the keys of the . | 
| `ICollection<Object>` | Values | Gets an  containing the values in the . | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`String` key, `Object` value) | Always throws  since this  is read-only. | 
| `void` | Add(`KeyValuePair<String, Object>` item) | Always throws  since this  is read-only. | 
| `void` | Clear() | Always throws  since this  is read-only. | 
| `Boolean` | Contains(`KeyValuePair<String, Object>` item) | Determines whether the  contains a specific value. | 
| `Boolean` | ContainsKey(`String` key) | Determines whether the  contains an element with the specified key. | 
| `void` | CopyTo(`KeyValuePair`2[]` array, `Int32` arrayIndex) | Copies the elements of the  to  an , starting at a particular  index. | 
| `IEnumerator<KeyValuePair<String, Object>>` | GetEnumerator() | Returns an enumerator that iterates through the collection. | 
| `Boolean` | Remove(`String` key) | Always throws  since this  is read-only. | 
| `Boolean` | Remove(`KeyValuePair<String, Object>` item) | Always throws  since this  is read-only. | 
| `Boolean` | TryGetValue(`String` key, `Object&` value) | Gets the value associated with the specified key. | 


## `MercurialCommandHookPatternCollection`

This class is used by  and  to  hold the options to the Mercurial command.
```csharp
public class Mercurial.Hooks.MercurialCommandHookPatternCollection
    : MercurialCommandHookDataStructureBase, IList<Object>, ICollection<Object>, IEnumerable<Object>, IEnumerable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count | Gets the number of elements contained in the . | 
| `Boolean` | IsReadOnly | Gets a value indicating whether the  is read-only. | 
| `Object` | Item | Gets or sets the element at the specified index. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`Object` item) | Adds an item to the . | 
| `void` | Clear() | Removes all items from the . | 
| `Boolean` | Contains(`Object` item) | Determines whether the  contains a specific value. | 
| `void` | CopyTo(`Object[]` array, `Int32` arrayIndex) | Copies the elements of the  to an , starting at a particular  index. | 
| `IEnumerator<Object>` | GetEnumerator() | Returns an enumerator that iterates through the collection. | 
| `Int32` | IndexOf(`Object` item) | Determines the index of a specific item in the . | 
| `void` | Insert(`Int32` index, `Object` item) | Inserts an item to the  at the specified index. | 
| `Boolean` | Remove(`Object` item) | Removes the first occurrence of a specific object from the . | 
| `void` | RemoveAt(`Int32` index) | Removes the  item at the specified index. | 


## `MercurialCommitHook`

This  descendant implements the  code necessary to handle the "commit" hook:  This is run after a new changeset has been created in the local repository.
```csharp
public class Mercurial.Hooks.MercurialCommitHook
    : MercurialHookBase

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | CommittedRevision | Gets the  identifying the revision that was committed. | 
| `RevSpec` | LeftParentRevision | Gets the  identifying the left parent of the changeset  that was committed. | 
| `RevSpec` | RightParentRevision | Gets the  identifying the left parent of the changeset  that was committed; or null if this is not a merge changeset. | 


## `MercurialControllingHookBase`

This is the base class for Mercurial hook type implementations that are of type "controlling", that is  that they can determine whether the Mercurial command being executed is allowed to proceed or not.
```csharp
public class Mercurial.Hooks.MercurialControllingHookBase
    : MercurialHookBase, IMercurialControllingHook

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | TerminateHookAndCancelCommand(`Int32` exitCode, `String` message) | Terminates the hook and cancels the Mercurial command being executed. | 
| `void` | TerminateHookAndCancelCommand() | Terminates the hook and cancels the Mercurial command being executed. | 
| `void` | TerminateHookAndCancelCommand(`Int32` exitCode) | Terminates the hook and cancels the Mercurial command being executed. | 
| `void` | TerminateHookAndProceed() | Terminates the hook program and allows the Mercurial command being hooked to proceed as normal. | 


## `MercurialHookBase`

This is the base class for Mercurial hook type implementations.
```csharp
public class Mercurial.Hooks.MercurialHookBase

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Repository` | Repository | Gets the  the hook is executing in. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | LoadRevision(`String` environmentVariableName) | Loads a  from a hash specified by  an environment variable. | 


## `MercurialIncomingHook`

This  descendant implements the  code necessary to handle the "incoming" hook:  This is run once for each new changeset that is brought into the repository from elsewhere.
```csharp
public class Mercurial.Hooks.MercurialIncomingHook
    : MercurialHookBase

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | Revision | Gets the  of the changeset that was brought into the repository. | 
| `String` | Source | Gets the source of the operation. | 
| `String` | Url | Gets the source of the incoming changesets. | 


## `MercurialListKeysHook`

This  descendant implements the  code necessary to handle the "listkeys" hook:  This is run after listing pushkeys (like bookmarks) in the repository.
```csharp
public class Mercurial.Hooks.MercurialListKeysHook
    : MercurialHookBase

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Namespace | Gets the namespace the keys was listed from. | 
| `MercurialCommandHookDictionary` | Values | Gets the dictionary containing the keys and values that was listed. | 


## `MercurialOutgoingHook`

This  descendant implements the  code necessary to handle the "outgoing" hook:  This is run after sending changes from local repository to another.
```csharp
public class Mercurial.Hooks.MercurialOutgoingHook
    : MercurialHookBase

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | FirstRevision | Gets the  of the first changeset that was sent. | 
| `String` | Source | Gets the source of the operation. | 
| `String` | Url | Gets the url of the remote repository, if known. | 


## `MercurialPostCommandHook`

This  descendant implements the  code necessary to handle the "post-command" hook:  This is run after the command itself has finished executing.
```csharp
public class Mercurial.Hooks.MercurialPostCommandHook
    : MercurialControllingHookBase, IMercurialControllingHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `MercurialCommandHookArgumentsCollection` | Arguments | Gets the collection of arguments to the command. | 
| `Int32` | ExitCode | Gets the exit code of the Mercurial command that finished executing. | 
| `MercurialCommandHookDictionary` | Options | Gets the collection of options to the command. | 
| `MercurialCommandHookPatternCollection` | Patterns | Gets the collection of patterns given to the command. | 


## `MercurialPreChangegroupHook`

This  descendant implements the  code necessary to handle the "prechangegroup" hook:  This is run before a changegroup is added via push, pull, or bundle.
```csharp
public class Mercurial.Hooks.MercurialPreChangegroupHook
    : MercurialControllingHookBase, IMercurialControllingHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Url | Gets the url from which the changes will come in. | 


## `MercurialPreCommandHook`

This  descendant implements the  code necessary to handle the "pre-command" hook:  This is run before the command itself has started executing.
```csharp
public class Mercurial.Hooks.MercurialPreCommandHook
    : MercurialControllingHookBase, IMercurialControllingHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `MercurialCommandHookArgumentsCollection` | Arguments | Gets the collection of arguments to the command. | 
| `MercurialCommandHookDictionary` | Options | Gets the collection of options to the command. | 
| `MercurialCommandHookPatternCollection` | Patterns | Gets the collection of patterns given to the command. | 


## `MercurialPreCommitHook`

This  descendant implements the  code necessary to handle the "precommit" hook:  This is run before starting a commit (note, the commit command has started executing, and can have addes files, etc.  See the MercurialPreCommitCommandHook for a way to intercept the entire commit command.)
```csharp
public class Mercurial.Hooks.MercurialPreCommitHook
    : MercurialControllingHookBase, IMercurialControllingHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | LeftParentRevision | Gets the  identifying the left parent of the changeset  that was committed. | 
| `RevSpec` | RightParentRevision | Gets the  identifying the left parent of the changeset  that was committed; or null if this is not a merge changeset. | 


## `MercurialPreListKeysHook`

This  descendant implements the  code necessary to handle the "prelistkeys" hook:  This is run before listing pushkeys (like bookmarks) in the repository.
```csharp
public class Mercurial.Hooks.MercurialPreListKeysHook
    : MercurialControllingHookBase, IMercurialControllingHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Namespace | Gets the namespace the keys are listed from. | 


## `MercurialPreOutgoingHook`

This  descendant implements the  code necessary to handle the "preoutgoing" hook:  This is run before collecting changes to send from the local repository to another.
```csharp
public class Mercurial.Hooks.MercurialPreOutgoingHook
    : MercurialControllingHookBase, IMercurialControllingHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Source | Gets the source of the operation. | 
| `String` | Url | Gets the url of the remote repository, if known. | 


## `MercurialPrePushKeyHook`

This  descendant implements the  code necessary to handle the "prepushkey" hook:  This is run before a pushkey (like a bookmark) is added to the repository.
```csharp
public class Mercurial.Hooks.MercurialPrePushKeyHook
    : MercurialControllingHookBase, IMercurialControllingHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name | Gets the name of the key that was pushed. | 
| `String` | Namespace | Gets the namespace the key was pushed to. | 
| `String` | NewValue | Gets the new value of the key. | 
| `String` | OldValue | Gets the old value of the key. | 


## `MercurialPreTagHook`

This  descendant implements the  code necessary to handle the "pretag" hook:  This is run before creating a tag.
```csharp
public class Mercurial.Hooks.MercurialPreTagHook
    : MercurialControllingHookBase, IMercurialControllingHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsLocal | Gets a value indicating whether the tag is a local tag or one that has been  added to the repository. | 
| `String` | Name | Gets the name of the tag that was created. | 
| `RevSpec` | Revision | Gets the  of the changeset that was tagged. | 


## `MercurialPreTransactionChangegroupHook`

This  descendant implements the  code necessary to handle the "pretxnchangegroup" hook:  This is run after a changegroup has been added via push, pull, or unbundle, but before the transaction has  been committed.
```csharp
public class Mercurial.Hooks.MercurialPreTransactionChangegroupHook
    : MercurialControllingHookBase, IMercurialControllingHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | FirstRevision | Gets the  of the first changeset. | 
| `String` | Url | Gets the source of the incoming changesets. | 


## `MercurialPreTransactionCommitHook`

This  descendant implements the  code necessary to handle the "pretxncommit" hook:  This is run after a changeset has been created but the transaction not yet committed.
```csharp
public class Mercurial.Hooks.MercurialPreTransactionCommitHook
    : MercurialControllingHookBase, IMercurialControllingHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | CommittedRevision | Gets the  identifying the revision that was committed. | 
| `RevSpec` | LeftParentRevision | Gets the  identifying the left parent of the changeset  that was committed. | 
| `RevSpec` | RightParentRevision | Gets the  identifying the left parent of the changeset  that was committed; or null if this is not a merge changeset. | 


## `MercurialPreUpdateHook`

This  descendant implements the  code necessary to handle the "preupdate" hook:  This is run before updating the working directory.
```csharp
public class Mercurial.Hooks.MercurialPreUpdateHook
    : MercurialControllingHookBase, IMercurialControllingHook

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsMerge | Gets a value indicating whether the current changeset is a merge. | 
| `RevSpec` | LeftParentRevision | Gets the  identifying the left parent of the changeset. | 
| `RevSpec` | RightParentRevision | Gets the  identifying the right parent of the changeset. | 


## `MercurialPushKeyHook`

This  descendant implements the  code necessary to handle the "pushkey" hook:  This is run after a pushkey (like a bookmark) has been added to the repository.
```csharp
public class Mercurial.Hooks.MercurialPushKeyHook
    : MercurialHookBase

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name | Gets the name of the key that was pushed. | 
| `String` | Namespace | Gets the namespace the key was pushed to. | 
| `String` | NewValue | Gets the new value of the key. | 
| `String` | OldValue | Gets the old value of the key. | 


## `MercurialTagHook`

This  descendant implements the  code necessary to handle the "tag" hook:  This is run after a tag has been created.
```csharp
public class Mercurial.Hooks.MercurialTagHook
    : MercurialHookBase

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsLocal | Gets a value indicating whether the tag is a local tag or one that has been  added to the repository. | 
| `String` | Name | Gets the name of the tag that was created. | 
| `RevSpec` | Revision | Gets the  of the changeset that was tagged. | 


## `MercurialUpdateHook`

This  descendant implements the  code necessary to handle the "update" hook:  This is run after updating the working directory.
```csharp
public class Mercurial.Hooks.MercurialUpdateHook
    : MercurialHookBase

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsMerge | Gets a value indicating whether the current changeset is a merge. | 
| `RevSpec` | LeftParentRevision | Gets the  identifying the left parent of the changeset. | 
| `RevSpec` | RightParentRevision | Gets the  identifying the right parent of the changeset. | 
| `Boolean` | WasSuccessful | Gets a value indicating whether the update was successful. | 


