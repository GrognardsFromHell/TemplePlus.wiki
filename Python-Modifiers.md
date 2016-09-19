Python Modifiers are python objects used to expose ToEE's [Dispatcher System](https://github.com/GrognardsFromHell/DllDocumentation/wiki/Dispatcher-System) and to create new **Modifiers** (a.k.a Conditions). Please review this topic since the concepts are identical.

The Python Modifiers are located in scr\tpModifiers inside tpgamefiles.dat.

To add a callback hook to a Python Modifier, use the `.AddHook` class method. Example usage:

    tripBite = PythonModifier("Tripping Bite", 0)
    tripBite.AddHook(ET_OnDealingDamage2, EK_NONE, OnDamage2, ())

For now you should just extract it and learn by example :) Starts with pymod_example.py, and check out the Modifier definitions for the various Classes.


## Extending Existing Modifiers
You can also extending existing modifiers, such as the vanilla Classes. The relevant class method is `.ExtendExisting("<name>")`. For example:

    classSpecExtender = PythonModifier()
    classSpecExtender.ExtendExisting("Cleric")
    classSpecExtender.AddHook(...)

This should be done with care however, since sometimes ToEE references its hardcoded modifiers by address, which can cause a conflict with the above method. Consult the Temple+ crew if in doubt :)

***

Event Type and Event Key enums:<br>
See [constants.py](https://github.com/GrognardsFromHell/TemplePlus/blob/master/tpdata/templeplus/lib/templeplus/constants.py)

Relevant C file:<br>
[python_dispatcher.cpp](https://github.com/GrognardsFromHell/TemplePlus/blob/master/TemplePlus/python/python_dispatcher.cpp)