## `AboutGuiCommand`

Implements the TortoiseHg "about" command:  Show the "About TortoiseHg" dialog.
```csharp
public class Mercurial.Gui.AboutGuiCommand
    : GuiCommandBase<AboutGuiCommand>, ICommand, IGuiCommand

```

## `AddGuiCommand`

Implements the TortoiseHg "add" command:  Add files.
```csharp
public class Mercurial.Gui.AddGuiCommand
    : FilesBasedGuiCommandBase<AddGuiCommand>, ICommand, IGuiCommand

```

## `AnnotateGuiCommand`

Implements the TortoiseHg "annotate" command:  Annotate dialog.
```csharp
public class Mercurial.Gui.AnnotateGuiCommand
    : BrowserGuiCommandBase<AnnotateGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | File | Gets or sets the file to annotate.  Default value is String.Empty. | 
| `Nullable<Int32>` | LineNumber | Gets or sets the line number to open the annotation to.  Default value is 0. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `AnnotateGuiCommand` | WithFile(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `AnnotateGuiCommand` | WithLineNumber(`Int32` value) | Sets the  property to the specified value and  returns this  instance. | 


## `ArchiveGuiCommand`

Implements the TortoiseHg "archive" command ():  Create an unversioned archive of a repository revision.
```csharp
public class Mercurial.Gui.ArchiveGuiCommand
    : GuiCommandBase<ArchiveGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | Revision | Gets or sets the  to archive. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ArchiveGuiCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `BackoutGuiCommand`

Implements the TortoiseHg "backout" command:  Backout tool.
```csharp
public class Mercurial.Gui.BackoutGuiCommand
    : GuiCommandBase<BackoutGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Merge | Gets or sets a value indicating whether to merge with old dirstate parent after backout.  Default is false. | 
| `RevSpec` | Parent | Gets or sets the  of the parent to choose when backing out merge. | 
| `RevSpec` | Revision | Gets or sets the  to back out. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `BackoutGuiCommand` | WithMerge(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `BackoutGuiCommand` | WithParent(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 
| `BackoutGuiCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `BisectGuiCommand`

Implements the TortoiseHg "bisect" command:  Show the bisect dialog.
```csharp
public class Mercurial.Gui.BisectGuiCommand
    : GuiCommandBase<BisectGuiCommand>, ICommand, IGuiCommand

```

## `BrowserGuiCommandBase<T>`

This is the base class for  and .
```csharp
public abstract class Mercurial.Gui.BrowserGuiCommandBase<T>
    : GuiCommandBase<T>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | Revision | Gets or sets the  to annotate or show the manifest for.  Default value is null. | 
| `String` | SearchPattern | Gets or sets the initial search pattern.  Default value is . | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this command instance. | 
| `T` | WithSearchPattern(`String` value) | Sets the  property to the specified value and  returns this command instance. | 


## `CloneGuiCommand`

Implements the TortoiseHg "clone" command ():  Clone a repository.
```csharp
public class Mercurial.Gui.CloneGuiCommand
    : GuiCommandBase<CloneGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `String` | Branch | Gets or sets the branch to include in the clone. If empty, include every branch  from the source repository. Default is empty. | 
| `Boolean` | CompressedTransfer | Gets or sets a value indicating whether to use compressed transfer or not. Over LAN, uncompressed is faster, otherwise  compressed is most likely faster. Default is true. | 
| `RevSpec` | IncludeRevision | Gets or sets the revision to include in the clone. If null, include every changeset  from the source repository.  Default is null. | 
| `String` | Source | Gets or sets the source path or Uri to clone from. | 
| `Boolean` | Update | Gets or sets a value indicating whether to update the clone with a working folder.  Default is true. | 
| `RevSpec` | UpdateToRevision | Gets or sets the  to update the working  folder to, or null to update to the tip. Default is null. | 
| `Boolean` | UsePullProtocol | Gets or sets a value indicating whether to use the pull protocol to copy metadata.  Default is false. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `CloneGuiCommand` | WithBranch(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CloneGuiCommand` | WithCompressedTransfer(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CloneGuiCommand` | WithIncludeRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CloneGuiCommand` | WithSource(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CloneGuiCommand` | WithUpdate(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CloneGuiCommand` | WithUpdateToRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `CommitGuiCommand`

Implements the TortoiseHg "commit" command ():  Commit changes in the working folder to the repository.
```csharp
public class Mercurial.Gui.CommitGuiCommand
    : FilesBasedGuiCommandBase<CommitGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | OverrideAuthor | Gets or sets the username to use when committing;  or  to use the username configured in the repository or by  the current user. Default is . | 
| `Nullable<DateTime>` | OverrideTimestamp | Gets or sets the timestamp  to use when committing;  or null which means use the current date and time. Default is null. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `CommitGuiCommand` | WithOverrideAuthor(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CommitGuiCommand` | WithOverrideTimestamp(`DateTime` value) | Sets the  property to the specified value and  returns this  instance. | 


## `CopyGuiCommand`

Implements the TortoiseHg "copy" command:  Copy dialog.
```csharp
public class Mercurial.Gui.CopyGuiCommand
    : MoveCopyRenameGuiCommandBase<CopyGuiCommand>, ICommand, IGuiCommand

```

## `DatamineGuiCommand`

Implements the TortoiseHg "datamine" command:  Search the repository.
```csharp
public class Mercurial.Gui.DatamineGuiCommand
    : GuiCommandBase<DatamineGuiCommand>, ICommand, IGuiCommand

```

## `DiffGuiCommand`

Implements the TortoiseHg "vdiff" command:  Launch the visual diff tool.
```csharp
public class Mercurial.Gui.DiffGuiCommand
    : FilesBasedGuiCommandBase<DiffGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | BundleFile | Gets or sets the bundle file to preview. | 
| `RevSpec` | Changeset | Gets or sets the specific changeset to view in the diff tool. | 
| `RevSpec` | Revisions | Gets or sets the revision  that identifies the revision or the  revision range to view a diff of.  Default value is null. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `DiffGuiCommand` | WithBundleFile(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `DiffGuiCommand` | WithChangeset(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 
| `DiffGuiCommand` | WithRevisions(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `DragCopyGuiCommand`

Implements the TortoiseHg "drag_copy" command:  Copy the selected files to the desired directory.
```csharp
public class Mercurial.Gui.DragCopyGuiCommand
    : DragCopyMoveGuiCommandBase<DragCopyGuiCommand>, ICommand, IGuiCommand

```

## `DragCopyMoveGuiCommandBase<T>`

This is the base class for  and .
```csharp
public abstract class Mercurial.Gui.DragCopyMoveGuiCommandBase<T>
    : GuiCommandBase<T>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Destination | Gets or sets the destination directory to copy or move the files to.  Default value is . | 
| `Collection<String>` | SourceFiles | Gets the collection of files to copy or move. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `T` | WithDestination(`String` value) | Sets the  property to the specified value and  returns this command instance. | 
| `T` | WithSourceFiles(`String[]` values) | Adds all the values to the  collection property and  returns this command instance. | 


## `DragMoveGuiCommand`

Implements the TortoiseHg "drag_move" command:  Move the selected files to the desired directory.
```csharp
public class Mercurial.Gui.DragMoveGuiCommand
    : DragCopyMoveGuiCommandBase<DragMoveGuiCommand>, ICommand, IGuiCommand

```

## `EditIgnoreFiltersGuiCommand`

Implements the TortoiseHg "hgignore" command ():  Show the TortoiseHg dialog for editing ignore filters.
```csharp
public class Mercurial.Gui.EditIgnoreFiltersGuiCommand
    : GuiCommandBase<EditIgnoreFiltersGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | FileName | Gets or sets the filename to show in the dialog initially. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `EditIgnoreFiltersGuiCommand` | WithFileName(`String` value) | Sets the  property to the specified value and  returns this  instance. | 


## `EmailGuiCommand`

Implements the TortoiseHg "email" command:  Send changesets by email.
```csharp
public class Mercurial.Gui.EmailGuiCommand
    : GuiCommandBase<EmailGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Collection<RevSpec>` | Revisions | Gets the collection of revisions to send by email. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `EmailGuiCommand` | WithRevisions(`RevSpec[]` values) | Adds all the values to the  collection property and  returns this  instance. | 


## `FilesBasedGuiCommandBase<T>`

This is the base class for option classes for various commands for  the TortoiseHg client, that have a Files collection property
```csharp
public abstract class Mercurial.Gui.FilesBasedGuiCommandBase<T>
    : GuiCommandBase<T>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Collection<String>` | Files | Gets the collection of files to pass to the command. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Cleanup() | Override this method to implement code that will execute after command  line execution. | 
| `T` | WithFiles(`String[]` values) | Adds all the values to the  collection property and  returns this command instance. | 


## `ForgetGuiCommand`

Implements the TortoiseHg "forget" command:  Show file status viewer in "forget mode".
```csharp
public class Mercurial.Gui.ForgetGuiCommand
    : FilesBasedGuiCommandBase<ForgetGuiCommand>, ICommand, IGuiCommand

```

## `GuessGuiCommand`

Implements the TortoiseHg "guess" command ():  Guess previous renames or copies.
```csharp
public class Mercurial.Gui.GuessGuiCommand
    : GuiCommandBase<GuessGuiCommand>, ICommand, IGuiCommand

```

## `GuiClient`

This class encapsulates the Mercurial TortoiseHg client application.
```csharp
public static class Mercurial.Gui.GuiClient

```

Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ClientPath | Gets the path to the TortoiseHg client executable. | 
| `GuiClientType` | ClientType | Gets or sets which type of client to use. Note that  setting this property will attempt to locate that client, and if that can't be done,  the property won't change and an  will be thrown. | 
| `Version` | CurrentVersion | Gets the version of the TortoiseHg client installed and in use, that was detected during  startup of the Mercurial.Net library. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AboutGui(`AboutGuiCommand` command = null) | Show the about dialog for TortoiseHg. | 
| `void` | AddGui(this `Repository` repository, `AddGuiCommand` command = null) | Add files to the repository. | 
| `void` | AnnotateGui(this `Repository` repository, `AnnotateGuiCommand` command) | Show the TortoiseHg annotate dialog. | 
| `void` | AnnotateGui(this `Repository` repository, `String` file, `AnnotateGuiCommand` command = null) | Show the TortoiseHg annotate dialog. | 
| `void` | ArchiveGui(this `Repository` repository, `ArchiveGuiCommand` command = null) | Show the TortoiseHg dialog for creating an unversioned archive from  a working folder. | 
| `void` | BackoutGui(this `Repository` repository, `BackoutGuiCommand` command = null) | Backout tool. | 
| `IAsyncResult` | BeginExecute(this `Repository` repository, `IGuiCommand` command, `AsyncCallback` callback) | Executes the given  command against  the Mercurial repository, asynchronously. | 
| `void` | BisectGui(this `Repository` repository, `BisectGuiCommand` command = null) | Bisect tool. | 
| `void` | CloneGui(this `Repository` repository, `CloneGuiCommand` command = null) | Show the TortoiseHg dialog for cloning a repository. | 
| `void` | CommitGui(this `Repository` repository, `CommitGuiCommand` command = null) | Show the TortoiseHg dialog for commiting changes to the repository. | 
| `void` | CopyGui(this `Repository` repository, `String` source, `String` destination, `CopyGuiCommand` command = null) | Show the copy file dialog. | 
| `void` | CopyGui(this `Repository` repository, `CopyGuiCommand` command = null) | Show the copy file dialog. | 
| `void` | DatamineGui(this `Repository` repository, `DatamineGuiCommand` command = null) | Show the TortoiseHg dialog for datamining, searching the repository. | 
| `void` | DiffGui(this `Repository` repository, `RevSpec` revisions, `DiffGuiCommand` command = null) | Launch the visual diff tool. | 
| `void` | DiffGui(this `Repository` repository, `DiffGuiCommand` command = null) | Launch the visual diff tool. | 
| `void` | DragCopyGui(this `Repository` repository, `String` file, `String` destination, `DragCopyGuiCommand` command = null) | Copy the selected files to the desired directory. | 
| `void` | DragCopyGui(this `Repository` repository, `DragCopyGuiCommand` command) | Copy the selected files to the desired directory. | 
| `void` | DragMoveGui(this `Repository` repository, `String` file, `String` destination, `DragMoveGuiCommand` command = null) | Move the selected files to the desired directory. | 
| `void` | DragMoveGui(this `Repository` repository, `DragMoveGuiCommand` command) | Move the selected files to the desired directory. | 
| `void` | EditIgnoreFiltersGui(this `Repository` repository, `EditIgnoreFiltersGuiCommand` command = null) | Show the TortoiseHg dialog for editing ignore filters for the repository. | 
| `void` | EmailGui(this `Repository` repository, `EmailGuiCommand` command = null) | Send changesets by email. | 
| `void` | EndExecute(this `Repository` repository, `IAsyncResult` result) | Finalizes the asynchronous execution started with . | 
| `void` | Execute(this `Repository` repository, `IGuiCommand` command) | Executes the given  command against  the Mercurial repository. | 
| `void` | ForgetGui(this `Repository` repository, `ForgetGuiCommand` command = null) | Show the TortoiseHg dialog for forgetting tracked files. | 
| `Boolean` | GetClientAvailability(`GuiClientType` clientType) | Determines if the specified client type is available on this system. | 
| `Version` | GetVersion() | Gets the version of the TortoiseHg client installed and in use. Note that  and  can be 0 for major and minor versions of TortoiseHg. | 
| `void` | GuessGui(this `Repository` repository, `GuessGuiCommand` command = null) | Show the TortoiseHg dialog for guessing previous renames or copies. | 
| `void` | ImportGui(this `Repository` repository, `ImportGuiCommand` command = null) | Show the TortoiseHg dialog for importing patches into the repository or the patch queue. | 
| `void` | InitGui(this `Repository` repository, `InitGuiCommand` command = null) | Show the TortoiseHg dialog for initializing a new repository. | 
| `void` | LogGui(this `Repository` repository, `LogGuiCommand` command = null) | Open the repository explorer for the repository. | 
| `void` | ManifestGui(this `Repository` repository, `ManifestGuiCommand` command = null) | Display the current or given revision of the project manifest. | 
| `void` | MergeGui(this `Repository` repository, `MergeGuiCommand` command = null) | Show the TortoiseHg dialog for merging another revision with the local one. | 
| `void` | MoveGui(this `Repository` repository, `String` source, `String` destination, `MoveGuiCommand` command = null) | Show the move file dialog. | 
| `void` | MoveGui(this `Repository` repository, `MoveGuiCommand` command = null) | Show the move file dialog. | 
| `void` | MPatchGui(this `Repository` repository, `String` file, `MPatchGuiCommand` command = null) | Attempt to resolve conflicts in a .rej file. | 
| `void` | MPatchGui(this `Repository` repository, `MPatchGuiCommand` command) | Attempt to resolve conflicts in a .rej file. | 
| `void` | PurgeGui(this `Repository` repository, `PurgeGuiCommand` command = null) | Purge unknown and/or ignore files from repository. | 
| `void` | QueueGui(this `Repository` repository, `QueueGuiCommand` command = null) | Show the Mercurial queue tool. | 
| `void` | QueueManagerGui(this `Repository` repository, `QueueManagerGuiCommand` command = null) | Manage multiple MQ patch queues. | 
| `void` | QueueReorderGui(this `Repository` repository, `QueueReorderGuiCommand` command = null) | Reorder unapplied MQ patches. | 
| `void` | RebaseGui(this `Repository` repository, `RevSpec` sourceRevision, `RevSpec` destinationRevision, `RebaseGuiCommand` command = null) | Rebase changesets. | 
| `void` | RebaseGui(this `Repository` repository, `RebaseGuiCommand` command = null) | Rebase changesets. | 
| `void` | RecoveryGui(this `Repository` repository, `RecoveryGuiCommand` command = null) | Show the TortoiseHg dialog for recovery for the repository. | 
| `void` | RejectsGui(this `Repository` repository, `String` file, `RejectsGuiCommand` command = null) | Manually resolve rejected patch chunks. | 
| `void` | RejectsGui(this `Repository` repository, `RejectsGuiCommand` command) | Manually resolve rejected patch chunks. | 
| `void` | RemoveGui(this `Repository` repository, `RemoveGuiCommand` command = null) | Show the TortoiseHg file status dialog in revert mode, for removing or reverting files. | 
| `void` | RenameGui(this `Repository` repository, `String` source, `String` destination, `RenameGuiCommand` command = null) | Show the rename file dialog. | 
| `void` | RenameGui(this `Repository` repository, `RenameGuiCommand` command = null) | Show the rename file dialog. | 
| `void` | RepoConfigGui(this `Repository` repository, `RepoConfigGuiCommand` command = null) | Show the repository configuration editor. | 
| `void` | ResolveGui(this `Repository` repository, `ResolveGuiCommand` command = null) | Shows the resolve dialog. | 
| `void` | RevertGui(this `Repository` repository, `RevertGuiCommand` command = null) | Revert selected files. | 
| `void` | SearchGui(this `Repository` repository, `SearchGuiCommand` command = null) | Grep/search the repository. | 
| `void` | ShellConfigGui(`ShellConfigGuiCommand` command = null) | Open the Windows Explorer extension configuration editor. | 
| `void` | ShelveGui(this `Repository` repository, `ShelveGuiCommand` command = null) | Open the shelve tool for the repository. | 
| `void` | StatusGui(this `Repository` repository, `StatusGuiCommand` command = null) | Browse working directory status. | 
| `void` | StripGui(this `Repository` repository, `RevSpec` revision, `StripGuiCommand` command = null) | Strip changesets from the repository. | 
| `void` | StripGui(this `Repository` repository, `StripGuiCommand` command = null) | Strip changesets from the repository. | 
| `void` | SynchronizeGui(this `Repository` repository, `SynchronizeGuiCommand` command = null) | Synchronize the repository with other repositories. | 
| `void` | TagGui(this `Repository` repository, `RevSpec` revision, `String` name, `TagGuiCommand` command = null) | Open the Tag gui. | 
| `void` | TagGui(this `Repository` repository, `TagGuiCommand` command = null) | Open the Tag gui. | 
| `void` | UpdateGui(this `Repository` repository, `RevSpec` revision, `UpdateGuiCommand` command = null) | Update/checkout changeset to working directory. | 
| `void` | UpdateGui(this `Repository` repository, `UpdateGuiCommand` command = null) | Update/checkout changeset to working directory. | 
| `void` | UserConfigGui(`UserConfigGuiCommand` command = null) | Open the user configuration editor. | 


## `GuiClientRequirementAttribute`

This attribute can be applied to classes descending from  to specify the requirements for the installed client for the command to be available.
```csharp
public class Mercurial.Gui.GuiClientRequirementAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | AreRequirementsMet | Gets a value indicating whether the requirements specified in this  is met by the  installed client. | 
| `GuiClientType` | ClientType | Gets or sets the type of client that needs to be installed for the command to be available. | 


## `GuiClientType`

This enum is used by  to specify which client to use.
```csharp
public enum Mercurial.Gui.GuiClientType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | None | No Gui client was detected on the system. | 
| `1` | PyGTK | This is the "old style" TortoiseHg client, pre-2.0. | 
| `2` | PyQT | This is the "new style" TortoiseHg client, from 2.0 and onwards. | 


## `GuiCommandBase<T>`

This is the base class for option classes for various commands for  the TortoiseHg client.
```csharp
public abstract class Mercurial.Gui.GuiCommandBase<T>
    : CommandBase<T>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Timeout | Gets or sets the timeout to use when executing Mercurial commands, in seconds.  Default value for all Gui commands is 0, which translates to infinite timeout. | 
| `Boolean` | WaitForGuiToClose | Gets or sets a value indicating whether to wait for the Gui window to close before returning from the execution method.  Default value is true. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `T` | WithWaitForGuiToClose(`Boolean` value) | Sets the  property to the specified value and  returns this command instance. | 


Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsAvailable | Gets a value indicating whether the given command is available. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | EnsureCommandAvailability() | This method will throw an  if the command is not available  in the installed client. | 
| `void` | EnsurePropertyAvailability(`String` propertyName, `GuiClientType` requiredClientType) | This method will throw a  if the "wrong" client type is installed, to  signal that a given property on a command object can only be used from a specific client type. | 


## `GuiVersionCommand`

Implements the TortoiseHg "version" command:  Retrieve the version text from the TortoiseHg client.
```csharp
public class Mercurial.Gui.GuiVersionCommand
    : GuiCommandBase<GuiVersionCommand>, ICommand, IGuiCommand, IMercurialCommand<String>, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Result | Gets the result from the command line execution, as an appropriately typed value. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 


## `IGuiCommand`

This interface must be implemented by all classes that implement the command  pattern for executing TortoiseHg commands.
```csharp
public interface Mercurial.Gui.IGuiCommand
    : ICommand

```

## `ImportGuiCommand`

Implements the TortoiseHg "import" command:  Import patches to repository/patch queue.
```csharp
public class Mercurial.Gui.ImportGuiCommand
    : GuiCommandBase<ImportGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Collection<String>` | Sources | Gets the collection of source patches to import into the repository  or patch queue. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ImportGuiCommand` | WithSource(`String` value) | Adds the value to the  property and  returns this  instance. | 


## `InitGuiCommand`

Implements the TortoiseHg "init" command ():  Initialize a new repository.
```csharp
public class Mercurial.Gui.InitGuiCommand
    : GuiCommandBase<InitGuiCommand>, ICommand, IGuiCommand

```

## `LogGuiCommand`

Implements the TortoiseHg "log" command ():  Repository explorer (changelog viewer.)
```csharp
public class Mercurial.Gui.LogGuiCommand
    : GuiCommandBase<LogGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | File | Gets or sets which file to show the log for. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `LogGuiCommand` | WithFile(`String` value) | Sets the  property to the specified value and  returns this  instance. | 


## `ManifestGuiCommand`

Implements the TortoiseHg "manifest" command:  Display the current or given revision of the project manifest.
```csharp
public class Mercurial.Gui.ManifestGuiCommand
    : BrowserGuiCommandBase<ManifestGuiCommand>, ICommand, IGuiCommand

```

## `MergeGuiCommand`

Implements the TortoiseHg "merge" command:  Open the merge tool.
```csharp
public class Mercurial.Gui.MergeGuiCommand
    : GuiCommandBase<MergeGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | Revision | Gets or sets the  identifying the revision to merge with. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `MergeGuiCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `MoveCopyRenameGuiCommandBase<T>`

This is the base class for ,  and :
```csharp
public abstract class Mercurial.Gui.MoveCopyRenameGuiCommandBase<T>
    : GuiCommandBase<T>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Destination | Gets or sets the destination of the rename, copy, or move.  Default is . | 
| `String` | Source | Gets or sets the source file to rename, copy, or move.  Default is . | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | WithDestination(`String` value) | Sets the  property to the specified value and  returns this command instance. | 
| `T` | WithSource(`String` value) | Sets the  property to the specified value and  returns this command instance. | 


## `MoveGuiCommand`

Implements the TortoiseHg "mv" command:  Move dialog.
```csharp
public class Mercurial.Gui.MoveGuiCommand
    : MoveCopyRenameGuiCommandBase<MoveGuiCommand>, ICommand, IGuiCommand

```

## `MPatchGuiCommand`

Implements the TortoiseHg "mpatch" command:  Attempt to resolve conflicts in a .rej file.
```csharp
public class Mercurial.Gui.MPatchGuiCommand
    : GuiCommandBase<MPatchGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | File | Gets or sets the filename to attempt to resolve conflicts in.  Default value is . | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `MPatchGuiCommand` | WithFile(`String` value) | Sets the  property to the specified value and  returns this  instance. | 


## `PurgeGuiCommand`

Implements the TortoiseHg "purge" command:  Purge unknown and/or ignore files from repository.
```csharp
public class Mercurial.Gui.PurgeGuiCommand
    : GuiCommandBase<PurgeGuiCommand>, ICommand, IGuiCommand

```

## `QueueGuiCommand`

Implements the TortoiseHg "mq" command:  Mercurial queue tool.
```csharp
public class Mercurial.Gui.QueueGuiCommand
    : GuiCommandBase<QueueGuiCommand>, ICommand, IGuiCommand

```

## `QueueManagerGuiCommand`

Implements the TortoiseHg "qqueue" command:  Manage multiple MQ patch queues.
```csharp
public class Mercurial.Gui.QueueManagerGuiCommand
    : GuiCommandBase<QueueManagerGuiCommand>, ICommand, IGuiCommand

```

## `QueueReorderGuiCommand`

Implements the TortoiseHg "qreorder" command:  Reorder unapplied MQ patches.
```csharp
public class Mercurial.Gui.QueueReorderGuiCommand
    : GuiCommandBase<QueueReorderGuiCommand>, ICommand, IGuiCommand

```

## `RebaseGuiCommand`

Implements the TortoiseHg "rebase" command:  Rebase changesets.
```csharp
public class Mercurial.Gui.RebaseGuiCommand
    : GuiCommandBase<RebaseGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | DestinationRevision | Gets or sets the Destination revision to rebase. This changeset will be the parent of the changesets after the rebase.  Default is null. | 
| `Boolean` | DetachFromOriginalBranch | Gets or sets a value indicating whether to keep the original changesets (ie. make a copy), or to strip them (ie. move them.)  Default is false. | 
| `Boolean` | KeepOriginalChangesets | Gets or sets a value indicating whether to keep the original changesets (ie. make a copy), or to strip them (ie. move them.)  Default is false. | 
| `RevSpec` | SourceRevision | Gets or sets the source revision to rebase. This changeset, and all its descendants, will be rebased.  Default is null. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `RebaseGuiCommand` | WithDestinationRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 
| `RebaseGuiCommand` | WithDetachFromOriginalBranch(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `RebaseGuiCommand` | WithKeepOriginalChangesets(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `RebaseGuiCommand` | WithSourceRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `RecoveryGuiCommand`

Implements the TortoiseHg "recovery" command:  Show the dialog for attempting to recover or rollback.
```csharp
public class Mercurial.Gui.RecoveryGuiCommand
    : GuiCommandBase<RecoveryGuiCommand>, ICommand, IGuiCommand

```

## `RejectsGuiCommand`

Implements the TortoiseHg "rejects" command:  Manually resolve rejected patch chunks.
```csharp
public class Mercurial.Gui.RejectsGuiCommand
    : GuiCommandBase<RejectsGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | File | Gets or sets the file to resolve rejected patch chunks in.  Default value is . | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `RejectsGuiCommand` | WithFile(`String` value) | Sets the  property to the specified value and  returns this  instance. | 


## `RemoveGuiCommand`

Implements the TortoiseHg "remove" command:  Open the file status viewer in revert mode.
```csharp
public class Mercurial.Gui.RemoveGuiCommand
    : FilesBasedGuiCommandBase<RemoveGuiCommand>, ICommand, IGuiCommand

```

## `RenameGuiCommand`

Implements the TortoiseHg "rename" command:  Rename dialog (also copies or moves.)
```csharp
public class Mercurial.Gui.RenameGuiCommand
    : MoveCopyRenameGuiCommandBase<RenameGuiCommand>, ICommand, IGuiCommand

```

## `RepoConfigGuiCommand`

Implements the TortoiseHg "repoconfig" command:  Show the repository configuration editor.
```csharp
public class Mercurial.Gui.RepoConfigGuiCommand
    : GuiCommandBase<RepoConfigGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | FieldToFocus | Gets or sets the field to give initial focus. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `RepoConfigGuiCommand` | WithFieldToFocus(`String` value) | Sets the value of the  property to the  specified value and returns this  instance. | 


## `ResolveGuiCommand`

Implements the TortoiseHg "resolve" command:  Resolve dialog.
```csharp
public class Mercurial.Gui.ResolveGuiCommand
    : GuiCommandBase<ResolveGuiCommand>, ICommand, IGuiCommand

```

## `RevertGuiCommand`

Implements the TortoiseHg "revert" command:  Revert selected files.
```csharp
public class Mercurial.Gui.RevertGuiCommand
    : FilesBasedGuiCommandBase<RevertGuiCommand>, ICommand, IGuiCommand

```

## `SearchGuiCommand`

Implements the TortoiseHg "search" command:  Grep/search dialog.
```csharp
public class Mercurial.Gui.SearchGuiCommand
    : GuiCommandBase<SearchGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CaseSensitivity | Gets or sets a value indicating whether to use case sensitive search.  Default value is true. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `SearchGuiCommand` | WithCaseSensitivity(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 


## `ShellConfigGuiCommand`

Implements the TortoiseHg "shellconfig" command:  Open the Windows Explorer extension configuration editor.
```csharp
public class Mercurial.Gui.ShellConfigGuiCommand
    : GuiCommandBase<ShellConfigGuiCommand>, ICommand, IGuiCommand

```

## `ShelveGuiCommand`

Implements the TortoiseHg "shelve" command ():  Shelve/unshelve tool.
```csharp
public class Mercurial.Gui.ShelveGuiCommand
    : GuiCommandBase<ShelveGuiCommand>, ICommand, IGuiCommand

```

## `StatusGuiCommand`

Implements the TortoiseHg "status" command:  Show working copy status.
```csharp
public class Mercurial.Gui.StatusGuiCommand
    : FilesBasedGuiCommandBase<StatusGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | ShowClean | Gets or sets a value indicating whether to show files without changes.  Default is false. | 
| `Boolean` | ShowIgnored | Gets or sets a value indicating whether to show ignored files.  Default is false. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `StatusGuiCommand` | WithShowClean(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `StatusGuiCommand` | WithShowIgnored(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 


## `StripGuiCommand`

Implements the TortoiseHg "strip" command:  Strip changesets from the repository.
```csharp
public class Mercurial.Gui.StripGuiCommand
    : GuiCommandBase<StripGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CreateBackup | Gets or sets a value indicating whether to create a backup of the stripped revisions.  Default value is true. | 
| `Boolean` | ForceDiscardUncommittedChanges | Gets or sets a value indicating whether to force discarding of uncommitted changes (Warning: there is no backup of the discarded changes;  the  property decides whether to make a backup of the stripped changesets.)  Default value is false. | 
| `RevSpec` | Revision | Gets or sets the  of the revision to strip.  Default value is null. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `StripGuiCommand` | WithCreateBackup(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 
| `StripGuiCommand` | WithForceDiscardUncommittedChanges(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `StripGuiCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `SynchronizeGuiCommand`

Implements the TortoiseHg "synchronize" command ():  Synchronize the repository with other repositories.
```csharp
public class Mercurial.Gui.SynchronizeGuiCommand
    : GuiCommandBase<SynchronizeGuiCommand>, ICommand, IGuiCommand

```

## `TagGuiCommand`

Implements the TortoiseHg "tag" command:  Open the tag tool.
```csharp
public class Mercurial.Gui.TagGuiCommand
    : GuiCommandBase<TagGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `TagAction` | Action | Gets or sets a value indicating whether to add or remove the tag.  Default is . | 
| `String` | CommitMessage | Gets or sets the commit message to use, or leave blank to use a generated one.  Default is . | 
| `Boolean` | IsLocal | Gets or sets a value indicating whether to add or remove a local tag. If false, a changeset  will be committed that edits the .hgtags file accordingly.  Default is false. | 
| `String` | Name | Gets or sets the name of the tag to add or remove. | 
| `Boolean` | ReplaceExisting | Gets or sets a value indicating whether to replace an existing tag, in effect moving the tag to  a different changeset.  Default is false. | 
| `RevSpec` | Revision | Gets or sets which revision to tag, or null for the parent of the  working folder.  Default is null. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `TagGuiCommand` | WithAction(`TagAction` value) | Sets the  property to the specified value and  returns this  instance. | 
| `TagGuiCommand` | WithCommitMessage(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `TagGuiCommand` | WithIsLocal(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `TagGuiCommand` | WithName(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `TagGuiCommand` | WithReplaceExisting(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `TagGuiCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `UpdateGuiCommand`

Implements the TortoiseHg "update" command:  Update/checkout changeset to working directory.
```csharp
public class Mercurial.Gui.UpdateGuiCommand
    : GuiCommandBase<UpdateGuiCommand>, ICommand, IGuiCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Clean | Gets or sets a value indicating whether to do a clean update, discarding uncommitted changes in the process (no backup.)  Default is false. | 
| `RevSpec` | Revision | Gets or sets the  of the revision to update to.  Default value is null. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UpdateGuiCommand` | WithClean(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `UpdateGuiCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `UserConfigGuiCommand`

Implements the TortoiseHg "userconfig" command:  Open the Windows Explorer extension configuration editor.
```csharp
public class Mercurial.Gui.UserConfigGuiCommand
    : GuiCommandBase<UserConfigGuiCommand>, ICommand, IGuiCommand

```

