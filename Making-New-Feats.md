Making a new feat has two parts:<br>
bd

## 1. Create a formatted .txt entry under rules\feats
The format is

    name: <feat name>
    flags: <flags>
    prereqs: <code> <value> <code> <value> ... <code> <value>
    description: <description; must be one line; use vertical tab character if you need line breaks ( 0xB in hex, see the help.tab file for example) >
    prereq descr: <short prerequisitive description>

The feat name will be used as an ID for the feat as well.

The flags field is a number representing a bitfield. The full list of flags can be found [here](https://github.com/GrognardsFromHell/TemplePlus/blob/master/TemplePlus/feat.h#L9)
[spoiler]
[code]
    FPF_CAN_GAIN_MULTIPLE_TIMES = 0x1,
    FPF_DISABLED = 0x2,
    FPF_RACE_AUTOMATIC = 0x4,
    FPF_CLASS_AUTMATIC = 0x8 ,
    FPF_FIGHTER_BONUS = 0x10,
    FPF_MONK_BONUS_1st = 0x20,
    FPF_MONK_BONUS_2nd = 0x40,
    FPF_MONK_BONUS_6th = 0x80,
    FPF_MULTI_SELECT_ITEM = 0x100,
    FPF_EXOTIC_WEAP_ITEM = 0x300,
    FPF_IMPR_CRIT_ITEM = 0x500,
    FPF_MARTIAL_WEAP_ITEM = 0x900,
    FPF_SKILL_FOCUS_ITEM = 0x1100,
    FPF_WEAP_FINESSE_ITEM = 0x2100,
    FPF_WEAP_FOCUS_ITEM = 0x4100,
    FPF_WEAP_SPEC_ITEM = 0x8100,
    FPF_GREATER_WEAP_FOCUS_ITEM = 0x10100,
    FPF_WIZARD_BONUS = 0x20000,
    FPF_ROGUE_BONUS = 0x40000, // rogue bonus at 10th level

    FPF_MULTI_MASTER = 0x80000, // head of multiselect class of feats (NEW)
    FPF_GREAT_WEAP_SPEC_ITEM = 0x100100, // NEW   [/code]
[/spoiler]
You have to choose the relevant flag values, OR them, and input the resultant number in decimal. I think most of these aren't really relevant under the new class spec system except for:
* FPF_CLASS_AUTMATIC - causes the feat to be hidden from normal feat selection
* FPF_CAN_GAIN_MULTIPLE_TIMES - like it says
* FPF_RACE_AUTOMATIC - in the future, if/when new races are added ;)