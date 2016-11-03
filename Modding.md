# Introduction

This section describes new modding avenues enabled by Temple+.

You should also be familiar with the "standard" modding if you aren't already. There is a wealth of knowledge at the Circle of Eight forum on this. 

You may also refer to the [Scripting API](https://github.com/GrognardsFromHell/DllDocumentation/wiki/Scripting-API) page for reference on common python commands and such.

# Files

The data files used by Temple+ are located in the Temple+ installation folder: 

    C:\Users\<YOUR WINDOWS USERNAME>\AppData\Local\TemplePlus\<app-1.x.xx>\tpdata\

Many files are also packed into .dat files, mainly tpgamefiles.dat and co8fixes.dat.

You can use [this utility](https://ci.appveyor.com/api/buildjobs/hnx77ftua50pw82l/artifacts/TioTools.zip) to pack/unpack the files. Note that you need to have **tio.dll** (from your ToEE installation) in the same folder.

## User file overrides
To override Temple+ files with your own modified files, use the overrides\ folder in your main ToEE folder.

The folder is equivalent to the `data\` folder in terms of path.

For instance, a file originally found in `data\scr\` should be replaced via a file in

    <ToEE Folder>\overrides\scr\<filename>

Similarly, if you want to replace a file from inside tpgamefiles.dat, such as the files in `scr\tpModifiers` or `rules\char_class`, you should create the following structure:

    <ToEE Folder>\overrides\scr\tpModifiers\<filename>
    <ToEE Folder>\overrides\rules\char_class\<filename>

## File precedence
The order of precedence is generally as follows (from lowest precedence to highest):

1. *.dat files found in the main ToEE folder (ToEE1.dat, ToEE2.dat etc.)
1. data\ folder
1. tpgamefiles.dat
1. co8fixes.dat (or other module-specific files if applicable, e.g. kotbfixes.dat)
1. overrides\ folder


## Extender Files

Normal ToEE concentrates many definitions in a single file, which makes adding together contributions from multiple authors difficult.

Temple+ improves the situation somewhat by allowing users to extend several pre-existing files with additive files.

File | Extender Folder | File format
--- | --- | ---
rules\protos.tab | rules\protos\ | *.tab
mes\description.mes | mes\description\ | *.mes
mes\long_description.mes | mes|long_descr | *.mes
rules\partsys*.tab | rules\partsys\ | *.tab

Example: Suppose you want to add an entry to `protos.tab`. You can now add a custom-made .tab file inside rules\protos, and it will load up that file alongside protos.tab. In fact it will also take precedence over protos.tab entries in case of conflicts, so you can use it to override existing entries (e.g. if you need to fix something, change AI type etc.).

In this example you could put a file containing a single line:

    data\rules\protos\usermade_protos.tab

There are other files that can be added to this way. The list includes:





# Python-level modding
Temple+ exposes many previously hardcoded systems to the Python script layer.

The relevant sections for the Python-level modder are:<br>
* [Python Class Definitions](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Class-Definitions) (TBD)
* [Python Modifiers](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Modifiers)
* [Python Feats](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Feats)
* [Python Actions](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Actions)
* [New Indicators](https://github.com/GrognardsFromHell/TemplePlus/wiki/New-Indicators)