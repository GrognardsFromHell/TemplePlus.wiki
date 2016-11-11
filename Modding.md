# Introduction

This section describes new modding avenues enabled by Temple+. It is intended for the scripter-level modder.

You should also be familiar with the "standard" modding if you aren't already. There is a wealth of knowledge at the Circle of Eight forum on this:
[Co8 ToEE toolset documentation](http://www.co8.org/community/index.php?forums/toee-toolset-project-documentation.46/), [Ted's Modding Tutorials](http://www.co8.org/community/index.php?threads/modding-tutorials-by-shiningted.3452/), [Co8 General Modding](http://www.co8.org/community/index.php?forums/general-modification.14/).

You may also refer to the [Scripting API](https://github.com/GrognardsFromHell/DllDocumentation/wiki/Scripting-API) page for reference on common python commands and such.

# Files

The data files used by Temple+ are located in the Temple+ installation folder: 

    C:\Users\<YOUR WINDOWS USERNAME>\AppData\Local\TemplePlus\<app-1.x.xx>\tpdata\

Many files are also packed into .dat files. Notably, **tpgamefiles.dat** and **co8fixes.dat**.

## DAT Files
You can use [this utility](https://ci.appveyor.com/api/buildjobs/hnx77ftua50pw82l/artifacts/TioTools.zip) to pack/unpack DAT files.  
**Note:** you need to have **tio.dll** and **zlib-1.2.1** in the same folder. You can find them in your ToEE installation.

## File Search Path

All file names and folders are defined relative to the main ToEE folder, denoted `<ToEE Folder>` from here on.

The search path is as follows (from lowest precedence to highest):

1. *.dat files found in the main ToEE folder (ToEE1.dat, ToEE2.dat etc.)
1. data\ folder contents
1. tpgamefiles.dat
1. co8fixes.dat (or other module-specific files if applicable, e.g. kotbfixes.dat)
1. overrides\ folder contents

**Remark about the `data\` folder:**  
It's very important to emphasize that it is **the contents** of the `data\` folder that are added to the search path, and **NOT the folder itself**.  
This may be confusing if you are used to changing files inside that folder so let's make that clear - ToEE just loads everything inside that folder, and refers to it internally sans the `data\`. As an example, it is meaningless to refer to `data\rules\protos.tab` - the actual file reference is `rules\protos.tab`.  
Similarly, when packing files to a DAT file, you should also observe this rule!


## User file overrides
To override Temple+ files with your own modified files, use the overrides\ folder in your main ToEE folder. 

As noted above, it has the highest precedence over all other search paths. 

In terms of file structure you can use it as though it were the data\ folder.

For instance, a file originally found in `data\scr\` should be replaced via a file in

    <ToEE Folder>\overrides\scr\<filename>

Similarly, if you want to replace a file from inside tpgamefiles.dat, such as the files in `scr\tpModifiers` or `rules\char_class`, you should create the following structure:

    <ToEE Folder>\overrides\scr\tpModifiers\<filename>
    <ToEE Folder>\overrides\rules\char_class\<filename>


## Extender Files

ToEE concentrates many definitions in central files (such as protos.tab), which makes adding together contributions from multiple authors difficult.

Temple+ improves the situation somewhat by allowing users to extend several pre-existing files with additive Extender Files.

Original File | Extender Folder | File format
--- | --- | ---
rules\protos.tab | rules\protos\ | *.tab
mes\description.mes | mes\description\ | *.mes
mes\long_description.mes | mes\long_descr\ | *.mes
mes\help.tab | mes\help\ | *.tab
rules\partsys*.tab | rules\partsys\ | *.tab
mes\spell.mes | mes\\**spells**\ | *.mes
rules\spell_enums.mes | rules\spell_enums\ | *.mes

The extender files should mirror the structure of the original file, but should contain just the entries you want to add (rather than the whole file with additions).

You can also use it for overriding specific entries, since it will take precedence over the original files in case of conflicts. For that same reason however, you should publicly stake claim to IDs you want to use, e.g. protos.tab IDs.

Example: Suppose you want to add a few entries to `protos.tab`. 

You can now add a custom-made .tab file inside rules\protos\, e.g. `usermade_protos.tab`, and it will load up that file alongside protos.tab.  
You should not replicate the entire protos.tab of course, since that defeats the whole purpose of the extenders.



# Python-level modding
Temple+ exposes many previously hardcoded systems to the Python script layer.

The relevant sections for the Python-level modder are:<br>
* [Python Class Definitions](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Class-Definitions) (TBD)
* [Python Modifiers](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Modifiers)
* [Python Feats](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Feats)
* [Python Actions](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Actions)
* [New Indicators](https://github.com/GrognardsFromHell/TemplePlus/wiki/New-Indicators)