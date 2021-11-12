Python race API is meant for PC races.


## Enums
The compound race enum packs race and subrace bitwise as race | (subrace <<5).  
This means the max number of races is 32.  
Retrieve these via stat_level_get(stat_race) and stat_level_get(stat_subrace).  

## Python file
See examples here:  
https://github.com/GrognardsFromHell/TemplePlus/tree/master/tpdatasrc/tpgamefiles/rules/races  


## Protos entry
You need to add a protos entry.  
Make sure the race field matches the race name. Do NOT rely on the vanilla toee race enums.