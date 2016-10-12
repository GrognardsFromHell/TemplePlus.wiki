## User file overrides
To override Temple+ files with your own modified files, use the overrides\ folder in your main ToEE folder.

The folder is equivalent to the data\ folder in terms of path.
<br>For instance, a file originally found in `data\scr\` should be replaced via a file in

    <ToEE Folder>\overrides\scr\<filename>

Similarly, if you want to replace a file from inside tpgamefiles.dat, such as the files in `scr\tpModifiers` or `rules\char_class`, you should create the following structure:

    <ToEE Folder>\overrides\scr\tpModifiers\<filename>
    <ToEE Folder>\overrides\rules\char_class\<filename>



## Python-level modding
Temple+ exposes many previously hardcoded systems to the Python script layer.

The relevant sections for the Python-level modder are:<br>
* [Python Class Definitions](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Class-Definitions) (TBD)
* [Python Modifiers](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Modifiers)
* [Python Feats](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Feats)
* [Python Actions](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Actions) (TBD)