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

The convention is that class-specific actions are based on the class enum, allowing for up to 100 actions per class.

For example: The Assassin class enum is 21, hence all of its action IDs shall be in the range of 2100-2199.