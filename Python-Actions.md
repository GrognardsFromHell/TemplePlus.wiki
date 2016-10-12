#Introduction

Temple+ enables creating new action definitions. 

This allows extending the [Action Sequence](https://github.com/GrognardsFromHell/DllDocumentation/wiki/Action-Sequences) system of ToEE. Please review this topic as the basic concepts and inner workings of Actions are explained there.

# Files

To create a new action definition, create a file entry in 

`rules\d20_actions\`

The filename must be of the form

`actionNNNN_*.py`

Where NNNN is the action ID.

For example: `action02100_assn_study_target.py`

# Action IDs

Action IDs are actually sub-IDs of a new action type, D20A_PYTHON_ACTION. They'll be used to look up the relevant file/entry from the d20_actions folder above.

When creating [Python Modifier](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Modifiers) callbacks that handle Actions (such as ET_OnD20PythonActionPerform), you need to use the action ID as the Event Key. 

For example:

    deathAttackStudyEnum = 2100
    death_attack_feat.AddHook(ET_OnD20PythonActionPerform, deathAttackStudyEnum, OnStudyTargetPerform, ())

Much like Class enums, action IDs have to be coordinated in advance. If you wish to create a new action for your mod, please inquire as to which range is available for use and we'll reserve it for you.



## Class-specific Action IDs
The convention for class-specific actions is to base them on the class enum, allowing for up to 100 actions per class.

For example: The Assassin class enum is 21, hence all of its action IDs shall be in the range of 2100-2199.

## Psi Actions
The range of 200-299 is reserved for generic Psi actions (such as Psionic Focus).