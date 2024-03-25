This page describes in detail how filesystem rules work in Pathwinder, both in isolation and in tandem with one another. It is accordingly divided into two main sections, the first covering how individual rules work in isolation, and the second showing how they fit together and interact.

## Individual Rules in Isolation

A single filesystem rule operating alone is powerful in its own right. Depending how it is configured, it can have the effect of presenting an illusionary view of the filesystem that looks like entire directory sub-trees have been introduced or replaced. Just one filesystem rule acting alone is the easiest situation to understand and is a good place to start.

This section is largely example-based. It is divided into subsections roughly ordered by complexity.

### Entire Directory Replacement

Replacing, or introducing, an entire directory is the easiest and most basic way to configure a filesystem rule. Suppose we configure a filesystem rule, as follows.

```ini
[FilesystemRule:EntireDirectoryReplacement]
OriginDirectory = C:\AppDir\DataDir
TargetDirectory = C:\TargetDir

; This line is optional because Simple is the default setting.
RedirectMode = Simple
```

This rule instructs Pathwinder to *replace all files in C:\AppDir\DataDir, the origin directory, with the files in C:\TargetDir, the target directory*. Because the rule contains no file patterns, it applies to *all files in the origin and target directories* and hence any real files that exist in C:\AppDir\DataDir would be hidden.

All three of the images below show possible initial states for the real filesystem contents. In the first case C:\AppDir\DataDir does not exist, in the second case it is empty, and in the third case it contains several files and subdirectories.

![Entire directory replacement example, initial state without DataDir as a real directory](images/mechanics-individual-directoryreplacement-initial-nodatadir.svg)

![Entire directory replacement example, initial state](images/mechanics-individual-directoryreplacement-initial.svg)

![Entire directory replacement example, initial state, with files in DataDir](images/mechanics-individual-directoryreplacement-initial-datadirfull.svg)

When the application is executed it is presented with the illusionary view of the filesystem shown below. The contents of the origin directory have been *completely replaced* with the contents of the target directory or, if the origin directory does not exist as a real filesystem directory, Pathwinder presents an illusionary directory in its place.

![Entire directory replacement example, with the rule active](images/mechanics-individual-directoryreplacement-withrule.svg)

If the application attempts to open "C:\AppDir\DataDir\TextFile.txt" the request will transparently be redirected so that it instead opens "C:\TargetDir\TextFile.txt". On the flipside, if the application knows about the target directory and attempts to open "C:\TargetDir\TextFile.txt" then that is the file it will actually open, without any redirection. This is not a problem, because applications generally only care about the files with which they intend to work, which would typically be located on the origin directory side rather than the target directory side.

The same logic applies if the application attempts to create a new file in C:\AppDir\DataDir. Because of the influence of the filesystem rule, the file creation will be redirected to C:\TargetDir, and once created it will be presented to the application as part of the illusion. Continuing the same example, suppose the application writes some data to the file "C:\AppDir\DataDir\Data.dat". Once that file is created, the image below shows what the application can see. The new file can be accessed on both the origin and target sides, but generally the application will only do so on the origin side.

![Entire directory replacement example, after the new file is created](images/mechanics-individual-directoryreplacement-afterwrite.svg)

### Partial Directory Replacement

Adding one or more file patterns to filesystem rules can restrict their scope so that they act on a subset of the files contained in a directory rather than on an entire directory. File patterns can, but are not required to, use wildcard characters to match multiple filenames. Suppose we configure a filesystem rule, as follows.

```ini
[FilesystemRule:PartialDirectoryReplacement]
OriginDirectory = C:\AppDir\DataDir
TargetDirectory = C:\TargetDir
FilePattern = *.txt

; This line is optional because Simple is the default setting.
RedirectMode = Simple
```

This rule instructs Pathwinder to *replace all \*.txt files in C:\AppDir\DataDir, the origin directory, with all \*.txt files in C:\TargetDir, the target directory*. The file pattern restricts the scope of the rule so that it only operates on files whose names match the "*.txt" pattern.



## Multiple Rules in Combination

Text
