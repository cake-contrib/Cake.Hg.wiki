## `AddCommand`

This class implements the "hg add" command ():  add the specified files on the next commit.
```csharp
public class Mercurial.AddCommand
    : IncludeExcludeCommandBase<AddCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Collection<String>` | Paths | Gets the collection of path patterns to add to the repository. | 
| `Boolean` | RecurseSubRepositories | Gets or sets a value indicating whether to recurse into subrepositories.  Default is false. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Cleanup() | Override this method to implement code that will execute after command  line execution. | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `AddCommand` | WithPaths(`String[]` values) | Adds all the values to the  collection property and  returns this  instance. | 
| `AddCommand` | WithRecurseSubRepositories(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 


## `AddRemoveCommand`

This class implements the "hg addremove" command ():  add all new files, delete all missing files.
```csharp
public class Mercurial.AddRemoveCommand
    : IncludeExcludeCommandBase<AddRemoveCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Nullable<Int32>` | Similarity | Gets or sets the similarity ratio to use when guessing renamed or  moved files. Must be in the range of 0 to 100, inclusive, or null to not pass this  option to the addremove command.  Default is null | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `AddRemoveCommand` | WithSimilarity(`Int32` value = 100) | Sets the  property to the specified value and  returns this  instance. | 


## `AnnotateCommand`

This class implements the "hg annotate" command ():  show changeset information by line for each file.
```csharp
public class Mercurial.AnnotateCommand
    : MercurialCommandBase<AnnotateCommand>, ICommand, IMercurialCommand, IMercurialCommand<IEnumerable<Annotation>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | FollowRenamesAndMoves | Gets or sets a value indicating whether to follow renames and copies when limiting the log.  Default is false. | 
| `String` | Path | Gets or sets the path to the item to annotate. | 
| `IEnumerable<Annotation>` | Result | Gets the result of executing the command as a collection of  objects. | 
| `RevSpec` | Revision | Gets or sets which revision of the specified item to annotate.  If null, annotate the revision in the working folder.  Default is null. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `AnnotateCommand` | WithFollowRenamesAndMoves(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `AnnotateCommand` | WithPath(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `AnnotateCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `Annotation`

This object contains information about an annotated line from a text file  in the repository.
```csharp
public class Mercurial.Annotation
    : IEquatable<Annotation>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Line | Gets the annotated version of that line. | 
| `Int32` | LineNumber | Gets the zero-based line number for this . | 
| `Int32` | RevisionNumber | Gets the revision number of the changeset that last modified the line in this  . | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Annotation` other) | Indicates whether the current object is equal to another object of the same type. | 
| `Boolean` | Equals(`Object` obj) | Indicates whether the current object is equal to another object of the same type. | 
| `Int32` | GetHashCode() | Serves as a hash function for a particular type. | 
| `String` | ToString() | Returns a  that represents the current . | 


## `ArchiveCommand`

This class implements the "hg archive" command ():  create an unversioned archive of a repository revision.
```csharp
public class Mercurial.ArchiveCommand
    : IncludeExcludeCommandBase<ArchiveCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ArchiveType` | ArchiveType | Gets or sets the type of archive to produce.  Default is . | 
| `String` | Destination | Gets or sets the destination to archive typ, either the directory (if  is  ) or the full path to and name of the archive file  (for all other s of archives.)  Default value is . | 
| `String` | DirectoryPrefix | Gets or sets a directory prefix for files in the archive.  Default is . | 
| `Boolean` | PassThroughDecoders | Gets or sets a value indicating whether to pass files through decoders before archival.  Default is true. | 
| `Boolean` | RecurseSubRepositories | Gets or sets a value indicating whether to recurse into subrepositories.  Default is false. | 
| `RevSpec` | Revision | Gets or sets the  to archive. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `ArchiveCommand` | WithArchiveType(`ArchiveType` value) | Sets the  property to the specified value and  returns this  instance. | 
| `ArchiveCommand` | WithDestination(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `ArchiveCommand` | WithDirectoryPrefix(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `ArchiveCommand` | WithPassThroughDecoders(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 
| `ArchiveCommand` | WithRecurseSubRepositories(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 
| `ArchiveCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `ArchiveType`

The type of archive to produce using the .
```csharp
public enum Mercurial.ArchiveType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Automatic | Detect the type of archive automatically by the extension of the archive file. | 
| `1` | DirectoryWithFiles | A directory full of files. | 
| `2` | TarUncompressed | Tar archive, uncompressed. | 
| `3` | TarBZip2Compressed | Tar archive, compressed using bzip2. | 
| `4` | TarGZipCompressed | Tar archive, compressed using gzip. | 
| `5` | ZipUncompressed | Zip archive, uncompressed. | 
| `6` | ZipDeflateCompressed | Zip archive, compressed using deflate. | 


## `BackoutCommand`

This class implements the "hg backout" command ():  reverse effect of earlier changeset.
```csharp
public class Mercurial.BackoutCommand
    : IncludeExcludeCommandBase<BackoutCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Boolean` | Merge | Gets or sets a value indicating whether to merge with the old dirstate parent after backout.  Default value is false. | 
| `String` | MergeTool | Gets or sets the merge tool to use.  Default value is , which means the default merge tool is to  be used. | 
| `String` | Message | Gets or sets the commit message to use when committing. | 
| `String` | OverrideAuthor | Gets or sets the username to use when committing;  or  to use the username configured in the repository or by  the current user. Default is . | 
| `Nullable<DateTime>` | OverrideTimestamp | Gets or sets the timestamp  to use when committing;  or null which means use the current date and time. Default is null. | 
| `RevSpec` | ParentRevision | Gets or sets the parent  to choose when backing out merge.  Default value is null. | 
| `RevSpec` | Revision | Gets or sets the  to backout.  Default value is null. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Cleanup() | Override this method to implement code that will execute after command  line execution. | 
| `void` | Prepare() | Override this method to implement code that will execute before command  line execution. | 
| `BackoutCommand` | WithMerge(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 
| `BackoutCommand` | WithMergeTool(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `BackoutCommand` | WithMessage(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `BackoutCommand` | WithOverrideAuthor(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `BackoutCommand` | WithOverrideTimestamp(`DateTime` value) | Sets the  property to the specified value and  returns this  instance. | 
| `BackoutCommand` | WithParentRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 
| `BackoutCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `BisectCommand`

This class implements the "hg bisect" command ():  subdivision search of changesets.
```csharp
public class Mercurial.BisectCommand
    : MercurialCommandBase<BisectCommand>, ICommand, IMercurialCommand, IMercurialCommand<BisectResult>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `BisectResult` | Result | Gets the result from the command line execution, as an appropriately typed value. | 
| `BisectState` | State | Gets or sets a value specifying how to proceed with the bisect command, by marking  the current changeset good or bad. | 
| `String` | TestCommand | Gets or sets the command to execute from Mercurial in order to test each changeset,  doing an automated search instead of one controlled by the program using Mercurial.Net. | 
| `Boolean` | Update | Gets or sets a value indicating whether to update to target revision.  Default value is true. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `BisectCommand` | WithState(`BisectState` value) | Sets the  property to the specified value and  returns this  instance. | 
| `BisectCommand` | WithUpdate(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 


## `BisectResult`

This class is used as the result of executing the .
```csharp
public class Mercurial.BisectResult

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Done | Gets a value indicating whether the  is done, in which case the  property contains the first good changeset. | 
| `RevSpec` | Revision | Gets the  the  is currently at in the repository;  or if  is true, the first good changeset in the repository. | 


## `BisectState`

This enum is used by the .State  property, to specify how to continue with the bisect command.
```csharp
public enum Mercurial.BisectState
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | None | No state has been set yet, this is the default value and is used to  force the code to set a state before executing the . | 
| `1` | Skip | Skip testing the changeset. | 
| `2` | Good | Mark the changeset as good. | 
| `3` | Bad | Mark the changeset as bad. | 
| `4` | Reset | Reset the , ending the search for the first good  changeset. | 


## `Bookmark`

This class encapsulates information about a single bookmark in the repository.
```csharp
public class Mercurial.Bookmark
    : NamedRevision, IEquatable<NamedRevision>, IEquatable<Bookmark>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsWorkingFolder | Gets a value indicating whether the working folder is currently at this bookmark. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Bookmark` other) | Indicates whether the current object is equal to another object of the same type. | 
| `Boolean` | Equals(`Object` obj) | Indicates whether the current object is equal to another object of the same type. | 
| `Int32` | GetHashCode() | Serves as a hash function for a particular type. | 
| `String` | ToString() | Returns a  that represents the current . | 


## `BookmarkAction`

This enum is used by .Action  to specify which action to take.
```csharp
public enum Mercurial.BookmarkAction
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | CreateNew | Create a new bookmark. | 
| `1` | MoveExisting | Move an existing bookmark to a new revision. If the bookmark does not exist, create it  as though  was specified. This is identical to using the "--force"  option with Mercurial. | 
| `2` | DeleteExisting | Delete an existing bookmark. This is identical to using the "--delete" option with Mercurial. | 
| `3` | RenameExisting | Rename an existing bookmark to a new name. This is identical to using the "--rename NAME"  option with Mercurial. | 


## `BookmarkCommand`

This class implements the "hg bookmark" command ():  track of a line of development with movable markers.
```csharp
public class Mercurial.BookmarkCommand
    : MercurialCommandBase<BookmarkCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `BookmarkAction` | Action | Gets or sets the  to take when executing the bookmark command.  Default value is . | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `String` | Name | Gets or sets the name of the bookmark to create, delete, or rename an existing bookmark to.  Default value is , but must be set before executing the command. | 
| `String` | RenameFrom | Gets or sets the name of the bookmark to rename to . If left empty, will create a new  bookmark instead of renaming an existing one.  Default value is . | 
| `RevSpec` | Revision | Gets or sets the  to set the bookmark to. If left null will set the  bookmark to the current working folder parent revision.  Default value is null. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `BookmarkCommand` | WithName(`String` value) | Sets the value of the  property to the  specified value and returns this  instance. | 
| `BookmarkCommand` | WithRenameFrom(`String` value) | Sets the value of the  property to the  specified value and returns this  instance. | 
| `BookmarkCommand` | WithRevision(`RevSpec` value) | Sets the value of the  property to the  specified value and returns this  instance. | 


## `BookmarksCommand`

This class implements the "hg bookmarks" command ():  list existing bookmarks.
```csharp
public class Mercurial.BookmarksCommand
    : MercurialCommandBase<BookmarksCommand>, ICommand, IMercurialCommand, IMercurialCommand<IEnumerable<Bookmark>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<Bookmark>` | Result | Gets the result from the command line execution, as an appropriately typed value. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 


## `BranchCommand`

This class implements the "hg branch" command ():  set or show the current branch name.
```csharp
public class Mercurial.BranchCommand
    : MercurialCommandBase<BranchCommand>, ICommand, IMercurialCommand, IMercurialCommand<String>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Clean | Gets or sets a value indicating whether to clean the branch name of the current working  folder, resetting it back to the branch name of the parent changeset.  Default is false. | 
| `Boolean` | Force | Gets or sets a value indicating whether to force a new name for the branch, even if that  shadows an existing branch elsewhere.  Default is false. | 
| `String` | Name | Gets or sets the new name to assign to the branch.  If left empty, only return the current branch name.  Default is empty. | 
| `String` | Result | Gets the branch name that the | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `BranchCommand` | WithClean(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `BranchCommand` | WithForce(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `BranchCommand` | WithName(`String` value) | Sets the  property to the specified value and  returns this  instance. | 


## `BranchesCommand`

This class implements the "hg branches" command ():  list repository named branches.
```csharp
public class Mercurial.BranchesCommand
    : MercurialCommandBase<BranchesCommand>, ICommand, IMercurialCommand, IMercurialCommand<IEnumerable<BranchHead>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IncludeClosedBranches | Gets or sets a value indicating whether to show normal and closed branches.  Default value is false. | 
| `Boolean` | OnlyActive | Gets or sets a value indicating whether to show only branches that have heads.  Default value is false. | 
| `IEnumerable<BranchHead>` | Result | Gets the result from the command line execution, as an appropriately typed value. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `BranchesCommand` | WithIncludeClosedBranches(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `BranchesCommand` | WithOnlyActive(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 


## `BranchHead`

This class encapsulates information about a single persistent BranchHead in the repository.
```csharp
public class Mercurial.BranchHead
    : NamedRevision, IEquatable<NamedRevision>, IEquatable<BranchHead>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`BranchHead` other) | Indicates whether the current object is equal to another object of the same type. | 
| `Boolean` | Equals(`Object` obj) | Indicates whether the current object is equal to another object of the same type. | 
| `Int32` | GetHashCode() | Serves as a hash function for a particular type. | 
| `String` | ToString() | Returns a  that represents the current . | 


## `BundleCommand`

This class implements the "hg bundle" command ():  create a changegroup file.
```csharp
public class Mercurial.BundleCommand
    : MercurialCommandBase<BundleCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | All | Gets or sets a value indicating whether to bundle all the changesets in the repository.  Default is false. | 
| `Collection<RevSpec>` | BaseRevisions | Gets the collection of revisions assumed to be available at the destination, and thus not  included in the bundle. Mostly used when leaving  empty,  to calculate an "assumed" bundle for a target repository that may not be available for  comparison.  Default is empty. | 
| `Collection<String>` | Branches | Gets the collection of branches to bundle.  Default is empty. | 
| `MercurialCompressionType` | Compression | Gets or sets the compression type to use  for the bundle file. Default is MercurialCompressionType.BZip2. | 
| `String` | Destination | Gets or sets the path or URL to the destination repository that the bundled will be  built for. The repository will be used to figure out which changesets to add to the  bundle.  Default is . | 
| `String` | FileName | Gets or sets the full path to and name of the file to save the bundle to.  Default is . | 
| `Boolean` | Force | Gets or sets a value indicating whether to run even when the destination is unrelated.  Default is false. | 
| `String` | RemoteCommand | Gets or sets the hg command to run on the remote side.  Default is . | 
| `Collection<RevSpec>` | Revisions | Gets the collection of revisions to be added to the destination, and thus include in the bundle.  If empty, include every changeset from the source repository that isn't in the destination.  Default is empty. | 
| `String` | SshCommand | Gets or sets the ssh command to use when cloning.  Default is . | 
| `Boolean` | VerifyServerCertificate | Gets or sets a value indicating whether to verify the server certificate. If set to false, will ignore web.cacerts configuration.  Default value is true. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ThrowOnUnsuccessfulExecution(`Int32` exitCode, `String` standardErrorOutput) | This method should throw the appropriate exception depending on the contents of  the  and  parameters, or simply return if the execution is considered successful. | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `BundleCommand` | WithAll(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `BundleCommand` | WithBaseRevision(`RevSpec` value) | Adds the value to the  collection property and  returns this  instance. | 
| `BundleCommand` | WithBranch(`String` value) | Adds the value to the  collection property and  returns this  instance. | 
| `BundleCommand` | WithCompression(`MercurialCompressionType` value) | Sets the  property to the specified value and  returns this  instance. | 
| `BundleCommand` | WithDestination(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `BundleCommand` | WithFileName(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `BundleCommand` | WithForce(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `BundleCommand` | WithRemoteCommand(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `BundleCommand` | WithRevision(`RevSpec` value) | Adds the value to the  collection property and  returns this  instance. | 
| `BundleCommand` | WithSshCommand(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `BundleCommand` | WithVerifyServerCertificate(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 


## `CatCommand`

This class implements the "hg cat" command ():  Retrieve the current or given revision of files.
```csharp
public class Mercurial.CatCommand
    : IncludeExcludeCommandBase<CatCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Boolean` | Decode | Gets or sets a value indicating whether to apply any matching decode filter.  Default value is false. | 
| `Collection<String>` | Files | Gets the collection of files to process. | 
| `String` | OutputFormat | Gets or sets the format to use if print to files.  Default value is . | 
| `RevSpec` | Revision | Gets or sets the  from which to retrieve the file contents. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Cleanup() | Override this method to implement code that will execute after command  line execution. | 
| `CatCommand` | WithDecode(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `CatCommand` | WithFile(`String` value) | Adds the value to the  collection property and  returns this  instance. | 
| `CatCommand` | WithOutputFormat(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CatCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `Changeset`

This class encapsulates a changeset from the log.
```csharp
public class Mercurial.Changeset
    : IEquatable<Changeset>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | AuthorEmailAddress | Gets the email address of the author of this . | 
| `String` | AuthorName | Gets the name of the author of this . | 
| `String` | Branch | Gets the branch this  is on. | 
| `String` | CommitMessage | Gets the commit message of this . | 
| `String` | Hash | Gets the unique hash of this . | 
| `String` | LeftParentHash | Gets the hash of the left parent, or  if this is the initial changeset. | 
| `Int32` | LeftParentRevision | Gets the locally unique revision number of the left parent, or -1 if this is the initial changeset. | 
| `Collection<ChangesetPathAction>` | PathActions | Gets the collection of path actions this changeset contains. | 
| `RevSpec` | Revision | Gets the  for this . | 
| `Int32` | RevisionNumber | Gets the locally unique revision number of this . | 
| `String` | RightParentHash | Gets the hash of the right parent, or  if this is the initial changeset. | 
| `Int32` | RightParentRevision | Gets the locally unique revision number of the right parent, or -1 if this is the initial changeset. | 
| `IEnumerable<String>` | Tags | Gets the collection of tags for this , or an empty collection if this changeset has no tags. | 
| `DateTime` | Timestamp | Gets the timestamp of this . | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Changeset` other) | Indicates whether the current object is equal to another object of the same type. | 
| `Boolean` | Equals(`Object` obj) | Indicates whether the current object is equal to another object of the same type. | 
| `Int32` | GetHashCode() | Serves as a hash function for a particular type. | 
| `String` | ToString() | Returns a  that represents the current . | 


## `ChangesetPathAction`

This class encapsulates a path with an associated action related to a  .
```csharp
public class Mercurial.ChangesetPathAction
    : IEquatable<ChangesetPathAction>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ChangesetPathActionType` | Action | Gets the type of action that was performed on the path. | 
| `String` | Path | Gets the path involved. | 
| `String` | Source | Gets the path of the source of the copy. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`ChangesetPathAction` other) | Indicates whether the current object is equal to another object of the same type. | 
| `Boolean` | Equals(`Object` obj) | Indicates whether the current object is equal to another object of the same type. | 
| `Int32` | GetHashCode() | Serves as a hash function for a particular type. | 
| `String` | ToString() | Returns a  that represents this instance. | 


## `ChangesetPathActionType`

This enum is used by  to specify the  type of action that was performed on the path.
```csharp
public enum Mercurial.ChangesetPathActionType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Add | The path was added in the related changeset. | 
| `1` | Remove | The path was removed in the related changeset. | 
| `2` | Modify | The path was modified in the related changeset. | 


## `ChangesetXmlParser`

This class implements a basic XML-based changeset parser, that parses changeset information  as reported by the Mercurial command line client, in XML format.
```csharp
public static class Mercurial.ChangesetXmlParser

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<Changeset>` | LazyParse(`String` xml) | Parse the given XML lazily and return a collection of  objects for the information contained in it, in the order the changesets  appear in the xml. | 
| `Changeset[]` | Parse(`String` xml) | Parse the given XML and return  objects for the information  contained in it, ordered in descending order by the revision numbers (ie.  latest changeset first.) | 


## `Client`

This class encapsulates the Mercurial client application.
```csharp
public static class Mercurial.Client

```

Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ClientPath | Gets the path to the Mercurial client executable. | 
| `ClientConfigurationCollection` | Configuration | Gets the current client configuration. | 
| `Boolean` | CouldLocateClient | Gets a value indicating whether the Mercurial client executable could be located or not. | 
| `Version` | CurrentVersion | Gets the version of the Mercurial client installed and in use, that was detected during  startup of the Mercurial.Net library, or overriden through the use of . | 
| `IEnumerable<Version>` | SupportedVersions | Gets a collection of supported versions of the Mercurial client. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Execute(`IMercurialCommand` command) | Executes the given  command without  a repository. | 
| `void` | Execute(`String` repositoryPath, `IMercurialCommand` command) | Executes the given  command without  a repository. | 
| `Version` | GetVersion() | Gets the version of the Mercurial client installed and in use. Note that  and  can be 0 for major and minor versions of Mercurial. | 
| `void` | RemoteInit(`String` location, `RemoteInitCommand` command = null) | Initializes a repository remotely, through a server which supports such functionality. | 
| `void` | RemoteInit(`RemoteInitCommand` command) | Initializes a repository remotely, through a server which supports such functionality. | 
| `void` | SetClientPath(`String` clientPath) | Assigns a specific client path to the Mercurial.Net library, allowing  the program that uses the library to select the applicable  Mercurial version to use, or even to come bundled with its own Mercurial  client files. | 


## `CloneCommand`

This class implements the "hg clone" command ():  make a copy of an existing repository.
```csharp
public class Mercurial.CloneCommand
    : MercurialCommandBase<CloneCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Collection<String>` | Branches | Gets the collection of branches to include in the clone. If empty, include every branch  from the source repository. Default is empty. | 
| `Boolean` | CompressedTransfer | Gets or sets a value indicating whether to use compressed transfer or not. Over LAN, uncompressed is faster, otherwise  compressed is most likely faster. Default is true. | 
| `String` | RemoteCommand | Gets or sets the hg command to run on the remote side.  Default is . | 
| `Collection<RevSpec>` | Revisions | Gets the collection of revisions to include in the clone. If empty, include every changeset  from the source repository. Default is empty. | 
| `String` | Source | Gets or sets the source path or Uri to clone from. | 
| `String` | SshCommand | Gets or sets the ssh command to use when cloning.  Default is . | 
| `Boolean` | Update | Gets or sets a value indicating whether to update the clone with a working folder.  Default is true. | 
| `RevSpec` | UpdateToRevision | Gets or sets the  to update the working  folder to, or null to update to the tip. Default is null. | 
| `Boolean` | UsePull | Gets or sets a value indicating whether to use pull protocol to copy metadata.  Default value is false. | 
| `Boolean` | VerifyServerCertificate | Gets or sets a value indicating whether to verify the server certificate. If set to false, will ignore web.cacerts configuration.  Default value is true. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `CloneCommand` | WithBranch(`String` value) | Adds the value to the  collection property and  returns this  instance. | 
| `CloneCommand` | WithCompressedTransfer(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CloneCommand` | WithRemoteCommand(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CloneCommand` | WithRevision(`RevSpec` value) | Adds the value to the  collection property and  returns this  instance. | 
| `CloneCommand` | WithSource(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CloneCommand` | WithSshCommand(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CloneCommand` | WithUpdate(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CloneCommand` | WithUpdateToRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CloneCommand` | WithUsePull(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CloneCommand` | WithVerifyServerCertificate(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 


## `CollectionExtensions`

This class contains extension methods for .
```csharp
public static class Mercurial.CollectionExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddRange(this `Collection<T>` target, `IEnumerable<T>` source) |  | 


## `CommandBase<T>`

This is the base class for option classes for various commands for  the Mercurial and TortoiseHg client.
```csharp
public class Mercurial.CommandBase<T>
    : ICommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Collection<String>` | AdditionalArguments | Gets the collection which additional arguments can be added into. This collection  is exposed for extensions, so that they have a place to add all their  extra arguments to the Mercurial command line client. | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `String` | Command | Gets the command to execute with the Mercurial command line client. | 
| `Boolean` | DebugOutput | Gets or sets a value indicating whether to enable debug output on the command. This should only be used by the command code  itself, never by the user. | 
| `IMercurialCommandObserver` | Observer | Gets or sets the object that will act as an observer of command execution. | 
| `Int32` | RawExitCode | Gets the raw exit code from executing the command line client. | 
| `String` | RawStandardErrorOutput | Gets the raw standard error output from executing the command line client. | 
| `String` | RawStandardOutput | Gets the raw standard output from executing the command line client. | 
| `Int32` | Timeout | Gets or sets the timeout to use when executing Mercurial commands, in  seconds. Default is 60. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddArgument(`String` argument) | Adds the specified argument to the  collection,  unless it is already present. | 
| `void` | After(`Int32` exitCode, `String` standardOutput, `String` standardErrorOutput) | This method is called after the command has been executed. You can use this to  clean up after the command execution (like removing temporary files), and to  react to the exit code from the command line client. If the exit code is  considered a failure, this method should throw the correct exception. | 
| `void` | Before() | This method is called before the command is executed. You can use this to  store temporary files (like a commit message or similar) that the  refer to, before the command is executed. | 
| `void` | Cleanup() | Override this method to implement code that will execute after command  line execution. | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `void` | Prepare() | Override this method to implement code that will execute before command  line execution. | 
| `void` | ThrowOnUnsuccessfulExecution(`Int32` exitCode, `String` standardErrorOutput) | This method should throw the appropriate exception depending on the contents of  the  and  parameters, or simply return if the execution is considered successful. | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `T` | WithAdditionalArgument(`String` value) | Adds the value to the  collection property and  returns this instance. | 
| `T` | WithObserver(`IMercurialCommandObserver` value) | Sets the  property to the specified value and  returns this instance. | 
| `T` | WithTimeout(`Int32` value) | Sets the  property to the specified value and  returns this instance. | 


## `CommandProcessor`

This class handles executing external executables in order to process  commands.
```csharp
public static class Mercurial.CommandProcessor

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IAsyncResult` | BeginExecute(`String` workingDirectory, `String` executable, `ICommand` command, `KeyValuePair`2[]` environmentVariables, `IEnumerable<String>` specialArguments, `AsyncCallback` callback) | Executes the given executable to process the given command asynchronously. | 
| `void` | EndExecute(`IAsyncResult` result) | Finalizes asynchronous execution of the command. | 
| `void` | Execute(`String` workingDirectory, `String` executable, `ICommand` command, `KeyValuePair`2[]` environmentVariables, `IEnumerable<String>` specialArguments) | Executes the given executable to process the given command. | 


## `CommitCommand`

This class implements the "hg commit" command ():  commit the specified files or all outstanding changes.
```csharp
public class Mercurial.CommitCommand
    : IncludeExcludeCommandBase<CommitCommand>, ICommand, IMercurialCommand, IMercurialCommand<RevSpec>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | AddRemove | Gets or sets a value indicating whether to automatically add new files and remove missing files before committing.  Default is false. | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Boolean` | CloseBranch | Gets or sets a value indicating whether to mark a branch as closed, hiding it from the branch list.  Default is false. | 
| `String` | Message | Gets or sets the commit message to use when committing. | 
| `String` | OverrideAuthor | Gets or sets the username to use when committing;  or  to use the username configured in the repository or by  the current user. Default is . | 
| `Nullable<DateTime>` | OverrideTimestamp | Gets or sets the timestamp  to use when committing;  or null which means use the current date and time. Default is null. | 
| `Collection<String>` | Paths | Gets the collection of files to commit. If left empty, will commit all  pending changes. | 
| `RevSpec` | Result | Gets or sets the result of executing the command as a  identifying the  new changeset that was committed. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Cleanup() | Override this method to implement code that will execute after command  line execution. | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `void` | Prepare() | Override this method to implement code that will execute before command  line execution. | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `CommitCommand` | WithAddRemove(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `CommitCommand` | WithCloseBranch(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `CommitCommand` | WithMessage(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CommitCommand` | WithOverrideAuthor(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CommitCommand` | WithOverrideTimestamp(`DateTime` value) | Sets the  property to the specified value and  returns this  instance. | 
| `CommitCommand` | WithPath(`String` value) | Adds the value to the  collection property and  returns this  instance. | 


## `ConfigurationEntry`

This class encapsulates a single line of configuration information from the  .
```csharp
public class Mercurial.ConfigurationEntry

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name | Gets the name of the configuration entry. | 
| `String` | Section | Gets the section of the configuration entry, used to group configuration entries together. | 
| `String` | Value | Gets the value of the configuration entry. | 


## `CopyCommand`

This class implements the "hg copy" command ():  mark files as copied for the next commit.
```csharp
public class Mercurial.CopyCommand
    : IncludeExcludeCommandBase<CopyCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `String` | Destination | Gets or sets the destination of the copy command, where to copy the files from . | 
| `Boolean` | ForceOverwrite | Gets or sets a value indicating whether to force overwriting an existing managed file.  Default value is false. | 
| `Boolean` | RecordCopiesAfterTheFact | Gets or sets a value indicating whether to record a copy that has already occured.  Default value is false. | 
| `String` | Source | Gets or sets the source of the copy command, which file(s) to copy. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 


## `CustomCommand`

This class implements execution of a custom Mercurial command.
```csharp
public class Mercurial.CustomCommand
    : IncludeExcludeCommandBase<CustomCommand>, ICommand, IMercurialCommand

```

## `DebugObserver`

This class implements  by simply writing everything to debug output through  .
```csharp
public class Mercurial.DebugObserver
    : IMercurialCommandObserver

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ErrorOutput(`String` line) | This method will be called once for each line of error output from the command. Note that this method will be called on  a different thread than the thread that called the  method. | 
| `void` | Executed(`String` command, `String` arguments, `Int32` exitCode, `String` output, `String` errorOutput) | This method will be called after the command has terminated (either timed out or completed by itself.) | 
| `void` | Executing(`String` command, `String` arguments) | This method will be called before the command starts executing. | 
| `void` | Output(`String` line) | This method will be called once for each line of normal output from the command. Note that this method will be called on  a different thread than the thread that called the  method. | 


## `DiffCommand`

This class implements the "hg diff" command ():  diff repository (or selected files).
```csharp
public class Mercurial.DiffCommand
    : IncludeExcludeCommandBase<DiffCommand>, ICommand, IMercurialCommand, IMercurialCommand<String>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `RevSpec` | ChangeIntroducedByRevision | Gets or sets the  identifying a revision, where all changes  introduced by that changeset will be returned. | 
| `Int32` | ContextLineCount | Gets or sets the number of lines of context to show for each diff. Use 0 to leave at default.  Default value is 0. | 
| `DiffIgnores` | Ignore | Gets or sets the types of changes to ignore.  Default value is . | 
| `Collection<String>` | Names | Gets the collection of names (of files or directories) to revert. | 
| `Boolean` | OmitDatesFromHeaders | Gets or sets a value indicating whether to omit dates from diff headers.  Default value is false. | 
| `Boolean` | ProduceReverseDiff | Gets or sets a value indicating whether to produce a reversal diff, one that would undo  the change introduced by the changeset(s).  Default value is false. | 
| `Boolean` | RecurseSubRepositories | Gets or sets a value indicating whether to recurse into subrepositories.  Default is false. | 
| `String` | Result | Gets the result from the command line execution, as an appropriately typed value. | 
| `Collection<RevSpec>` | Revisions | Gets the collection  that identifies the revision(s) or the  revision range(s) to view a diff of. | 
| `Boolean` | ShowFunctions | Gets or sets a value indicating whether to show which function each change is in.  Default value is false. | 
| `Boolean` | SummaryOnly | Gets or sets a value indicating whether to output diffstat-style of summary of changes instead  of the full diff.  Default value is false. | 
| `Boolean` | TreatAllFilesAsText | Gets or sets a value indicating whether to treat all files as text.  Default value is false. | 
| `Boolean` | UseGitDiffFormat | Gets or sets a value indicating whether to follow renames and copies when limiting the log.  Default is false. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Cleanup() | Override this method to implement code that will execute after command  line execution. | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `DiffCommand` | WithChangeIntroducedByRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 
| `DiffCommand` | WithContextLineCount(`Int32` value) | Sets the  property to the specified value and  returns this  instance. | 
| `DiffCommand` | WithIgnore(`DiffIgnores` value) | Sets the  property to the specified value and  returns this  instance. | 
| `DiffCommand` | WithNames(`String[]` values) | Adds the values to the  collection property and  returns this  instance. | 
| `DiffCommand` | WithOmitDatesFromHeaders(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `DiffCommand` | WithProduceReverseDiff(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `DiffCommand` | WithRecurseSubRepositories(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 
| `DiffCommand` | WithRevisions(`RevSpec` value) | Adds the specified value to the  property and  returns this  instance. | 
| `DiffCommand` | WithShowFunctions(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `DiffCommand` | WithSummaryOnly(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `DiffCommand` | WithTreatAllFilesAsText(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `DiffCommand` | WithUseGitDiffFormat(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 


## `DiffIgnores`

This enum is used by the .Ignore property  to specify whether to ignore certain types of differences that may be insignificant in meaning.
```csharp
public enum Mercurial.DiffIgnores
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | None | Ignore nothing, all changes are meaningful. | 
| `1` | WhiteSpace | If this flag is present; ignore all whitespace when comparing lines. | 
| `2` | ChangedWhiteSpace | If this flag is present; ignore changes in the amount of whitespace. | 
| `4` | BlankLines | If this flag is present; ignore changes whose lines are all blank. | 
| `7` | All | Ignore whitespace, changes to whitespace, and blank lines (equivalent to  . | . | .. | 


## `FileState`

This enum contains possible file states for files reported by the  command through the  object.
```csharp
public enum Mercurial.FileState
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Unknown | The file is not tracked by Mercurial. | 
| `1` | Modified | The file has been modified, but not yet committed. | 
| `2` | Added | The file has been added, but not yet committed. | 
| `3` | Removed | The file has been removed, but not yet committed. | 
| `4` | Clean | The file is clean (tracked, no changes detected.) | 
| `5` | Missing | The file is missing, but not marked as removed. | 
| `6` | Ignored | The file is ignored. | 


## `FileStatus`

Contains the status of a single modified file in the working folder.
```csharp
public class Mercurial.FileStatus
    : IEquatable<FileStatus>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Path | Gets the path to the file that this  refers to,  relative to the root of the working folder. | 
| `FileState` | State | Gets the state of the file this  refers to. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`FileStatus` other) | Indicates whether the current object is equal to another object of the same type. | 
| `Boolean` | Equals(`Object` obj) | Indicates whether the current object is equal to another object of the same type. | 
| `Int32` | GetHashCode() | Serves as a hash function for a particular type. | 
| `String` | ToString() | Returns a  that represents the current . | 


## `FileStatusIncludes`

This enum is used by  to specify what kind of  status codes to include.
```csharp
public enum Mercurial.FileStatusIncludes
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `1` | Modified | Include only files that have been modified (that has the status code 'M'.) | 
| `2` | Added | Include only files that have been added (that has the status code 'A'.) | 
| `4` | Removed | Include only files that have been removed (that has the status code 'R'.) | 
| `8` | Missing | Include only files that are missing (that has the status code '!', which means the  file is missing on disk, but Mercurial has not been told to remove/forget the file.) | 
| `16` | Clean | Include only clean files without changes (that has the status code 'C'.) | 
| `32` | Unknown | Include only unknown files (that has the status code '?', which means the  file is on disk, but Mercurial has not been told to ignore it nor track it.) | 
| `47` | Default | The default inclusion options, which is everything except ignored and clean (unmodified) files. | 
| `64` | Ignored | Include only ignored files (that has the status code 'I'.) | 
| `127` | All | Include all states. | 


## `ForgetCommand`

This class implements the "hg forget" command ():  forget the specified files on the next commit.
```csharp
public class Mercurial.ForgetCommand
    : IncludeExcludeCommandBase<ForgetCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Collection<String>` | Paths | Gets the collection of path patterns to add to the repository. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Cleanup() | Override this method to implement code that will execute after command  line execution. | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `ForgetCommand` | WithPath(`String` value) | Adds the value to the  collection property and  returns this  instance. | 


## `HeadsCommand`

This class implements the "hg heads" command ():  show current repository heads or show branch heads.
```csharp
public class Mercurial.HeadsCommand
    : MercurialCommandBase<HeadsCommand>, ICommand, IMercurialCommand, IMercurialCommand<IEnumerable<Changeset>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Collection<RevSpec>` | BranchRevisions | Gets the collection of , if non-empty, will only  include heads associated with the branches these revisions are on.  Default is empty. | 
| `IEnumerable<Changeset>` | Result | Gets the result of executing the command as a collection of  objects. | 
| `RevSpec` | Revision | Gets or sets the  to get heads of, if non-null will  only include heads that are descendants of the specified revision.  Default is null. | 
| `Boolean` | ShowClosed | Gets or sets a value indicating whether to include closed branches in the collection.  Default is false. | 
| `Boolean` | Topological | Gets or sets a value indicating whether to show topological branches only (branches without children.)  Default is false. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | Parses the standard output for results. | 
| `HeadsCommand` | WithBranchRevision(`RevSpec` value) | Adds the value to the  collection property and  returns this  instance. | 
| `HeadsCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 
| `HeadsCommand` | WithShowClosed(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `HeadsCommand` | WithTopological(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 


## `HelpCommand`

This class implements the "hg help" command ():  show help for a given topic or a help overview.
```csharp
public class Mercurial.HelpCommand
    : MercurialCommandBase<HelpCommand>, ICommand, IMercurialCommand, IMercurialCommand<String>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IncludeGlobalHelp | Gets or sets a value indicating whether to include global help information.  Default is false. | 
| `String` | Result | Gets the result of executing the command as a string containing the help text for the . | 
| `String` | Topic | Gets or sets which topic (command name, or other topics) to request help on.  If left empty, will request the main help text.  Default is . | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `HelpCommand` | WithIncludeGlobalHelp(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `HelpCommand` | WithTopic(`String` value) | Sets the  property to the specified value and  returns this  instance. | 


## `IAsyncResult<T>`

This interface will be returned from  in order to  produce a type-safe asynchronous execution.
```csharp
public interface Mercurial.IAsyncResult<T>
    : IAsyncResult

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IAsyncResult` | InnerResult | Gets the inner  object. | 


## `ICommand`

This interface must be implemented by all classes that implement the command  pattern for executing Mercurial and TortoiseHg commands.
```csharp
public interface Mercurial.ICommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Collection<String>` | AdditionalArguments | Gets any additional arguments to the , or an  empty collection if there are none. | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `String` | Command | Gets the command to execute with the Mercurial command line client. | 
| `IMercurialCommandObserver` | Observer | Gets the  that will be informed of  execution progress. Can be null in case there is no observer. | 
| `Int32` | Timeout | Gets the timeout in seconds for how long to wait for the command to  complete successfully before terminating it and throwing an exception. A  typical default value is 60. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | After(`Int32` exitCode, `String` standardOutput, `String` standardErrorOutput) | This method is called after the command has been executed. You can use this to  clean up after the command execution (like removing temporary files), and to  react to the exit code from the command line client. If the exit code is  considered a failure, this method should throw the correct exception. | 
| `void` | Before() | This method is called before the command is executed. You can use this to  store temporary files (like a commit message or similar) that the  refer to, before the command is executed. | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 


## `IdentifyCommand`

This class implements the "hg identify" command ():  identify the working copy or specified revision.
```csharp
public class Mercurial.IdentifyCommand
    : MercurialCommandBase<IdentifyCommand>, ICommand, IMercurialCommand, IMercurialCommand<RevSpec>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Path | Gets or sets the path to the repository or working copy to identify. | 
| `RevSpec` | Result | Gets the result of executing the command as a  object. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `IdentifyCommand` | WithPath(`String` value) | Sets the  property to the specified value and  returns this  instance. | 


## `IMercurialCommand`

This interface must be implemented by all classes that implement the command  pattern for executing Mercurial commands.
```csharp
public interface Mercurial.IMercurialCommand
    : ICommand

```

## `IMercurialCommand<TResult>`

This  descendant interface must be implemented by  all classes that implement the command pattern for executing Mercurial commands,  and that returns data back to the programmer.
```csharp
public interface Mercurial.IMercurialCommand<TResult>
    : IMercurialCommand, ICommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `TResult` | Result | Gets the result from the command line execution, as an appropriately typed value. | 


## `IMercurialCommandObserver`

This interface must be implemented by an object that will act as an observer  of events related to Mercurial command execution.
```csharp
public interface Mercurial.IMercurialCommandObserver

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ErrorOutput(`String` line) | This method will be called once for each line of error output from the command. Note that this method will be called on  a different thread than the thread that called the  method. | 
| `void` | Executed(`String` command, `String` arguments, `Int32` exitCode, `String` output, `String` errorOutput) | This method will be called after the command has terminated (either timed out or completed by itself.) | 
| `void` | Executing(`String` command, `String` arguments) | This method will be called before the command starts executing. | 
| `void` | Output(`String` line) | This method will be called once for each line of normal output from the command. Note that this method will be called on  a different thread than the thread that called the  method. | 


## `IncludeExcludeCommandBase<T>`

This is the base class for option classes for various commands for  the Mercurial client that supports the "--include PATTERN" and  "--exclude PATTERN" options.
```csharp
public abstract class Mercurial.IncludeExcludeCommandBase<T>
    : MercurialCommandBase<T>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Collection<String>` | ExcludePatterns | Gets the collection of filename patterns to exclude  for the command. | 
| `Collection<String>` | IncludePatterns | Gets the collection of filename patterns to include for  the command. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | WithExcludePattern(`String` value) | Adds the value to the  collection property and  returns this instance. | 
| `T` | WithIncludePattern(`String` value) | Adds the value to the  collection property and  returns this instance. | 


## `IncomingCommand`

This class implements the "hg incoming" command ():  show new changesets found in source.
```csharp
public class Mercurial.IncomingCommand
    : MercurialCommandBase<IncomingCommand>, ICommand, IMercurialCommand, IMercurialCommand<IEnumerable<Changeset>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Collection<String>` | Branches | Gets the collection of branches to include in the changesets. If empty, include all branches.  Default is empty. | 
| `String` | BundleFileName | Gets or sets the full path to and name of the file to store the bundles into. If you intend to pull from the same source with  the same parameters after executing "incoming", you should store the bundle locally to avoid the network download twice. | 
| `Boolean` | Force | Gets or sets a value indicating whether to force execution even if the  source repository is unrelated. | 
| `Boolean` | RecurseSubRepositories | Gets or sets a value indicating whether to recurse into subrepositories.  Default is false. | 
| `String` | RemoteCommand | Gets or sets the hg command to run on the remote side.  Default is . | 
| `IEnumerable<Changeset>` | Result | Gets the result of executing the command as a collection of  objects. | 
| `Collection<RevSpec>` | Revisions | Gets the collection of revisions to include from the .  If empty, include all changes. Default is empty. | 
| `String` | Source | Gets or sets the source to get new changesets from. If , get them from the  default source. Default is . | 
| `String` | SshCommand | Gets or sets the ssh command to use when cloning.  Default is . | 
| `Boolean` | VerifyServerCertificate | Gets or sets a value indicating whether to verify the server certificate. If set to false, will ignore web.cacerts configuration.  Default value is true. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `void` | ThrowOnUnsuccessfulExecution(`Int32` exitCode, `String` standardErrorOutput) | This method should throw the appropriate exception depending on the contents of  the  and  parameters, or simply return if the execution is considered successful. | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `IncomingCommand` | WithBranch(`String` value) | Adds the value to the  collection property and  returns this  instance. | 
| `IncomingCommand` | WithBundleFileName(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `IncomingCommand` | WithForce(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `IncomingCommand` | WithRecurseSubRepositories(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 
| `IncomingCommand` | WithRemoteCommand(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `IncomingCommand` | WithRevision(`RevSpec` value) | Adds the value to the  collection property and  returns this  instance. | 
| `IncomingCommand` | WithSshCommand(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `IncomingCommand` | WithVerifyServerCertificate(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 


## `InitCommand`

This class implements the "hg init" command ():  create a new repository in the given directory.
```csharp
public class Mercurial.InitCommand
    : MercurialCommandBase<InitCommand>, ICommand, IMercurialCommand

```

## `ListFile`

This class can be used internally by the other command classes, to provide support for a list of files  written out to a temporary file, instead of passing them all on the command line.
```csharp
public class Mercurial.ListFile

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Collection<String>` | Collection | Gets the collection of filenames to write out to the file. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Cleanup() | Cleans up by removing the temporary file left from , provided  one was created and it is still present. | 
| `String[]` | GetArguments() | Gets the sequence of arguments to pass to the command line client. This might write out a temporary file on disk,  so be sure to call  when the command has completed execution. | 


## `LogCommand`

This class implements the "hg log" command ():  show revision history of entire repository or files.
```csharp
public class Mercurial.LogCommand
    : IncludeExcludeCommandBase<LogCommand>, ICommand, IMercurialCommand, IMercurialCommand<IEnumerable<Changeset>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Nullable<DateTime>` | Date | Gets or sets the date to show the log for, or null if no filtering on date should be done.  Default is null. | 
| `Boolean` | FollowRenamesAndMoves | Gets or sets a value indicating whether to follow renames and copies when limiting the log.  Default is false. | 
| `Boolean` | IncludeHiddenChangesets | Gets or sets a value indicating whether to include hidden changesets.  Default is false. | 
| `Boolean` | IncludePathActions | Gets or sets a value indicating whether to include path actions (which files were modified, and the  type of modification) or not. Default is false. | 
| `Collection<String>` | Keywords | Gets the collection of case-insensitive keywords to search the log for.  Default is empty which indicates no searching will be done. | 
| `Boolean` | OnlyFollowFirstParent | Gets or sets a value indicating whether to only follow the first parent of merge changesets.  Default value is false. | 
| `String` | Path | Gets or sets the path to produce the log for, or  to produce  the log for the repository. Default is . | 
| `IEnumerable<Changeset>` | Result | Gets the result of executing the command as a collection of  objects. | 
| `Collection<RevSpec>` | Revisions | Gets the collection of  to process/include. | 
| `Collection<String>` | Users | Gets the collection of users to produce the log for, or an empty collection to produce  the log for the repository. Default is an empty collection. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | Parses the standard output for results. | 
| `LogCommand` | WithDate(`DateTime` value) | Sets the  property to the specified value and  returns this  instance. | 
| `LogCommand` | WithFollowRenamesAndMoves(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `LogCommand` | WithIncludeHiddenChangesets(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `LogCommand` | WithIncludePathActions(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `LogCommand` | WithKeyword(`String` value) | Adds the value to the  collection property and  returns this  instance. | 
| `LogCommand` | WithOnlyFollowFirstParent(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `LogCommand` | WithPath(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `LogCommand` | WithRevision(`RevSpec` value) | Adds the value to the  collection property and  returns this  instance. | 
| `LogCommand` | WithUser(`String` value) | Sets the  property to the specified value and  returns this  instance. | 


## `ManifestCommand`

This class implements the "hg manifest" command ():  output the current or given revision of the project manifest.
```csharp
public class Mercurial.ManifestCommand
    : MercurialCommandBase<ManifestCommand>, ICommand, IMercurialCommand, IMercurialCommand<IEnumerable<String>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Result | Gets the result from the command line execution, as an appropriately typed value. | 
| `RevSpec` | Revision | Gets or sets the  to update the working copy to. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `ManifestCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `MercurialCommandBase<T>`

This is the base class for option classes for various commands for  the Mercurial client.
```csharp
public abstract class Mercurial.MercurialCommandBase<T>
    : CommandBase<T>, ICommand, IMercurialCommand

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | RequiresVersion(`Version` requiredVersion, `String` whatRequiresTheSpecifiedVersion) | This method will check the current client version and throw a  if the current client version is older than the required one. | 
| `void` | WithConfigurationOverride(`String` sectionName, `String` name, `String` value) | Adds a configuration override specification to the  collection in the form of section.name=value. | 


## `MercurialCompressionType`

This enum is used to specify the type of compression to apply to files, typically  bundle files produced with the .
```csharp
public enum Mercurial.MercurialCompressionType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | BZip2 | Use the "bzip2" compression type (). | 
| `1` | GZip | Use the "gzip" compression type (). | 
| `2` | None | Don't compress. | 


## `MercurialException`

Represents errors related to Mercurial.
```csharp
public class Mercurial.MercurialException
    : Exception, ISerializable, _Exception

```

## `MercurialExecutionException`

Represents errors related to Mercurial.
```csharp
public class Mercurial.MercurialExecutionException
    : MercurialException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | ExitCode | Gets the exit code of the process that was executed and failed. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | GetObjectData(`SerializationInfo` info, `StreamingContext` context) | When overridden in a derived class, sets the  with information about the exception. | 


## `MercurialInstallationException`

Represents error related to the installation (or lack thereof) of  Mercurial on the machine.
```csharp
public class Mercurial.MercurialInstallationException
    : MercurialException, ISerializable, _Exception

```

## `MercurialMissingException`

Represents the error that Mercurial is not installed, or can't  be located.
```csharp
public class Mercurial.MercurialMissingException
    : MercurialInstallationException, ISerializable, _Exception

```

## `MercurialResultParsingException`

Represents a problem with the results returned from executing the Mercurial command, in the sense  that the output text did not match any known format that was expected.
```csharp
public class Mercurial.MercurialResultParsingException
    : MercurialExecutionException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Output | Gets the output from executing the mercurial command, the text that was in an unknown format. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | GetObjectData(`SerializationInfo` info, `StreamingContext` context) | When overridden in a derived class, sets the  with information about the exception. | 


## `MercurialTimeoutException`

This exception denotes that the Mercurial command line client executable  did not finish within the allotted time. This could mean that the  operation just takes more time, but could also mean that the client is  waiting for input (unlikely.)
```csharp
public class Mercurial.MercurialTimeoutException
    : MercurialException, ISerializable, _Exception

```

## `MergeCommand`

This class implements the "hg merge" command ():  merge working directory with another revision.
```csharp
public class Mercurial.MergeCommand
    : MercurialCommandBase<MergeCommand>, ICommand, IMercurialCommand, IMercurialCommand<MergeResult>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Boolean` | Force | Gets or sets a value indicating whether to force a merge with outstanding changes.  Default value is false. | 
| `String` | MergeTool | Gets or sets the merge tool to use.  Default value is  in which case the default merge tool(s) are used. | 
| `MergeResult` | Result | Gets the result from the command line execution, as an appropriately typed value. | 
| `RevSpec` | Revision | Gets or sets the  to merge the working folder with.  Default value is null in which case the Mercurial client will try to figure it out  itself. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `void` | ThrowOnUnsuccessfulExecution(`Int32` exitCode, `String` standardErrorOutput) | This method should throw the appropriate exception depending on the contents of  the  and  parameters, or simply return if the execution is considered successful. | 
| `MergeCommand` | WithForce(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 
| `MergeCommand` | WithMergeTool(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `MergeCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `MergeConflict`

This class contains information about a single file that had a merge conflict during the last merge.
```csharp
public class Mercurial.MergeConflict
    : IEquatable<MergeConflict>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Path | Gets the path to the file that had a merge conflict. | 
| `MergeConflictState` | State | Gets the state of the file that had a merge conflict. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`MergeConflict` other) | Indicates whether the current object is equal to another object of the same type. | 
| `Boolean` | Equals(`Object` obj) | Indicates whether the current object is equal to another object of the same type. | 
| `Int32` | GetHashCode() | Serves as a hash function for a particular type. | 
| `String` | ToString() | Returns a  that represents this instance. | 


## `MergeConflictState`

This enum is used by  to signal the current (as of last executionof the  ) state of a file that had a merge conflict from the last merge.
```csharp
public enum Mercurial.MergeConflictState
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Unresolved | The file is in an unresolved state. | 
| `1` | Resolved | The file is in a resolved state. | 


## `MergeJob`

This helper class is used to control a merge, providing help and data structures for the job.
```csharp
public class Mercurial.MergeJob
    : IEnumerable<MergeJobConflict>, IEnumerable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count | Gets the number of files in this  that had merge conflicts when  the merge started. | 
| `MergeJobConflict` | Item | Gets the  at the specified index. | 
| `MergeJobConflict` | Item | Gets the  at the specified index. | 
| `Changeset` | LocalParent | Gets the local parent revision number, ie. the "left" parent of the merge. | 
| `MergeCommand` | MergeCommand | Gets the  that initiated the merge. | 
| `Changeset` | OtherParent | Gets the other parent revision number, ie. the "right" parent of the merge. | 
| `Repository` | Repository | Gets the  this  is operating in. | 
| `MergeJobState` | State | Gets a value indicating the current state of the merge job. | 
| `IEnumerable<MergeJobConflict>` | UnresolvedConflicts | Gets a collection of  objects that are still marked as  . | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | CancelMerge() | Cancels the merge by updating back to the initial parent. | 
| `void` | Cleanup() | Cleans up temporary files left by the initial merge command (the .base, .local, .orig and .other files.) | 
| `RevSpec` | Commit(`CommitCommand` command) | Commits the changes introduced by this . | 
| `RevSpec` | Commit(`String` message, `CommitCommand` command = null) | Commits the changes introduced by this . | 
| `IEnumerator<MergeJobConflict>` | GetEnumerator() | Returns an enumerator that iterates through the collection. | 
| `void` | Refresh() | Refreshes the resolution status of the files that had merge conflicts when the  merge started. | 


## `MergeJobConflict`

This class encapsulates a single file as part of a ;  basically a file that had a merge conflict when the merge job started.
```csharp
public class Mercurial.MergeJobConflict
    : IEquatable<MergeJobConflict>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `MergeJob` | MergeJob | Gets the  that manages this . | 
| `String` | Path | Gets the name of the file this  relates to. | 
| `MergeConflictState` | State | Gets the current state of the file this  relates to. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Cleanup() | Cleans up temporary files left by the initial merge command (the .base, .local, .orig and .other files.) | 
| `Boolean` | Equals(`MergeJobConflict` other) | Indicates whether the current object is equal to another object of the same type. | 
| `Boolean` | Equals(`Object` obj) | Indicates whether the current object is equal to another object of the same type. | 
| `String` | GetFullMergeSubFilePath(`MergeJobConflictSubFile` subFile) | Gets the path (local to the repository) of the sub-file present in the working directory  during the merge, for files with merge-conflicts. | 
| `Int32` | GetHashCode() | Serves as a hash function for a particular type. | 
| `Byte[]` | GetMergeSubFileContentsAsBytes(`MergeJobConflictSubFile` subFile) | Gets the contents of the sub-file, as an array of s. | 
| `String` | GetMergeSubFileContentsAsText(`MergeJobConflictSubFile` subFile, `Encoding` encoding) | Gets the contents of the sub-file, as a , using the  specified  to decode the contents. | 
| `String` | GetMergeSubFileContentsAsText(`MergeJobConflictSubFile` subFile) | Gets the contents of the sub-file, as a , using the  specified  to decode the contents. | 
| `String` | GetMergeSubFilePath(`MergeJobConflictSubFile` subFile) | Gets the path (local to the repository) of the sub-file present in the working directory  during the merge, for files with merge-conflicts. | 
| `void` | Resolve(`ResolveCommand` command = null) | Mark the file as resolved, unresolved, or attempt to merge the file again. Afterwards,  update the . | 
| `String` | ToString() | Returns a  that represents this instance. | 


## `MergeJobConflictSubFile`

This enum is used by  to get paths to and contents of the  sub-files for a merge conflict.
```csharp
public enum Mercurial.MergeJobConflictSubFile
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Base | This is the base file, the common ancestor of both  and . | 
| `1` | Local | The local version of the file, the one that was present in the working folder before the  merge was initiated. | 
| `2` | Other | The other version of the file, the one that came from the branch that the merge is attempting  to merge in. | 
| `3` | Current | The current file, as present in the working directory. This is the one that will be kept  if the file is marked as resolved. | 


## `MergeJobState`

This enum is used by a  to indicate its current state.
```csharp
public enum Mercurial.MergeJobState
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | ReadyToCommit | The  is ready to commit, there are no unresolved conflicts (left.) | 
| `1` | Canceled | The  was cancelled, and reverted back to the left parent of the  merge. | 
| `2` | Committed | The  has been committed. | 
| `3` | HasUnresolvedConflicts | The  is still open, and has unresolved conflicts. | 


## `MergeResult`

This enum is used by  to signal the result of a merge command.
```csharp
public enum Mercurial.MergeResult
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Success | The merge was a success, no unresolved files, the working directory is ready to commit. | 
| `1` | UnresolvedFiles | The merge was a partial success, there are unresolved files that needs to be resolved  before the working directory is ready to commit. | 


## `MergeTools`

This class holds string constants with proper .NET identifiers for the built-in known  merge tools.
```csharp
public static class Mercurial.MergeTools

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | InternalDump | Creates three versions of the files to merge, containing the contents of local, other and base.  These files can then be used to perform a merge manually.  If the file to be merged is named "a.txt", these files will accordingly be named "a.txt.local",  "a.txt.other" and "a.txt.base" and they will be placed in the same directory as "a.txt". | 
| `String` | InternalFail | Rather than attempting to merge files that were modified on both branches,  it marks them as unresolved. The resolve command must be used to resolve these conflicts. | 
| `String` | InternalLocal | Uses the local version of files as the merged version. | 
| `String` | InternalMerge | Uses the internal non-interactive simple merge algorithm for merging files.  It will fail if there are any conflicts and leave markers in the partially merged file. | 
| `String` | InternalOther | Uses the other version of files as the merged version. | 


## `MoveCommand`

This class implements the "hg move" command ():  move files; equivalent of copy + remove.
```csharp
public class Mercurial.MoveCommand
    : MoveRenameCommandBase<MoveCommand>, ICommand, IMercurialCommand

```

## `MoveRenameCommandBase<T>`

This class serves as a base class for the  and  classes.
```csharp
public abstract class Mercurial.MoveRenameCommandBase<T>
    : IncludeExcludeCommandBase<T>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `String` | Destination | Gets or sets the destination of the move/rename command.  Default value is . | 
| `Boolean` | Force | Gets or sets a value indicating whether to forcibly copy over an existing managed file.  Default value is false. | 
| `Boolean` | RecordOnly | Gets or sets a value indicating whether to record an action that has already occured.  Default value is false. | 
| `String` | Source | Gets or sets the source of the move/rename command.  Default value is . | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `T` | WithDestination(`String` value) | Sets the value of the  property to the  specified value and returns this   or  instance. | 
| `T` | WithForce(`Boolean` value) | Sets the value of the  property to the  specified value and returns this   or  instance. | 
| `T` | WithRecordOnly(`Boolean` value) | Sets the value of the  property to the  specified value and returns this   or  instance. | 
| `T` | WithSource(`String` value) | Sets the value of the  property to the  specified value and returns this   or  instance. | 


## `NamedRevision`

This class is the base class for named revisions, like tags and bookmarks.
```csharp
public abstract class Mercurial.NamedRevision
    : IEquatable<NamedRevision>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name | Gets the name of the tag or bookmark. | 
| `Int32` | RevisionNumber | Gets the revision number the name is currently for. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`NamedRevision` other) | Indicates whether the current object is equal to another object of the same type. | 
| `Boolean` | Equals(`Object` obj) | Indicates whether the current object is equal to another object of the same type. | 
| `Int32` | GetHashCode() | Serves as a hash function for a particular type. | 


## `NoChangesFoundMercurialExecutionException`

Represents errors related to Mercurial.
```csharp
public class Mercurial.NoChangesFoundMercurialExecutionException
    : MercurialExecutionException, ISerializable, _Exception

```

## `OutgoingCommand`

This class implements the "hg outgoing" command ():  show changesets not found in the destination.
```csharp
public class Mercurial.OutgoingCommand
    : MercurialCommandBase<OutgoingCommand>, ICommand, IMercurialCommand, IMercurialCommand<IEnumerable<Changeset>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `String` | Destination | Gets or sets the destination to pull from. If , push to the  default destination. Default is . | 
| `Boolean` | Force | Gets or sets a value indicating whether to run even if the repositories are unrelated. Default is false. | 
| `Boolean` | RecurseSubRepositories | Gets or sets a value indicating whether to recurse into subrepositories.  Default is false. | 
| `String` | RemoteCommand | Gets or sets the hg command to run on the remote side.  Default is . | 
| `IEnumerable<Changeset>` | Result | Gets the result of executing the command as a collection of  objects. | 
| `Collection<RevSpec>` | Revisions | Gets the collection of revisions intended to be included in the destination.  If empty, include all changes. Default is empty. | 
| `String` | SshCommand | Gets or sets the ssh command to use when cloning.  Default is . | 
| `Boolean` | VerifyServerCertificate | Gets or sets a value indicating whether to verify the server certificate. If set to false, will ignore web.cacerts configuration.  Default value is true. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `void` | ThrowOnUnsuccessfulExecution(`Int32` exitCode, `String` standardErrorOutput) | This method should throw the appropriate exception depending on the contents of  the  and  parameters, or simply return if the execution is considered successful. | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `OutgoingCommand` | WithDestination(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `OutgoingCommand` | WithForce(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `OutgoingCommand` | WithRecurseSubRepositories(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 
| `OutgoingCommand` | WithRemoteCommand(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `OutgoingCommand` | WithRevision(`RevSpec` value) | Adds the value to the  collection property and  returns this  instance. | 
| `OutgoingCommand` | WithSshCommand(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `OutgoingCommand` | WithVerifyServerCertificate(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 


## `ParentsCommand`

This class implements the "hg parents" command ():  show the parents of the working directory or revision.
```csharp
public class Mercurial.ParentsCommand
    : MercurialCommandBase<ParentsCommand>, ICommand, IMercurialCommand, IMercurialCommand<IEnumerable<Changeset>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `IEnumerable<Changeset>` | Result | Gets the result from the command line execution, as an appropriately typed value. | 
| `RevSpec` | Revision | Gets or sets the  to get the revision of. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | Parses the standard output for results. | 
| `ParentsCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `PathsCommand`

This class implements the "hg paths" command ():  show aliases for remote repositories.
```csharp
public class Mercurial.PathsCommand
    : MercurialCommandBase<PathsCommand>, ICommand, IMercurialCommand, IMercurialCommand<IEnumerable<RemoteRepositoryPath>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<RemoteRepositoryPath>` | Result | Gets the result of executing the command as a collection of  objects. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | Parses the standard output for results. | 


## `PullCommand`

This class implements the "hg pull" command ():  pull changes from the specified source.
```csharp
public class Mercurial.PullCommand
    : MercurialCommandBase<PullCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Collection<String>` | Branches | Gets the collection of branches to pull. If empty, pull all branches.  Default is empty. | 
| `Boolean` | Force | Gets or sets a value indicating whether to force pulling from the source, even if the  source repository is unrelated. | 
| `String` | RemoteCommand | Gets or sets the hg command to run on the remote side.  Default is . | 
| `Collection<RevSpec>` | Revisions | Gets the collection of revisions to include from the .  If empty, pull all changes. Default is empty. | 
| `String` | Source | Gets or sets the source to pull from. If , pull from the  default source. Default is . | 
| `String` | SshCommand | Gets or sets the ssh command to use when cloning.  Default is . | 
| `Boolean` | Update | Gets or sets a value indicating whether to update to new branch head if changes were pulled.  Default is false. | 
| `Boolean` | VerifyServerCertificate | Gets or sets a value indicating whether to verify the server certificate. If set to false, will ignore web.cacerts configuration.  Default value is true. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `PullCommand` | WithBranch(`String` value) | Adds the value to the  collection property and  returns this  instance. | 
| `PullCommand` | WithForce(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `PullCommand` | WithRemoteCommand(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `PullCommand` | WithRevision(`RevSpec` value) | Adds the value to the  collection property and  returns this  instance. | 
| `PullCommand` | WithSource(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `PullCommand` | WithSshCommand(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `PullCommand` | WithUpdate(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `PullCommand` | WithVerifyServerCertificate(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 


## `PushCommand`

This class implements the "hg push" command ():  push changes to the specified destination.
```csharp
public class Mercurial.PushCommand
    : MercurialCommandBase<PushCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | AllowCreatingNewBranch | Gets or sets a value indicating whether to allow creating a new branch in the destination  repository. Default is false. | 
| `Collection<String>` | Bookmarks | Gets the collection of bookmarks to push.  Default is empty. | 
| `Boolean` | ChunkedTransfer | Gets or sets a value indicating whether to push large repositories in chunks.  Default is false. | 
| `String` | Destination | Gets or sets the destination to pull from. If , push to the  default destination. Default is . | 
| `Boolean` | Force | Gets or sets a value indicating whether to force push to the destination, even if  the repositories are unrelated, or pushing would create new heads in the  destination repository. Default is false. | 
| `String` | RemoteCommand | Gets or sets the hg command to run on the remote side.  Default is . | 
| `Collection<RevSpec>` | Revisions | Gets the collection of revisions to include when pushing.  If empty, push all changes. Default is empty. | 
| `String` | SshCommand | Gets or sets the ssh command to use when pushing.  Default is . | 
| `Boolean` | VerifyServerCertificate | Gets or sets a value indicating whether to verify the server certificate. If set to false, will ignore web.cacerts configuration.  Default value is true. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `PushCommand` | WithAllowCreatingNewBranch(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `PushCommand` | WithBookmark(`String` value) | Adds the value to the  collection property and  returns this  instance. | 
| `PushCommand` | WithChunkedTransfer(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 
| `PushCommand` | WithDestination(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `PushCommand` | WithForce(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `PushCommand` | WithRevision(`RevSpec` value) | Adds the value to the  collection property and  returns this  instance. | 
| `PushCommand` | WithVerifyServerCertificate(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 


## `RecoverCommand`

This class implements the "hg recover" command ():  Recover from an interrupted commit or pull.
```csharp
public class Mercurial.RecoverCommand
    : MercurialCommandBase<RecoverCommand>, ICommand, IMercurialCommand

```

## `RemoteInitCommand`

This class implements the "hg init" command ():  create a new repository at the given remote location.
```csharp
public class Mercurial.RemoteInitCommand
    : MercurialCommandBase<RemoteInitCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Location | Gets or sets the Url of the remote location to initialize a repository.  Default value is . | 
| `String` | RemoteCommand | Gets or sets the hg command to run on the remote side.  Default is . | 
| `String` | SshCommand | Gets or sets the ssh command to use when cloning.  Default is . | 
| `Boolean` | VerifyServerCertificate | Gets or sets a value indicating whether to verify the server certificate. If set to false, will ignore web.cacerts configuration.  Default value is true. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `RemoteInitCommand` | WithLocation(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `RemoteInitCommand` | WithRemoteCommand(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `RemoteInitCommand` | WithSshCommand(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `RemoteInitCommand` | WithVerifyServerCertificate(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 


## `RemoteRepositoryPath`

This class encapsulates information about the path to a remote repository related to the current  repository.
```csharp
public class Mercurial.RemoteRepositoryPath
    : IEquatable<RemoteRepositoryPath>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name | Gets the name of the path to the remote repository. | 
| `String` | Path | Gets the path to the remote repository. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`RemoteRepositoryPath` other) | Indicates whether the current object is equal to another object of the same type. | 
| `Boolean` | Equals(`Object` obj) | Indicates whether the current object is equal to another object of the same type. | 
| `Int32` | GetHashCode() | Serves as a hash function for a particular type. | 
| `String` | ToString() | Returns a  that represents the current . | 


## `RemoveCommand`

This class implements the "hg remove" command ():  remove the specified files on the next commit.
```csharp
public class Mercurial.RemoveCommand
    : IncludeExcludeCommandBase<RemoveCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Boolean` | ForceRemoval | Gets or sets a value indicating whether to remove (and delete) file even if  current status is added or modified.  Default is false. | 
| `Collection<String>` | Paths | Gets the collection of path patterns to remove from the repository. | 
| `Boolean` | RecordDeletes | Gets or sets a value indicating whether to record deletes for missing files after  the files has been deleted.  Default is false. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Cleanup() | Override this method to implement code that will execute after command  line execution. | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `RemoveCommand` | WithForceRemoval(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `RemoveCommand` | WithPath(`String` value) | Adds the value to the  collection property and  returns this  instance. | 
| `RemoveCommand` | WithRecordDeletes(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 


## `RenameCommand`

This class implements the "hg rename" command ():  rename files; equivalent of copy + remove.
```csharp
public class Mercurial.RenameCommand
    : MoveRenameCommandBase<RenameCommand>, ICommand, IMercurialCommand

```

## `Repository`

This class encapsulates a repository on disk.
```csharp
public class Mercurial.Repository

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Path | Gets the path of the repository root. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`String` path, `AddCommand` command = null) | Adds one or more files to the repository. | 
| `void` | Add(`AddCommand` command) | Adds one or more files to the repository. | 
| `void` | AddRemove(`AddRemoveCommand` command = null) | Add all new files, delete all missing files. | 
| `IEnumerable<Annotation>` | Annotate(`AnnotateCommand` command = null) | Annotates the specified item, returning annotation objects for the lines of  the file. | 
| `IEnumerable<Annotation>` | Annotate(`String` path, `AnnotateCommand` command = null) | Annotates the specified item, returning annotation objects for the lines of  the file. | 
| `void` | Archive(`String` destination, `ArchiveCommand` command = null) | Verifies the integrity of the repository. | 
| `void` | Archive(`ArchiveCommand` command = null) | Verifies the integrity of the repository. | 
| `IAsyncResult` | BeginExecute(`IMercurialCommand` command, `AsyncCallback` callback) | Executes the given  command asynchronously against  the Mercurial repository, returning a  object  keeping track of the execution. | 
| `IAsyncResult<TResult>` | BeginExecute(`IMercurialCommand<TResult>` command, `AsyncCallback` callback) | Executes the given  command asynchronously against  the Mercurial repository, returning a  object  keeping track of the execution. | 
| `BisectResult` | Bisect(`BisectState` state, `BisectCommand` command = null) | Bisects the repository, doing a subdivision search for a good changeset. | 
| `BisectResult` | Bisect(`BisectCommand` command) | Bisects the repository, doing a subdivision search for a good changeset. | 
| `void` | Bookmark(`BookmarkCommand` command) | Creates, deletes, moves, or renames a bookmark. | 
| `void` | Bookmark(`String` name, `BookmarkCommand` command = null) | Creates, deletes, moves, or renames a bookmark. | 
| `void` | Bookmark(`String` name, `RevSpec` revision, `BookmarkCommand` command = null) | Creates, deletes, moves, or renames a bookmark. | 
| `IEnumerable<Bookmark>` | Bookmarks(`BookmarksCommand` command = null) | Get the collection of existing bookmarks in this . | 
| `String` | Branch(`BranchCommand` command = null) | Gets or sets the current branch name. | 
| `String` | Branch(`String` name, `BranchCommand` command = null) | Gets or sets the current branch name. | 
| `IEnumerable<BranchHead>` | Branches(`BranchesCommand` command = null) | List repository named branches. | 
| `void` | Bundle(`String` fileName, `String` destination, `BundleCommand` command = null) | Bundles changesets into a changegroup file, a bundle. | 
| `void` | Bundle(`String` fileName, `BundleCommand` command = null) | Bundles changesets into a changegroup file, a bundle. | 
| `void` | Bundle(`BundleCommand` command) | Bundles changesets into a changegroup file, a bundle. | 
| `String` | Cat(`String` filename, `CatCommand` command = null) | Retrieve the current or given revisions of file(s). | 
| `String` | Cat(`CatCommand` command) | Retrieve the current or given revisions of file(s). | 
| `void` | Clone(`CloneCommand` command) | Clones a repository into this . | 
| `void` | Clone(`String` source, `CloneCommand` command = null) | Clones a repository into this . | 
| `RevSpec` | Commit(`CommitCommand` command) | Commits the specified files or all outstanding changes to the repository. | 
| `RevSpec` | Commit(`String` message, `CommitCommand` command = null) | Commits the specified files or all outstanding changes to the repository. | 
| `void` | Copy(`String` source, `String` destination, `CopyCommand` command = null) | Copies one or more files from one place to another, and records the actions  as copy-commands in the next commit. | 
| `void` | Copy(`CopyCommand` command) | Copies one or more files from one place to another, and records the actions  as copy-commands in the next commit. | 
| `String` | Diff(`RevSpec` revisions, `DiffCommand` command = null) | Diff repository (or selected files). | 
| `String` | Diff(`DiffCommand` command = null) | Diff repository (or selected files). | 
| `void` | EndExecute(`IAsyncResult` result) | Finalizes the asynchronous execution started with . | 
| `TResult` | EndExecute(`IAsyncResult<TResult>` result) | Finalizes the asynchronous execution started with . | 
| `TResult` | Execute(`IMercurialCommand<TResult>` command) | Executes the given  command against  the Mercurial repository. | 
| `void` | Execute(`IMercurialCommand` command) | Executes the given  command against  the Mercurial repository. | 
| `void` | Forget(`String` path, `ForgetCommand` command = null) | Forgets one or more tracked files in the repository, making Mercurial  stop tracking them. | 
| `void` | Forget(`ForgetCommand` command) | Forgets one or more tracked files in the repository, making Mercurial  stop tracking them. | 
| `IEnumerable<Changeset>` | Heads(`HeadsCommand` command = null) | Get current repository heads or get branch heads. | 
| `RevSpec` | Identify(`IdentifyCommand` command = null) | Identifies the working copy. | 
| `IEnumerable<Changeset>` | Incoming(`IncomingCommand` command = null) | Retrieve new changesets found in the default source. | 
| `IEnumerable<Changeset>` | Incoming(`String` source, `IncomingCommand` command = null) | Retrieve new changesets found in the default source. | 
| `void` | Init(`InitCommand` command = null) | Initializes a new repository in the directory this  refers to. | 
| `IEnumerable<Changeset>` | Log(`LogCommand` command = null) | Gets all the changesets in the log. | 
| `IEnumerable<Changeset>` | Log(`RevSpec` set, `LogCommand` command = null) | Gets all the changesets in the log. | 
| `IEnumerable<String>` | Manifest(`RevSpec` revision, `ManifestCommand` command = null) | Output the given revision of the project manifest. | 
| `IEnumerable<String>` | Manifest(`ManifestCommand` command = null) | Output the given revision of the project manifest. | 
| `MergeResult` | Merge(`RevSpec` revision, `MergeCommand` command = null) | Performs a merge between the current working folder and the specified revision. | 
| `MergeResult` | Merge(`MergeCommand` command = null) | Performs a merge between the current working folder and the specified revision. | 
| `void` | Move(`MoveCommand` command) | Move files; equivalent of copy + remove. | 
| `void` | Move(`String` source, `String` destination, `MoveCommand` command = null) | Move files; equivalent of copy + remove. | 
| `IEnumerable<Changeset>` | Outgoing(`OutgoingCommand` command = null) | Retrieve changesets not found in the default destination. | 
| `IEnumerable<Changeset>` | Outgoing(`String` destination, `OutgoingCommand` command = null) | Retrieve changesets not found in the default destination. | 
| `IEnumerable<Changeset>` | Parents(`ParentsCommand` command = null) | Retrieve the parents of the working directory or revision. | 
| `IEnumerable<RemoteRepositoryPath>` | Paths(`PathsCommand` command = null) | Retrieve aliases for remote repositories. | 
| `void` | Pull(`PullCommand` command = null) | Pull changes from the specified source. | 
| `void` | Pull(`String` source, `PullCommand` command = null) | Pull changes from the specified source. | 
| `void` | Push(`PushCommand` command = null) | Push changes to the specified destination. | 
| `void` | Push(`String` destination, `PushCommand` command = null) | Push changes to the specified destination. | 
| `void` | Recover(`RecoverCommand` command = null) | Recover from an interrupted commit or pull. | 
| `void` | Remove(`String` path, `RemoveCommand` command = null) | Removes one or more files from the repository. | 
| `void` | Remove(`RemoveCommand` command) | Removes one or more files from the repository. | 
| `void` | Rename(`RenameCommand` command) | Rename files; equivalent of copy + remove. | 
| `void` | Rename(`String` source, `String` destination, `RenameCommand` command = null) | Rename files; equivalent of copy + remove. | 
| `void` | Resolve(`String` file, `ResolveCommand` command = null) | Mark the file as resolved. | 
| `void` | Resolve(`String` file, `ResolveAction` action, `ResolveCommand` command = null) | Mark the file as resolved. | 
| `IEnumerable<MergeConflict>` | Resolve(`ResolveCommand` command) | Mark the file as resolved. | 
| `void` | Revert(`RevertCommand` command) | Restore individual files or directories to an earlier state. | 
| `void` | Revert(`String` name, `RevertCommand` command = null) | Restore individual files or directories to an earlier state. | 
| `void` | Rollback(`RollbackCommand` command = null) | Roll back the last transaction (dangerous.) | 
| `MergeJob` | StartMerge(`MergeCommand` command = null) | Starts a controlled merge, using the  helper class to control the process. | 
| `IEnumerable<FileStatus>` | Status(`StatusCommand` command = null) | Retrieves the status of changed files in the working directory. | 
| `RepositorySummary` | Summary(`SummaryCommand` command = null) | Summarize working directory state. | 
| `void` | Tag(`TagCommand` command) | Add or remove a tag for a changeset. | 
| `void` | Tag(`String` name, `TagCommand` command = null) | Add or remove a tag for a changeset. | 
| `IEnumerable<Tag>` | Tags(`TagsCommand` command = null) | List repository tags. | 
| `Changeset` | Tip(`TipCommand` command = null) | Retrieves the tip revision. | 
| `String` | ToString() | Returns a  that represents the current . | 
| `void` | Unbundle(`String` fileName, `UnbundleCommand` command = null) | Apply one or more changegroup files generated by the bundle command. | 
| `void` | Unbundle(`UnbundleCommand` command) | Apply one or more changegroup files generated by the bundle command. | 
| `void` | Update(`UpdateCommand` command = null) | Updates the working copy to a new revision. | 
| `void` | Update(`RevSpec` revision, `UpdateCommand` command = null) | Updates the working copy to a new revision. | 
| `void` | Verify(`VerifyCommand` command = null) | Verifies the integrity of the repository. | 


## `RepositorySummary`

This class contains a summary of the repository state, as returned by the  .
```csharp
public class Mercurial.RepositorySummary

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Branch | Gets the name of the branch the current working folder is on. | 
| `Boolean` | IsInMerge | Gets a value indicating whether the current working directory is currently in a pending merge. | 
| `Int32` | NumberOfModifiedFiles | Gets the number of modified files in the working directory. | 
| `Int32` | NumberOfNewChangesets | Gets the number of new changesets that exists in the history following the one that the  working state is at. | 
| `Int32` | NumberOfUnknownFiles | Gets the number of unknown files in the working directory. | 
| `Int32` | NumberOfUnresolvedFiles | Gets the number of unresolved files in the currently pending merge. | 
| `IEnumerable<Int32>` | ParentRevisionNumbers | Gets the collection of parent revision numbers for the current working folder. | 
| `String` | RawOutput | Gets the raw output from the hg summary command. | 
| `Boolean` | UpdatePossible | Gets a value indicating whether an update is possible to perform, basically the working  directory is not at the head. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `RepositorySummary` | Parse(`String` standardOutput) | Parses the standard output from executing a 'hg summary' command  and returns a . | 


## `ResolveAction`

This enum is used by .Action to specify  which action to take on the files selected.
```csharp
public enum Mercurial.ResolveAction
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | MarkResolved | Mark the selected files as resolved. | 
| `1` | MarkUnresolved | Mark the selected files as unresolved. | 
| `2` | RedoMerge | Attempt to redo the merge operation. | 
| `3` | List | List the resolution status of the selected files. | 


## `ResolveCommand`

This class implements the "hg resolve" command ():  Redo merges or set/view the merge status of files.
```csharp
public class Mercurial.ResolveCommand
    : IncludeExcludeCommandBase<ResolveCommand>, ICommand, IMercurialCommand, IMercurialCommand<IEnumerable<MergeConflict>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ResolveAction` | Action | Gets or sets the  to take.  Default value is . | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Collection<String>` | Files | Gets the collection of files to process. | 
| `String` | MergeTool | Gets or sets the merge tool to use.  Default value is  in which case the default merge tool(s) are used. | 
| `IEnumerable<MergeConflict>` | Result | Gets the result from the command line execution, as an appropriately typed value. | 
| `Boolean` | SelectAll | Gets or sets a value indicating whether to select all unresolved files.  Default value is false. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Cleanup() | Override this method to implement code that will execute after command  line execution. | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `ResolveCommand` | WithAction(`ResolveAction` value) | Sets the  property to the specified value and  returns this  instance. | 
| `ResolveCommand` | WithFile(`String` value) | Adds the value to the  collection property and  returns this  instance. | 
| `ResolveCommand` | WithMergeTool(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `ResolveCommand` | WithSelectAll(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 


## `RevertCommand`

This class implements the "hg revert" command ():  restore individual files or directories to an earlier state.
```csharp
public class Mercurial.RevertCommand
    : IncludeExcludeCommandBase<RevertCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Collection<String>` | Names | Gets the collection of names (of files or directories) to revert. | 
| `Nullable<DateTime>` | RevertToDate | Gets or sets the  value to revert the files to;  or null to not use date-specification.  Default value is null. | 
| `RevSpec` | Revision | Gets or sets the  to revert to. | 
| `Boolean` | SaveBackup | Gets or sets a value indicating whether to store backup files (.orig) when reverting changes.  Default value is true. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ThrowOnUnsuccessfulExecution(`Int32` exitCode, `String` standardErrorOutput) | This method should throw the appropriate exception depending on the contents of  the  and  parameters, or simply return if the execution is considered successful. | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `RevertCommand` | WithName(`String` value) | Adds the value to the  collection property and  returns this  instance. | 
| `RevertCommand` | WithRevertToDate(`Nullable<DateTime>` value) | Sets the  property to the specified value and  returns this  instance. | 
| `RevertCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 
| `RevertCommand` | WithSaveBackup(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 


## `RevSpec`

Specifies a set of revisions, typically used to extract only  a portion of the log, or specifying diff ranges
```csharp
public class Mercurial.RevSpec
    : IEquatable<RevSpec>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | AllOrNothing | Gets a  that will include all changesets in this set, only if  all changesets specified are present, otherwise it will be an empty set. | 
| `RevSpec` | Ancestors | Gets a  that selects all changesets that are ancestors of a changeset  in this set. | 
| `RevSpec` | Branches | Gets a  object that selects all changesets that  belongs to branches found in this . | 
| `RevSpec` | Children | Gets a  object that selects all changesets that are child  changesets of changesets in this . | 
| `RevSpec` | Descendants | Gets a  that selects all changesets that are descendants of a changeset  in this set. | 
| `RevSpec` | LeftParent | Gets a  that selects all the left parents of changesets  in this set. | 
| `RevSpec` | Max | Gets a new  that selects the changeset with the highest revision  number of this set. | 
| `RevSpec` | Min | Gets a new  that selects the changeset with the lowest revision  number of this set. | 
| `RevSpec` | Not | Gets a  object that selects all changesets that are not  part of the current . | 
| `RevSpec` | Parents | Gets a  object that selects all changesets that is a parent  changesets of changesets in this . | 
| `RevSpec` | RightParent | Gets a  that selects all the right parents of changesets  in this set. | 
| `RevSpec` | Roots | Gets a  object that selects all changesets that has no parents in the set. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | And(`RevSpec` revSpec) | Selects all changesets that are both in this  and also in . | 
| `Boolean` | Equals(`RevSpec` other) | Indicates whether the current object is equal to another object of the same type. | 
| `Boolean` | Equals(`Object` obj) | Indicates whether the current object is equal to another object of the same type. | 
| `RevSpec` | Except(`RevSpec` revSpec) | Select all changesets in this  specification, but  not in . | 
| `Int32` | GetHashCode() | Serves as a hash function for a particular type. | 
| `RevSpec` | Limit(`Int32` amount) | Returns a  that selects the first "n" changesets of the set. | 
| `RevSpec` | Or(`RevSpec` revSpec) | Selects all changesets that either in this  or in . | 
| `String` | ToString() | Returns a  that represents this instance. | 


Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | All | Gets a  object that selects all the changesets in the repository. | 
| `RevSpec` | Bookmarks | Gets a new  that includes all changesets identified by  bookmarks. | 
| `RevSpec` | Closed | Gets a  object that selects all changesets that close a branch. | 
| `RevSpec` | Heads | Gets a  that selects all changesets that is a named branch head. | 
| `RevSpec` | Merges | Gets a  that selects all changesets that are merges. | 
| `RevSpec` | Null | Gets a  object that select the null revision, the revision that is  the initial, empty repository, revision, the parent of revision 0. | 
| `RevSpec` | WorkingDirectoryParent | Gets a  object that select the parent revision of the working directory. If an  uncommitted merge is in progress, pick the first parent. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `RevSpec` | Adds(`String` pattern) | Returns a  that will include all changesets that add a file  with a name that matches the specified pattern. | 
| `RevSpec` | Affects(`String` pattern) | Returns a  that will include all changesets that affects a file  with a name that matches the specified pattern. | 
| `RevSpec` | AncestorsOf(`RevSpec` revSpec) | Create a  that includes the revision  specified and all ancestor revisions. | 
| `RevSpec` | Author(`String` name) | Selects all changesets committed by the specified . | 
| `RevSpec` | Bookmark(`String` name) | Creates a new  that will include the changeset idenfitied by  the specified bookmark name. | 
| `RevSpec` | Bracketed(`RevSpec` from, `RevSpec` to) | Create a  that includes the revisions  specified, and all revisions that are both descendants of  and ancestors of | 
| `RevSpec` | ByBranch(`String` name) | Select a revision based on its branch name, will select the  tipmost revision that belongs to the named branch. | 
| `RevSpec` | ById(`String` id) | Select a revision based on identifying hash prefix. | 
| `RevSpec` | ByRevisionNumber(`Int32` revisionNumber) | Select a revision based on its revision number. | 
| `RevSpec` | ByTag(`String` name) | Select a revision based on tag. | 
| `RevSpec` | ByUser(`String` name) | Select all changesets committed by the specified user. | 
| `RevSpec` | CommonAncestorOf(`RevSpec` single1, `RevSpec` single2) | Create a  that includes the changeset that is the common  ancestor of the two single changeset specifications. | 
| `RevSpec` | Contains(`String` pattern) | Returns a  that will include all changesets that contains a file  with a name that matches the specified pattern. | 
| `RevSpec` | DescendantsOf(`RevSpec` revSpec) | Create a  that includes the revision  specified and all descendant revisions. | 
| `RevSpec` | From(`RevSpec` revSpec) | Create a  that includes a range  of revisions, starting with the specified  and runs all the way up to and including  the tip. | 
| `RevSpec` | GreatestCommonAncestorOf(`RevSpec` revision1, `RevSpec` revision2) | Create a  that includes the greatest common  ancestor of the two changesets. | 
| `RevSpec` | Grep(`String` pattern) | Returns a  that will include all changesets that has a commit message,  author name or names of changed files that matches the regular expression pattern. | 
| `RevSpec` | InBranch(`String` name) | Select all changesets in the specified branch. | 
| `RevSpec` | Keyword(`String` pattern) | Returns a  that will include all changesets that has a commit message,  author name or names of changed files that matches the pattern. | 
| `RevSpec` | Modifies(`String` pattern) | Returns a  that will include all changesets that modifies a file  with a name that matches the specified pattern. | 
| `RevSpec` | Outgoing(`String` path) | Returns a  that selects all changesets not found in the specified  destination repository, or if no path is specified, not found in the default push location. | 
| `RevSpec` | Range(`RevSpec` from, `RevSpec` to) | Create a  that includes a range  of revisions, by simply selecting all changesets that has  a revision number in the specified range. | 
| `RevSpec` | Single(`Int32` revision) | Select a revision based on its locally unique revision  number. | 
| `RevSpec` | Single(`String` hash) | Select a revision based on its locally unique revision  number. | 
| `RevSpec` | Tagged() | Returns a  that selects all tagged changesets. | 
| `RevSpec` | Tagged(`String` name) | Returns a  that selects all tagged changesets. | 
| `RevSpec` | To(`RevSpec` revSpec) | Create a  that includes a range  of revisions, starting with the first revision in the  repository, and ending with the specified  .  the tip. | 


## `RollbackCommand`

This class implements the "hg rollback" command ():  Roll back the last transaction (dangerous.)
```csharp
public class Mercurial.RollbackCommand
    : MercurialCommandBase<RollbackCommand>, ICommand, IMercurialCommand

```

## `ShowConfigCommand`

This class implements the "hg showconfig" command ():  show combined config settings from all hgrc files.
```csharp
public class Mercurial.ShowConfigCommand
    : MercurialCommandBase<ShowConfigCommand>, ICommand, IMercurialCommand, IMercurialCommand<IEnumerable<ConfigurationEntry>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<ConfigurationEntry>` | Result | Gets the result of executing the command as a collection of  objects. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 


## `StatusCommand`

This class implements the "hg status" command ():  show changed files in the working directory.
```csharp
public class Mercurial.StatusCommand
    : MercurialCommandBase<StatusCommand>, ICommand, IMercurialCommand, IMercurialCommand<IEnumerable<FileStatus>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `FileStatusIncludes` | Include | Gets or sets a value indicating which kind of status codes to include. Default is  . | 
| `IEnumerable<FileStatus>` | Result | Gets the result of executing the command as a collection of  objects. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | Parses the standard output for results. | 
| `StatusCommand` | WithInclude(`FileStatusIncludes` value) | Sets the  property to the specified value and  returns this  instance. | 


## `SummaryCommand`

This class implements the "hg summary" command ():  summarize working directory state.
```csharp
public class Mercurial.SummaryCommand
    : MercurialCommandBase<SummaryCommand>, ICommand, IMercurialCommand, IMercurialCommand<RepositorySummary>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CheckPushAndPull | Gets or sets a value indicating whether to check for push and pull against the  default remote repository. | 
| `RepositorySummary` | Result | Gets the result from the command line execution, as an appropriately typed value. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 
| `SummaryCommand` | WithCheckPushAndPull(`Boolean` value) | Sets the  property to the specified value and  returns this  instance. | 


## `Tag`

This class encapsulates information about a single persistent tag in the repository.
```csharp
public class Mercurial.Tag
    : NamedRevision, IEquatable<NamedRevision>, IEquatable<Tag>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Tag` other) | Indicates whether the current object is equal to another object of the same type. | 
| `Boolean` | Equals(`Object` obj) | Indicates whether the current object is equal to another object of the same type. | 
| `Int32` | GetHashCode() | Serves as a hash function for a particular type. | 
| `String` | ToString() | Returns a  that represents the current . | 


## `TagAction`

This enum is used to specify which action to take for a tag, when using the  .
```csharp
public enum Mercurial.TagAction
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Add | Add a new tag with the specified name. | 
| `1` | Remove | Remove a tag with the specified name. | 


## `TagCommand`

This class implements the "hg tag" command ():  add one or more tags for the current or given revision.
```csharp
public class Mercurial.TagCommand
    : MercurialCommandBase<TagCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `TagAction` | Action | Gets or sets a value indicating whether to add or remove the tag.  Default is . | 
| `Boolean` | IsLocal | Gets or sets a value indicating whether to add or remove a local tag. If false, a changeset  will be committed that edits the .hgtags file accordingly.  Default is false. | 
| `String` | Message | Gets or sets the commit message to use when committing the tag. | 
| `String` | Name | Gets or sets the name of the tag to add or remove. | 
| `String` | OverrideAuthor | Gets or sets the username to use when committing;  or  to use the username configured in the repository or by  the current user. Default is . | 
| `Nullable<DateTime>` | OverrideTimestamp | Gets or sets the timestamp  to use when committing;  or null which means use the current date and time. Default is null. | 
| `Boolean` | ReplaceExisting | Gets or sets a value indicating whether to replace an existing tag, in effect moving the tag to  a different changeset. Without this flag, adding a tag that already exists  will result in a  being thrown.  Default is false. | 
| `RevSpec` | Revision | Gets or sets which revision to tag, or null for the parent of the  working folder.  Default is null. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `TagCommand` | WithAction(`TagAction` value) | Sets the  property to the specified value and  returns this  instance. | 
| `TagCommand` | WithIsLocal(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `TagCommand` | WithMessage(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `TagCommand` | WithName(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `TagCommand` | WithOverrideAuthor(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `TagCommand` | WithOverrideTimestamp(`DateTime` value) | Sets the  property to the specified value and  returns this  instance. | 
| `TagCommand` | WithReplaceExisting(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `TagCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `TagsCommand`

This class implements the "hg tags" command ():  list repository tags.
```csharp
public class Mercurial.TagsCommand
    : MercurialCommandBase<TagsCommand>, ICommand, IMercurialCommand, IMercurialCommand<IEnumerable<Tag>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<Tag>` | Result | Gets the result from the command line execution, as an appropriately typed value. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 


## `TipCommand`

This class implements the "hg tip" command ():  show the tip revision.
```csharp
public class Mercurial.TipCommand
    : MercurialCommandBase<TipCommand>, ICommand, IMercurialCommand, IMercurialCommand<Changeset>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | Arguments | Gets all the arguments to the , or an  empty array if there are none. | 
| `Changeset` | Result | Gets the result of executing the command as a  object. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 


## `UnbundleCommand`

This class implements the "hg unbundle" command ():  apply one or more changegroup files.
```csharp
public class Mercurial.UnbundleCommand
    : MercurialCommandBase<UnbundleCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Collection<String>` | FileNames | Gets the collection of filenames of bundle files to apply, in the order to apply them.  Default is empty. | 
| `Boolean` | Update | Gets or sets a value indicating whether to update to new branch head if changesets were unbundled.  Default is false. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ThrowOnUnsuccessfulExecution(`Int32` exitCode, `String` standardErrorOutput) | This method should throw the appropriate exception depending on the contents of  the  and  parameters, or simply return if the execution is considered successful. | 
| `void` | Validate() | Validates the command configuration. This method should throw the necessary  exceptions to signal missing or incorrect configuration (like attempting to  add files to the repository without specifying which files to add.) | 
| `UnbundleCommand` | WithFileName(`String` value) | Adds the value to the  collection property and  returns this  instance. | 
| `UnbundleCommand` | WithUpdate(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 


## `UnresolvedFilesAfterUnbundleMercurialExecutionException`

Represents errors related to Mercurial.
```csharp
public class Mercurial.UnresolvedFilesAfterUnbundleMercurialExecutionException
    : MercurialExecutionException, ISerializable, _Exception

```

## `UpdateCommand`

This class implements the "hg update" command ():  update working directory (or switch revisions.)
```csharp
public class Mercurial.UpdateCommand
    : MercurialCommandBase<UpdateCommand>, ICommand, IMercurialCommand

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | AcrossBranches | Gets or sets a value indicating whether to update across branches if there are no uncommitted changes.  Default is false. | 
| `Boolean` | Clean | Gets or sets a value indicating whether to do a clean update, discarding uncommitted changes in the process (no backup.)  Default is false. | 
| `String` | MergeTool | Gets or sets the merge tool to use for rebase.  Default value is , which means the default merge tool is to  be used. | 
| `RevSpec` | Revision | Gets or sets the  to update the working copy to. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UpdateCommand` | WithAcrossBranches(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `UpdateCommand` | WithClean(`Boolean` value = True) | Sets the  property to the specified value and  returns this  instance. | 
| `UpdateCommand` | WithMergeTool(`String` value) | Sets the  property to the specified value and  returns this  instance. | 
| `UpdateCommand` | WithRevision(`RevSpec` value) | Sets the  property to the specified value and  returns this  instance. | 


## `VerifyCommand`

This class implements the "hg verify" command ():  verify the integrity of the repository.
```csharp
public class Mercurial.VerifyCommand
    : MercurialCommandBase<VerifyCommand>, ICommand, IMercurialCommand

```

## `VersionCommand`

This class implements the "hg version" command ():  output version and copyright information.
```csharp
public class Mercurial.VersionCommand
    : MercurialCommandBase<VersionCommand>, ICommand, IMercurialCommand, IMercurialCommand<String>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Result | Gets the result of executing the command as a  containing the output  of executing "hg version". | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ParseStandardOutputForResults(`Int32` exitCode, `String` standardOutput) | This method should parse and store the appropriate execution result output  according to the type of data the command line client would return for  the command. | 


