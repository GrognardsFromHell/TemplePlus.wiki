# Spell Expiry
This section is dedicated to how spells are (or should be) ended. It is an important and yet at the same time frail aspect of the ToEE engine.  
Getting this wrong (and it is easy to get it wrong) can result in:  
* Spell permanency
* Particle effect permanency
* Crashes (perhaps less so in Temple+)
* Unterminated spells
  * → OnBeginRound spell event spam that even slow down the game

Note: This section assumes you are already acquainted with the following:
* Modifiers (a.k.a Conditions) - the internal processes of spell expiry makes heavy use of various D20 Signal Events and such, which are responded to by the various spell conditions.
* [Spell Engine Internals](https://github.com/GrognardsFromHell/TemplePlus/wiki/Spell-Engine-Internals) - Active Spell List, SpellPackets


## Function used
The following is a list of functions commonly used in the process.
### ConditionRemove (0x1004D5F0)
* The basic function for removing the condition.
* Python API: args.condition_remove()
* Note: This will remove the modifier condition for which the handler is spawned from, naturally.  
  To remove a different (other) condition, you will have to invoke an event that the other condition responds to, where its own handler calls ConditionRemove. Usually for spells this is done through the D20 Signal S_Spell_End.


### D20ModsSpellEndHandler (0x100E9680)
* Gates by checking spell ID (arg0) is equal to event object data1.
* Features a bunch of special-case condition removers (e.g. for ‘Sleeping’, ‘TempHp’, ‘Charmed’ etc). 
  These look like fail-safe removers, since the log says ‘forcibly removing X’.
* The only two who actually do anything out of the ordinary are RemoveInsibile and RemoveTimedDisappear.
* At the end calls ConditionRemove.


### D20ModCountdownHandler  (0x100EC9B0)
* When the new remaining duration goes below 0, calls **D20ModCountdownEndHandler**

### D20ModCountdownEndHandler (0x100E98B0)
* Almost identical to D20ModsSpellEndHandler.
* The difference seems to be that it also handles more event types, not 100% sure.

### SpellModCountdownRemove   (0x100DC100)
* Ticks down the duration by the specified amount in evt_obj data1 (can be more than 1 round e.g. when resting)
* When the new duration dips below 0, it normally:  
  * Floats a spell expired message.
  * Invokes Spell_remove_spell (using the same event spec)
  * Invokes Spell_remove_mod afterwards (again, same event spec)
  * Has failsafe for spells that aren’t in the Active Spell List anymore - does Spell_remove_mod for those.



### SpellDismissSignalHandler (0x100DE3F0)
* Gates by spell ID, and also checks that attachee == spell’s caster
* Normally does a loop over target count that does Spell_remove_spell and then Spell_remove_mod.



### Spell_remove_spell 0x100D7620
* The central spell removal function. 
* Includes all the specialized spell removals in a huge switch case, including a default remover.
* Gate keeping:
  * For d20 signal handling:
    Checks Signal type, and matches spell ID (event arg == condition arg(0) ).

    The following events will forego matching spell ID:
    S_Killed, S_Sequence, S_Critter_Killed, S_Spell_Cast, S_Concentration_Broken, S_Action_Recipient, S_TouchAttackAdded, S_Teleport_Prepare, S_Teleport_Reconnect
    I.e. they are catch all spell removers, regardless of spell ID.

  * Likewise for non-d20signal events (does that ever happen?? I think I’ve seen one case at least...)
* Tries to fetch the spell from the spells cast registry. If none is found, returns without doing anything.
  Remember that non-active spells will be pruned on map transfer & game save. Probably causes bugs...
* What it does:
  * Enters a huge switch-case table by spell_enum.
    This is the core of the function, and includes all the special case handling.

  * The default case removal (this will be the case for all new spells basically):

    d20SendSignal( attachee, S_Spell_End, spell_id, 0)
    EndSpellParticlesForTargetObj( attachee )
    SpellSoundPlay( OnEndSpellCast )
    SpellRemoveObjFromTargetList( attachee ) - Note that if this fails, it returns from the function! (i.e. quits the Spell_remove_spell process, though it may be called again)
    SpellEnd( spell_id )

  * Customized spell removals may do the following: (not necessarily in this order)
    d20SendSignal( spell.caster, S_Spell_End, spell_id, 0)
    d20SendSignal( spell.aoe_obj, S_Spell_End, spell_id, 0)
    Iterate target list and end their associated spell PFX, send signal  S_Spell_End, and then remove from spell target list.
    Float some text message
    Play a particular particle effect, such as “Fizzle” or “sp-XXX-END”
    Enlarge/Reduce related changes to obj_f_speed_run etc.
    Special handling for Invisibility (S_Sequence…)
    Special handling for item enchantments (e.g. Magic Weapn / Keen etc)
* Notes:
  The D20 Send Signal S_Spell_End will usually take care of sub-modifiers (e.g. “Invisible”).
  Sometimes it does the D20 Send Signal on the **caster** instead of the **attachee**. I’ve seen this cause a bug at least once, when the spell target is different than the caster (e.g. sp-Invisibility; fixed in Temple+).




### Spell_remove_mod 0x100CBAB0
* This is often called right after Spell_remove_spell. But sometimes also without it.
* Has similar gatekeeping to Spell_remove_spell.
* It has a switch case on the condition's static parameter (data1).
  Normally this just calls ConditionRemove.
* There is one special case (data1 == 2) where it also sends S_Concentration_Broken to the attachee and target list. The condition sp-Concentrating has this.


### AoeSpellRemove 0x100D3430
Todo

### SpellEnd (0x10079980)
* Called from:
  * Spell_remove_spell, as noted above
  * Python spell script via spell.spell_end() where appropriate - usually when the spell doesn't have lingering effects.
* Normally checks that the target list is empty before executing!  
  It has a flag for overriding this however.
* What it does:
  SpellTrigger( spell_id, OnEndSpellCast)
  Removes spell from PySpellList
  Flags spell as inactive in the Active Spell List
* This will usually cause the spell to be removed from the Active Spell List (on map change or save).

### PySPell_Spell_End 0x100BE450
* PySpell method that wraps SpellEnd.  
* Invoked by spell.spell_end( spell.id, [endDespiteTargetlist] )
* Note the 2nd optional argument that, when true, forces spell end despite a non-empty target list. 
  Many added Co8 spells with one-off effects (forget to clear the target list, resulting in unterminated spells that linger on and needlessly spam OnBeginRound events.

### SpellTrigger 0x100C0180
* Executes python spell events, such as OnSpellEffect, OnSpellEnd etc.
* Also triggers san_spell_cast on each target in the Spell’s target list.
* This is done when the event is OnSpellEffect. 
* If any of these returns 0, it will not execute the OnSpellEffect event!
* Updates the spell on the Active Spell List with the modifications made on the python side.

## Auxilliary functions
### SpellPacket methods:
### EndSpellParticlesForTargetObj( objHnd ):
Searches for objHnd in target list, and if found, removes the associated particle system associated (if valid ID is also found).
I suspect particle permanency issues may arise if this falters, e.g. if the target list is messed with.
### SpellRemoveObjFromTargetList (objHnd):
Searches objHnd in spell target list. If found, removes it, and also updates the spells cast registry with this change.

