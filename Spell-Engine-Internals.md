* Spell Engine Internals

## Relevant classes
There are three main data classes used to represent spells:  
* PySpell  
* SpellPacket
* SpellEntry

### PySpell
This is the object that is passed to the vanilla ToEE Python API for spell scripts (spellXXX.py).

### SpellPacket
The spell data class itself is a struct called SpellPacket (in Python: tpdp.SpellPacket)

## The Active Spell List (ASL)
ToEE uses a central database for all active spells, which we'll call the Active Spell List.  
There is also a separate database for PySpells, which the engine generally takes care of updating to match the data in the ASL.  
(TODO: exceptions to this?)

### Spell Pruning
Spells are pruned (unceremoniously removed) from the ASL when the engine does "cleanup". This occurs when changing maps, and when saving the game.  
Under what conditions are spells pruned?  
* The spell is no longer marked active. (see Spell Expiry section for how this happens)
* The spell's caster object handle is null   
This will happen when the caster is not available on the current map, for any reason.
* The spell has a target list count > 0 but the first target obj handle is null.  
This indicates that the target list is no longer valid. Usually target lists should be empty unless the spell has lingering effects.  
Come to think of it, this alone might cause spell permanency in some situations, e.g. when AoE spells affect NPCs that are destroyed, such as summons. **TODO** check this...