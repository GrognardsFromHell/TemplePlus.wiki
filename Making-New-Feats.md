Making a new feat has two parts:<br>
bd

## 1. Create a formatted .txt entry under rules\feats
The format is

    name: <feat name>
    flags: <flags>
    prereqs: <code> <value> <code> <value> ... <code> <value>
    description: <description; must be one line; use vertical tab character if you need line breaks ( 0xB in hex, see the help.tab file for example) >
    prereq descr: <short prerequisitive description>

The **feat name** will be used as an ID for the feat as well.

The **flags** field is a number representing a bitfield. The full list of flags can be found [here](https://github.com/GrognardsFromHell/TemplePlus/blob/master/TemplePlus/feat.h#L9).

You have to choose the relevant flag values, OR them, and input the resultant number in decimal. 
The ones relevant for common usage are:<br>
* FPF_CLASS_AUTMATIC - causes the feat to be hidden from normal feat selection
* FPF_CAN_GAIN_MULTIPLE_TIMES - like it says
* FPF_RACE_AUTOMATIC - in the future, if/when new races are added ;)

Example: <br>
Let's say we want the flags <br>
`FPF_CAN_GAIN_MULTIPLE_TIMES, FPF_RACE_AUTOMATIC and FPF_MULTI_SELECT_ITEM`
The hex number is then <br>
`0x1 | 0x8 | 0x100 = 0x109 = 265`