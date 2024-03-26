This page describes in detail how filesystem rules work in Pathwinder, both in isolation and in tandem with one another. It is accordingly divided into two main sections, the first covering how individual rules work in isolation, and the second showing how they fit together and interact.

## A Single Rule in Isolation

A single filesystem rule operating alone is powerful in its own right. Depending how it is configured, it can have the effect of presenting an illusionary view of the filesystem that looks like entire directory sub-trees have been introduced or replaced. Just one filesystem rule acting alone is the easiest situation to understand and is a good place to start.

This section is largely example-based. It is divided into subsections roughly ordered by complexity.

### Entire Directory Replacement

Replacing, or introducing, an entire directory is the easiest and most basic way to configure a filesystem rule. Suppose we configure a filesystem rule, as follows.

```ini
[FilesystemRule:EntireDirectoryReplacement]
OriginDirectory = C:\AppDir\DataDir
TargetDirectory = C:\TargetDir
; The line below is optional because Simple is the default setting.
RedirectMode = Simple
```

This rule instructs Pathwinder to *replace all files in C:\AppDir\DataDir, the origin directory, with the files in C:\TargetDir, the target directory*. Because the rule contains no file patterns, it applies to *all files in the origin and target directories* and hence any real files that exist in C:\AppDir\DataDir would be hidden.

There are three valid, possible initial states for the real origin directory in order for the rule above to take effect, and in all three cases the outcome is the same. For now, assume the target directory exists and is not empty.

- Origin directory "C:\AppDir\DataDir" does not exist

    ![Entire directory replacement example, initial state without DataDir as a real directory](images/mechanics-individual-directoryreplacement-initial-nodatadir.svg)

- Origin directory "C:\AppDir\DataDir" exists but is empty

    ![Entire directory replacement example, initial state](images/mechanics-individual-directoryreplacement-initial.svg)

- Origin directory "C:\AppDir\DataDir" exists and is not empty

    ![Entire directory replacement example, initial state, with files in DataDir](images/mechanics-individual-directoryreplacement-initial-datadirfull.svg)

When the application is executed it is presented with the illusionary view of the filesystem shown below. The contents of the origin directory, if any, have been *completely replaced* with the contents of the target directory. Alternatively, if the origin directory does not exist as a real filesystem directory, Pathwinder presents an illusionary directory in its place.

![Entire directory replacement example, with the rule active](images/mechanics-individual-directoryreplacement-withrule.svg)

If the application attempts to open "C:\AppDir\DataDir\TextFile.txt" the request will transparently be redirected so that it instead opens "C:\TargetDir\TextFile.txt". On the flipside, if the application knows about the target directory and attempts to open "C:\TargetDir\TextFile.txt" then that is the file it will actually open, without any redirection. This is not a problem, because applications generally only care about the files with which they intend to work, which would typically be located on the origin directory side rather than the target directory side.

The same logic applies if the application attempts to create a new file in C:\AppDir\DataDir. Because of the influence of the filesystem rule, the file creation will be redirected to C:\TargetDir, and once created it will be presented to the application as part of the illusion. Continuing the same example, suppose the application writes some data to the file "C:\AppDir\DataDir\Data.dat". Once that file is created, the image below shows what the application can see. The new file can be accessed on both the origin and target sides, but generally the application will only do so on the origin side.

![Entire directory replacement example, after the new file is created](images/mechanics-individual-directoryreplacement-afterwrite.svg)

At the start of this example we assumed that the target directory already exists and is not empty. However, that was not a requirement, and Pathwinder would have been able to handle a different situation without issue. If we instead suppose that the target directory does not exist, then:

- When the application first runs, "C:\AppDir\DataDir" appears to be *completely empty*.
    - The filesystem rule tells Pathwinder to replace the entire contents of the origin directory with the contents of the target directory.
    - Since the target directory does not have any contents (either because it is empty or because it does not exist), the origin directory similarly appears not to have any contents.
- When the application later creates the file "C:\AppData\DataDir\Data.dat" the behavior is the same as described earlier in this example. It is really saved into the target directory, and the application can see it as being present in the origin directory.
    - If the target directory does not exist at this point, Pathwinder will create it.

### Partial Directory Replacement

Adding one or more file patterns to filesystem rules can restrict their scope so that they act on a subset of the files contained in a directory rather than on an entire directory. File patterns can, but are not required to, use wildcard characters to match multiple filenames. Suppose we configure a filesystem rule, as follows.

```ini
[FilesystemRule:PartialDirectoryReplacement]
OriginDirectory = C:\AppDir\DataDir
TargetDirectory = C:\TargetDir
FilePattern = *.txt
; The line below is optional because Simple is the default setting.
RedirectMode = Simple
```

This rule instructs Pathwinder to *replace all \*.txt files in C:\AppDir\DataDir, the origin directory, with all \*.txt files in C:\TargetDir, the target directory*. The file pattern restricts the scope of the rule so that it only operates on files whose names match the "*.txt" pattern.

Pathwinder behaves very similarly as in the [previous example](#entire-directory-replacement), but this time it only acts on \*.txt files. Key differences:

- Only \*.txt files present in the target directory are visible in the origin directory.
- Any \*.txt files that exist in the origin directory are hidden.
- Other files that exist in the origin directory, specifically those that do not match the \*.txt pattern, are unaffected. The application accesses them directly from the origin directory without any redirection.

To better understand concretely how Pathwinder will behave in this situation we will go through two examples. First we will simplify the scenario and assume that neither the origin nor the target directories contain any subdirectories. Next we will allow subdirectories to exist and discuss how the presence of subdirectories interacts with file patterns in filesystem rules..

#### Without Subdirectories

Suppose the state of the real filesystem is as shown below. Two files, "1stOrigin.txt" on the origin side and "3rdTarget.txt" on the target side, match the filesystem rule's file pattern and are hence considered in scope for the rule.

![Partial directory replacement example, initial state](images/mechanics-individual-filepattern-nosub-initial.svg)

Based on the behavior described previously, when the application runs Pathwinder will present it with an illusionary filesystem state, as shown in the image below. Note that, on the origin side, "1stOrigin.txt" is hidden and "3rdTarget.txt" is present. This is how Pathwinder replaces all of the \*.txt files in the origin side with the \*.txt files on the target side.

![Partial directory replacement example, with the rule active](images/mechanics-individual-filepattern-nosub-withrule.svg)

Suppose, once again, that the application creates the file "C:\AppDir\DataDir\Data.dat" just as it did before. Because the filename "Data.dat" does not match the file pattern "\*.txt" it is unaffected by the filesystem rule, so the file is really written to the origin directory. The image below shows the state of the filesystem that the application sees afterwards. Note that the new file is only visible on the origin side (it really exists there), not on the target side.

![Partial directory replacement example, with the rule active and after writing Data.dat](images/mechanics-individual-filepattern-nosub-afterwrite1.svg)

Finally, suppose that the application creates the file "C:\AppDir\DataDir\Output.txt". The filename "Output.txt" *does* match the rule's file pattern, and so this file is redirected. The file will actually be created in the target directory and will be visible to the application in the origin directory. The image below shows the state of the filesystem that the application sees afterwards.

![Partial directory replacement example, with the rule active and after writing Output.txt](images/mechanics-individual-filepattern-nosub-afterwrite2.svg)

#### With Subdirectories

Text

## Multiple Rules in Combination

Text
