## Intro
Temple+ allows definition of new character classes using python scripts.

Defining a character class will also generally make use of the other systems mentioned here:
* [Python Actions](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Actions)
* [Python Modifiers](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Modifiers)
* [New Feats](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Feats)

## Files
The basic class specifications should be placed in  

    rules\char_class\classXXX_*.py

Where XXX is the Class enumeration (enum).  

You may find the Temple+ class specs inside tpgamefiles.dat.



### Class Enums
Class enums must be between the range of 007 and 127. 

**Reserved Enums**

* 007 thru 017 are the core Base classes (stat_level_barbarian through stat_level_wizard in terms of the Python constants).
* 018 thru 032 are the core Prestige classes .
* 033 thru 069 are reserved for several classes from supplemental materials requested by fans.  
There are vacant slots in this range however.
* 058 thru 070 are reserved for the Psionic classes.
* 071 thru 081 are reserved for the Tome of Battle classes.
* 082 thru 111 are reserved for Pathfinder classes. (some of these may be freed up and converted to kits, however)

For reservation requests, please inquire [here](http://www.rpgcodex.net/forums/index.php?threads/prestige-classes-for-toee.110502/).

