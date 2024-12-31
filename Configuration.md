Pathwinder requires a configuration file be present to provide it with the rules it should follow when redirecting filesystem locations.  The configuration file, Pathwinder.ini, follows standard INI format: name-value pairs scoped into different sections.

Pathwinder will display a warning message box and automatically enable logging if it detects a configuration file error on application start-up. Consult the log file that Pathwinder places on the desktop for the details of any errors.

## Configuration File Structure

The structure of Pathwinder's configuration file consists of an initial section for global configuration options followed by an optional section of variable definitions and finally one section per filesystem rule. An example configuration file is shown below, containing default values for all of the global configuration settings and generally showing how to create a filesystem rule.

```ini
; Global configuration options appear at the top.
; No section name is present.
; Default values are shown here.

LogLevel = 0

; Comments are supported,
; as long as they are on lines of their own.


[Definitions]
; Variable definitions go here.
; They can be referenced elsewhere in this section or even inside filesystem rule sections.
; This section does not exist by default.


; Filesystem rules exist in their own named sections. None exist by default.
; This section defines a filesystem rule called "MyRedirectionRule" but the actual name can be arbitrary.
[FilesystemRule:MyRedirectionRule]
OriginDirectory = C:\SomeDirectoryPath\Origin
TargetDirectory = C:\SomeOtherDirectoryPath\Target


; Multiple filesystem rules can exist in a configuration file.
[FilesystemRule:AnotherRule]
OriginDirectory = C:\AnotherRuleDirectoryPath\Origin
TargetDirectory = C:\AnotherRuleDirectoryPath2\Target

; A filesystem rule can include one or more file patterns.
; File patterns are allowed to include wildcards '*' and '?' but they are not regular expressions.
FilePattern = *.txt
FilePattern = save???.sav
FilePattern = OneSpecificFile.dat
```

### Global Settings

At global scope (i.e. at the top of the file, before any sections are listed), the following settings are supported.

- **LogLevel**, an integer value used to configure logging. This is useful when testing configuration files and when troubleshooting. When logging is enabled, messages produced by Pathwinder are written to a file on the current user's desktop that is named to identify Pathwinder, the executable name, and the process ID number. A value for this setting should only be specified once.
   - 0 means logging is disabled. This is the default.
   - 1 means to include error messages only.
   - 2 means to include errors and warnings.
   - 3 means to include errors, warnings, and informational messages.
   - 4 means to include errors, warnings, informational messages, and several internal debugging messages.
   - 5 means to include errors, warnings, informational messages, and all internal debugging messages. This level is extremely verbose.

### Variable Definitions

This section exists for convenience. It allows arbitrary string-valued variables to be defined that can be referenced either in this same section or in filesystem rules sections when specifying origin and target directory paths.

Variables defined in this section can be hard-coded constants or can include embedded references. See [Dynamic Reference Resolution](#dynamic-reference-resolution) for more information.

### Filesystem Rules

Within a configuration file, a section named "FilesystemRule:*name*" defines a filesystem rule called *name*. The name can be arbitrary, but it must be unique among all filesystem rules in the same configuration file, and it is used for logging to identify which filesystem rule caused Pathwinder to decide to redirect a particular file operation.

Defining a filesystem rule requires that the two directories below be included in a filesystem rule section. Definitions and conceptual explanations for what these directories signify are available on the [Home](https://github.com/samuelgr/Pathwinder/wiki/Home#concepts-and-terminology) page.

- **OriginDirectory**, a string value that identifies a filesystem rule's *origin directory*.
- **TargetDirectory**, a string value that identifies a filesystem rule's *target directory*.

Origin and target directories must both be full and absolute paths beginning with a drive letter, but they can include relative path components such as "." to refer to the current directory and ".." to refer to the parent directory. For example, "C:\\SomeBaseDir\\.\\SomeSubDir\\..\\AnotherSubDir" is allowed because it is an absolute path that includes relative components, but "..\\AnotherDir" is a completely relative path and is not allowed. Entirely relative paths leave some ambiguity as to the base directory and are explicitly forbidden, but relative path components are supported to allow the directory hierarchy to be traversed in ways that can be useful. See [Dynamic Reference Resolution](#dynamic-reference-resolution) for more information on how to instruct Pathwinder to determine an approprate base directory automatically and at runtime.

The scope of a filesystem rule can be restricted by supplying one or more file patterns along with it. File names that match any of the file patterns are considered in-scope for the corresponding rule, and all other files are considered out-of-scope. These would be specified using the optional configuration setting below.

- **FilePattern**, a string value that represents one or more file names that should be included within the scope of the filesystem rule.
   - Multiple file patterns can be specified for each filesystem rule. A filename is considered a match if it matches *any* of the file patterns associated with a filesystem rule.
   - If no file patterns are specified, it is assumed that there is no restriction on the scope of a filesystem rule. This is semantically equivalent to including FilePattern = * as a configuration setting, and Pathwinder treats the two as equivalent.

File and directory names are case-insensitive. This applies to a filesystem rule's origin directory and target directory as well as all of its file patterns. Filesystem rule names, however, are case-sensitive.

Exactly how files from the target directory are presented in the origin directory, and what this means for files already present in the origin directory, can be customized per filesystem rule. This type of customization would be applied using the configuration setting shown below. Refer to the [Mechanics of Filesystem Rules](https://github.com/samuelgr/Pathwinder/wiki/Mechanics-of-Filesystem-Rules) page for more information on how it works.

- **RedirectMode**, a string value that controls the behavior of the illusion that Pathwinder presents to the application.
   - **Simple** is the default. The in-scope contents of the target directory *completely replace* any in-scope files that already exist in the origin directory. Pathwinder presents to the application all in-scope files in the target directory and hides all in-scope files that already exist in the origin directory.
   - **Overlay** is a more permissive mode and allows the target directory's contents to be effectively merged seamlessly with the origin directory's contents. In-scope files present in the target directory take precedence over in-scope files present in the origin directory, but existing in-scope files in the origin directory are still available.


#### Constraints

Pathwinder supports multiple filesystem rules but imposes constraints so that it can properly ensure a consist filesystem is presented to the application and to avoid corner cases that arise from arbitrarily-complicated intertwining of origin and target directories among multiple rules. These constraints are checked at program startup, once Pathwinder has finished reading the configuration file and has attempted to create the internal filesystem rule objects.

Constraints imposed on **individual filesystem rules**:

- Completely relative paths are not supported for origin and target directories. Paths must begin with a proper drive letter or a dynamic reference that resolves to an absolute path including drive letter.
    ```ini
    ; This rule violates a constraint because both origin and target directories are completely relative.
    [FilesystemRule:ConstraintViolation]
    OriginDirectory = ..\OriginDir
    TargetDirectory = TargetDir
    ```
- File patterns are intended to be names of files within directories and cannot include subdirectories. Therefore, backslash ('\\') characters are forbidden.
    ```ini
    ; This rule violates a constraint because the file pattern contains forbidden characters.
    [FilesystemRule:ConstraintViolation]
    OriginDirectory = C:\OriginDir
    TargetDirectory = C:\TargetDir
    FilePattern = Subdir\*.txt
    ```
- Filesystem roots (for example, "C:" or "D:") may not be the origin or target directory of any rule. Redirection of entire drive letters is not supported.
    ```ini
    ; This rule violates a constraint because the origin directory is a filesystem root.
    [FilesystemRule:ConstraintViolation]
    OriginDirectory = C:
    TargetDirectory = D:\SomeOtherDirectory
    ```

Constraints imposed to ensure consistency **between multiple filesystem rules**:

- All rule names must be unique. Multiple filesystem rules having the same name are forbidden.
- A rule's origin directory cannot be the target directory of another rule, but multiple rules are allowed to have the same origin directory.
    ```ini
    [FilesystemRule:Example]
    OriginDirectory = C:\OriginDir
    TargetDirectory = C:\TargetDir

    ; This rule violates a constraint.
    ; Its origin is the same as the target directory of the rule above.
    [FilesystemRule:ConstraintViolation]
    OriginDirectory = C:\TargetDir
    TargetDirectory = D:\SomeOtherDirectory
    ```
- A rule's target directory cannot be the origin or target directory of another rule.
    ```ini
    [FilesystemRule:Example]
    OriginDirectory = C:\OriginDir
    TargetDirectory = C:\TargetDir

    ; This rule violates a constraint.
    ; Its target directory is the same as the target directory of the rule above.
    [FilesystemRule:ConstraintViolation]
    OriginDirectory = D:\AnotherOriginDir
    TargetDirectory = C:\TargetDir
    ```
- All target directories must be completely unrelated to each other and to origin directories in the filesystem hierarchy. In other words, no target directory can have any other rule's origin directory or target directory as an ancestor in the filesystem.
    ```ini
    [FilesystemRule:Example]
    OriginDirectory = C:\OriginDir
    TargetDirectory = C:\TargetDir

    ; This rule violates a constraint.
    ; Target directory of rule Example is a few levels up from this rule's target directory.
    [FilesystemRule:ConstraintViolation1]
    OriginDirectory = D:\AnotherOriginDir
    TargetDirectory = C:\TargetDir\Subdir1\Subdir2

    ; This rule violates a constraint.
    ; Origin directory of rule Example is a few levels up from this rule's target directory.
    [FilesystemRule:ConstraintViolation2]
    OriginDirectory = E:\YetAnotherOriginDir
    TargetDirectory = C:\OriginDir\Subdir1\Subdir2
    ```
- A rule's origin directory must either exist as a real directory or not exist at all. It cannot exist as a file or some other non-directory type in the filesystem hierarchy.
    ```ini
    ; This rule might violate a constraint, based on the real filesystem contents.
    ; See the images below, in particular the state of C:\TopLevel\Origin.
    [FilesystemRule:MaybeConstraintViolation]
    OriginDirectory = C:\TopLevel\Origin
    TargetDirectory = C:\SomeTargetDir
    ```

    ![No constraint violation because origin directory does not exist](images/configuration-constraints-origin-does-not-exist.svg)

    ![No constraint violation because origin directory exists and is a directory](images/configuration-constraints-origin-exists-is-directory.svg)

    ![Constraint violation because origin directory exists and is a file](images/configuration-constraints-origin-exists-not-directory.svg)

#### Automatically-Generated Rules

In some situations, Pathwinder will automatically generate filesystem rules. The purpose of these automatically-generated rules is to simplify the implementation and enable Pathwinder to present a consistent view of the filesystem to the application.

##### Parents of Origin Directories

Pathwinder expects that the immediate parent directory of any rule's origin directory either exists as a real directory or serves as the origin directory for another rule. Consider the following example configuration file, and assume that the directory "C:\TopLevel" does not exist.

```ini
; Immediate parent of the origin directory is C:\TopLevel\Sub1,
; which does not exist.
[FilesystemRule:Level2]
OriginDirectory = C:\TopLevel\Sub1\Sub2
TargetDirectory = C:\TargetDir2
```

In this situation, Pathwinder is asked to present "C:\TopLevel\Sub1\Sub2" to the application as an illusion, but it is not told to do anything with "C:\TopLevel" or "C:\TopLevel\Sub1" and thus would not know what to do if the application makes requests for those directories. For example, it is not clear what to do if the application asks to enumerate the contents of "C:\TopLevel" or to create the file "C:\TopLevel\File1.txt" (since based on the Pathwinder configuration it does not exist).

Auto-generating additional filesystem rules is how Pathwinder deals with this situation. For the example above, Pathwinder will automatically generate two filesystem rules:

- **Parent of origin directory "C:\TopLevel\Sub1\Sub2"**
   - Origin directory = "C:\TopLevel\Sub1"
   - Target directory = (auto-generated unique temporary directory path)
   - Redirection mode = Simple
- **Parent of origin directory "C:\TopLevel\Sub1"**
   - Origin directory = "C:\TopLevel"
   - Target directory = (auto-generated unique temporary directory path)
   - Redirection mode = Simple

The resulting view of the filesystem, as seen by the application, is shown in the diagram below.

![Application view of the filesystem with auto-generated rules for parents of the origin directory.](images/configuration-autogen-parent-of-origin-directory.svg)

If we instead assume that "C:\TopLevel" exists as a file or other non-directory type, then Pathwinder will reject the configuration due to a constraint violation while attempting to create one of the auto-generated rules.

## Dynamic Reference Resolution

Many of the string-valued settings that exist within a Pathwinder configuration file identify full absolute directory paths, particularly those within filesystem rule definitions. However, use cases for Pathwinder are not always amenable to a single static absolute path being used as the origin or target directory for a filesystem rule, and therefore Pathwinder supports dynamic reference resolution as a way of generating these absolute paths automatically and at runtime.

For example, if the goal is to use a subdirectory of the current user's "Documents" folder as the target directory, one option is to hard-code it as "C:\Users\username\Documents" but this only works for one user, and it also only works if the user has not changed their "Documents" folder location from the default. Clearly this is not a scalable solution. Much better would be if Pathwinder can query the system for that information and populate the target directory location automatically.

Another example is specifying an origin directory whose path is relative to the application's executable. This is especially important for configuration files intended to be redistributed, whereby each user may have installed the application to a different location. Pathwinder does require all directories to be full absolute paths, but it can automatically determine those paths to help with situations such as these.

Instead of hard-coding a complete path in a Pathwinder configuration file, it is possible to replace part, or all, of the path with a *dynamic reference*, which Pathwinder will resolve at runtime. A dynamic reference takes the form of a named variable enclosed between two percent symbols. The named variable is additionally namespaced within one of a few supported domains. The general format looks like `%DOMAIN::VARIABLE_NAME%`. The `DOMAIN::` part is optional and, if omitted, is assumed to be a default value referring to an environment variable.

Supported domains are as follows.

- **BUILTIN** contains some variables that Pathwinder internally computes and makes available, as follows.
   - `%BUILTIN::ExecutableCompleteFilename%` returns the complete filename of the running executable, "C:\Directory\MyApp.exe" for example.
   - `%BUILTIN::ExecutableBaseName%` returns just the filename part of the running executable, "MyApp.exe" for example.
   - `%BUILTIN::ExecutableDirectoryName%` returns the directory in which the running executable is located without a trailing backslash, "C:\Directory" for example.
   - `%BUILTIN::PathwinderCompleteFilename%` returns the complete filename of the Pathwinder DLL, "C:\Directory\Pathwinder.HookModule.64.dll" for example.
   - `%BUILTIN::PathwinderBaseName%` returns just the filename part of the Pathwinder DLL, "Pathwinder.HookModule.64.dll" for example.
   - `%BUILTIN::PathwinderDirectoryName%` returns the directory in which the Pathwinder DLL is located without a trailing backslash, "C:\Directory" for example.
   - `%BUILTIN::NetBiosHostname%` returns the NetBIOS hostname of the current machine.
   - `%BUILTIN::DnsHostname%` returns the DNS hostname of the current machine. This does not include the domain part of the DNS name, just the hostname part.
   - `%BUILTIN::DnsDomain%` returns the DNS domain of the current machine. This does not include the hostname, just the domain part.
   - `%BUILTIN::DnsFullyQualified%` returns the fully-qualified DNS name of the current machine, including both hostname and domain name.
- **CONF** contains all of the variables defined in the [variable definitions](#variable-definitions) section of the configuration file.
   - For example, `%CONF::SaveDirectoryPath%` resolves to the value of the "SaveDirectoryPath" defined in the variable definitions section.
- **ENV** contains environment variables.
   - This is the default domain if no domain is explicitly specified. For example, `%ENV::LOCALAPPDATA%` is equivalent to `%LOCALAPPDATA%`.
   - To see which environment variables are typically available, run any terminal application and then execute the command `set`.
- **FOLDERID** contains all of the [known folder identifiers](https://learn.microsoft.com/en-us/windows/win32/shell/knownfolderid#constants) made available by the Windows shell.
   - For example, `%FOLDERID::Desktop%` resolves to the "Desktop" directory for the current user.
   - Note that several of these known folders resolve to locations that typically cannot be accessed for file operations. Pathwinder will accept these locations in dynamic references but likely will not be able to use them for file operations.

Returning to the two motivating examples presented at the beginning of this subsection, it is clearly better to use dynamic references than it is to hard-code a fixed absolute path. Here is how both use cases would be achieved.
- `%FOLDERID::Documents%\MyAppData` can be used to resolve to the subdirectory "MyAppData" of the current user's "Documents" folder.
- `%BUILTIN::ExecutableDirectoryName%\DataDirectory` would resolve to the subdirectory "DataDirectory" of the directory in which the currently-running executable is located.
- `%BUILTIN::ExecutableDirectoryName%\..\DataDirectory` would resolve to the subdirectory "DataDirectory" of the parent of the directory in which the currently-running executable is located.
