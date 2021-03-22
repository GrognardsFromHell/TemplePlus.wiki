# Templates for tpModifier Spell Conditions
### Script Structure
Usually you import
```
from templeplus.pymod import PythonModifier
from toee import *
import tpdp
from utilities import *
```
To get a feedback in the log and console add:
```
print "Registering sp-Spell Name"
```
Next are the functions
```
def myNewFunction(attachee, args, evt_obj): #arguments should always be the same
    *some code*
    return 0
```

The next part defines when the function should be called. This is done by defining a PythonModifier:
```
spellNameModifier = PythonModifier("sp-Spell Name", 2) # spell_id, duration
```
("sp-Spell Name") is the name of the condition. If you want to call from a different script, usually the Spellxxxx - Spell Name.py you do:
```
spellTarget.obj.condition_add_with_args('sp-Spell Name', spell.id, spell.duration)
``` 
the number behind the name is the number of arguments the modifier takes. If you need more than two you have to increase the number. Please be aware that if you want to read an argument, the first argument is actually not 1 but 0 (args.get_arg(0)).
I personally add the arguments as a comment here, but you can also do this in the beginning of the script (after the import stuff). Something like this is also fine:
```
# Arg0 = spell.id
# Arg 1= duration
```
Just be sure to add it somewhere.

The following lines are the event hooks, defining when the above functions are actually called
```
spellNameModifier.AddHook(Event_Trigger, Event_Key, myNewFunction, ())
```
All triggers and keys can be found [here](https://github.com/GrognardsFromHell/TemplePlus/blob/master/tpdata/templeplus/lib/templeplus/constants.py#L3387)

[Details can be found here](https://github.com/GrognardsFromHell/TemplePlus/wiki/Python-Modifiers)

# Templates for functions and hooks
I will list the function first and afterwards its correspondending hook.
## Close to always used
### Description
Mouseover description:
```
def focusingChantSpellTooltip(attachee, args, evt_obj):
    if args.get_arg(1) == 1:
        evt_obj.append("Focusing Chant ({} round)".format(args.get_arg(1)))
    else:
        evt_obj.append("Focusing Chant ({} rounds)".format(args.get_arg(1)))
    return 0
```
```
focusingChantSpell.AddHook(ET_OnGetTooltip, EK_NONE, focusingChantSpellTooltip, ())
```
Buff Symbol:
```
def focusingChantSpellEffectTooltip(attachee, args, evt_obj):
    if args.get_arg(1) == 1:
        evt_obj.append(tpdp.hash("FOCUSING_CHANT"), -2, " ({} round)".format(args.get_arg(1)))
    else:
        evt_obj.append(tpdp.hash("FOCUSING_CHANT"), -2, " ({} rounds)".format(args.get_arg(1)))
    return 0
```
```
focusingChantSpell.AddHook(ET_OnGetEffectTooltip, EK_NONE, focusingChantSpellEffectTooltip, ())
```
### Spell active
```
def focusingChantSpellHasSpellActive(attachee, args, evt_obj):
    spellPacket = tpdp.SpellPacket(args.get_arg(0))
    if evt_obj.data1 == spellPacket.spell_enum:
        evt_obj.return_val = 1
    return 0
```
```
focusingChantSpell.AddHook(ET_OnD20Query, EK_Q_Critter_Has_Spell_Active, focusingChantSpellHasSpellActive, ())
```
### Spell Killed
```
def focusingChantSpellKilled(attachee, args, evt_obj):
    args.remove_spell()
    args.remove_spell_mod()
    return 0
```
```
focusingChantSpell.AddHook(ET_OnD20Signal, EK_S_Killed, focusingChantSpellKilled, ())
```
### Spell End
```
def focusingChantSpellSpellEnd(attachee, args, evt_obj):
    print "Focusing Chant SpellEnd"
    return 0
```
```
focusingChantSpell.AddHook(ET_OnD20Signal, EK_S_Spell_End, focusingChantSpellSpellEnd, ())
```
### Standard Hooks
```
focusingChantSpell.AddSpellDispelCheckStandard()
focusingChantSpell.AddSpellTeleportPrepareStandard()
focusingChantSpell.AddSpellTeleportReconnectStandard()
focusingChantSpell.AddSpellCountdownStandardHook()
```
## Spell independet functions
### Dismiss
needs to be added
### Concentration
```
def fugueSpellConcentrationBroken(attachee, args, evt_obj):
    spellPacket = tpdp.SpellPacket(args.get_arg(0))
    if spellPacket.spell_enum == 0:
        return 0
    attachee.d20_send_signal(S_Spell_End, args.get_arg(0))
    return 0
```
```
fugueSpell.AddHook(ET_OnD20Signal, EK_S_Concentration_Broken, fugueSpellConcentrationBroken, ())
```
If the spell adds another condition you need to add there as well:
```
fugueCondition.AddHook(ET_OnD20Signal, EK_S_Concentration_Broken, fugueConditionEnd, ())
```
## Key a condition to a worn item
Some spells enchant a specific item but in my experience you want to add the condition to caster and tie simply check if the caster is actually wearing the item and then apply the effect.
I originially thought I simply can add the target to the arguments, but noticed I can't as they are limited to integers.
I found a workaround by adding the item as target to the spell registry:
```
def sonicWeaponSpellChainToWeapon(attachee, args, evt_obj):
    spellPacket = tpdp.SpellPacket(args.get_arg(0))
    mainhandWeapon = attachee.item_worn_at(item_wear_weapon_primary)

    mainhandWeapon.d20_status_init()
    spellPacket.add_target(mainhandWeapon, 0)
    spellPacket.update_registry()
    return 0
```
```
sonicWeaponSpell.AddHook(ET_OnConditionAdd, EK_NONE, sonicWeaponSpellChainToWeapon,())
```
then simply add a check in the function that requires the worn item:
```
if spellPacket.get_target(1) == evt_obj.attack_packet.get_weapon_used():
```
When the spell ends, you have to manually remove the item from the spell registry, **or the spell will not end properly**
```
def sonicWeaponSpellConditionRemove(attachee, args, evt_obj):
    spellPacket = tpdp.SpellPacket(args.get_arg(0))
    removeWeaponFromSpellRegistry = spellPacket.get_target(0)
    spellPacket.remove_target(removeWeaponFromSpellRegistry)
    spellPacket.update_registry()
    args.remove_spell()
    return 0
```
```
sonicWeaponSpell.AddHook(ET_OnConditionRemove, EK_NONE, sonicWeaponSpellConditionRemove, ())
```
Please note, that the target number changes as the original spell target is already removed, which means that our added target has moved up a slot.
I have used this method in a few spells, including an AoE effect that is only turned on, when the item is equipped and it works without troubles. The AoE spell in question would be Chechmate's Light.
## Spell specific functions
### Freeform versus mesfile
My policy is: if I can use an existing mesfile entry, use the mesfile entry, if I would need to create an entry, use freeform if possible. If I use a mesfile entry I always add a comment directly behind it, so I can track it easily in the future, if I can replace it with a freefrom then.
### Help file link
In general, you can link in every string to the help by using the internal help file call:
```
~Focusing Chant~[TAG_SPELLS_FOCUSING_CHANT]
```
The string between the ~~ is the displayed string and the call to the help file is the help file tag in the [] bracets. **Please leave no space between the two parts or the link will fail.**
### BonusList
bonus_list is the most common function you will define. It adds are bonus or penalty.
```
def focusingChantSpellBonus(attachee, args, evt_obj):
    evt_obj.bonus_list.add(1,21,"~Focusing Chant~[TAG_SPELLS_FOCUSING_CHANT] ~Circumstance~[TAG_MODIFIER_CIRCUMSTANCE] Bonus") #Focusing Chant adds a +1 Circumstance Bonus to Attack Rolls, Skill and Ability Checks
    return 0
```
if you want to add it to the damage packet, you need to call if slightly different
```
evt_obj.damage_packet.bonus_list.add(4, 13, "~War Cry~[TAG_SPELLS_WAR_CRY] ~Morale~[TAG_MODIFIER_MORALE] Bonus")
```
The list can be called by a lot of Event Triggers. A few examples:
```
focusingChantSpell.AddHook(ET_OnToHitBonus2, EK_NONE, focusingChantSpellBonus,())
focusingChantSpell.AddHook(ET_OnGetSkillLevel, EK_NONE, focusingChantSpellBonus,())
focusingChantSpell.AddHook(ET_OnGetAbilityCheckModifier, EK_NONE, focusingChantSpellBonus,())
```
```
sirinesGraceSpell.AddHook(ET_OnGetSkillLevel, EK_SKILL_PERFORM, sirinesGraceSpellPerformBonus,())
sirinesGraceSpell.AddHook(ET_OnAbilityScoreLevel, EK_STAT_CHARISMA, sirinesGraceSpellAbilityBonus,())
sirinesGraceSpell.AddHook(ET_OnAbilityScoreLevel, EK_STAT_DEXTERITY, sirinesGraceSpellAbilityBonus,())
```
In the second example, the event will only trigger if the event key is matching. This means the bonus is only added to the Perform Skill and to the Charisma and Dex stats. Also note as the bonus differs, I call two seperate functions.
### Add damage dice
```
def sonicWeaponSpellBonusToDamage(attachee, args, evt_obj):
    spellPacket = tpdp.SpellPacket(args.get_arg(0))
    if spellPacket.get_target(1) == evt_obj.attack_packet.get_weapon_used():
        bonusDice = dice_new('1d6') #Sonic Weapon Bonus Damage
        evt_obj.damage_packet.add_dice(bonusDice, D20DT_SONIC, 3001) #ID3001 added in damage.mes 
    return 0
```
```
sonicWeaponSpell.AddHook(ET_OnDealingDamage, EK_NONE, sonicWeaponSpellBonusToDamage,())
```
### To be continued