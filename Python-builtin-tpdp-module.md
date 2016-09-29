Under Construction

***

The **tpdp** module is a new Temple+ builtin module used for exposing many ToEE data types. You can see the contents by typing in the game console

    import tpdp
    dir(tpdp)

Or, just check out the CPP file:<br>
[python_dispatcher.cpp](https://github.com/GrognardsFromHell/TemplePlus/blob/master/TemplePlus/python/python_dispatcher.cpp)

# Data Types

## BonusList

## AttackPacket

### Members:
* target (PyObjHandle)
* attacker (PyObjHandle)

### Methods:
* get_flags() (gets the D20CAF flags)
* set_flags(flags) (sets the D20CAF flags)
* get_weapon_used() (returns PyObjHandle of the weapon used in this attack)
* is_offhand_attack()

## DamagePacket

### Members:
* bonus_list
* flags
* attack_power (See D20DAP_ flags)
* critical_multiplier (integer; 1 by default, gets increased by various things)

### Methods:
add_dice(dice, damType, damageMesLine)

## SpellEntry

## SpellPacket

## TurnBasedStatus

## D20Action

## D20SpellData

## MetaMagicData

# Event Objects

## EventObjD20Query
Used for d20_query calls.

* return_val - integer return value for the d20_query. 
* data1 - generic piece of data. Can be a C++ pointer to another object.
* data2 - second generic piece of data
* get_spell_packet() - Used for CasterLevelMod events to get a SpellPacket from the data1 field

## EventObjD20Signal
* data1 - generic piece of data. Can be a C++ pointer to another object (such as D20Action).
* data2 - second generic piece of data
* return_val - integer return value. Not really used as a return value, but you can manipulate it nonetheless for communicating with other callbacks.

## EventObjBonusList

## EventObjObjectBonus

## EventObjSavingThrow

## EventObjAttack

## EventObjDamage

## EventObjGetAttackDice
Used for getting the critter's attack dice

## EventObjD20Action
Used for D20 Action Checks/Performance events and obtaining number of attacks (base/bonus/natural)

## EventObjTurnBasedStatus

## EventObjSpellEntry

## EventObjSpellCaster
Used for retrieving spell caster specs. New for Temple+!

## EventObjTooltip
Tooltip event for mouse-overed objects.

## EventObjEffectTooltip
Used creating status effect indicators in the party portrait row and their associated tooltips.

## EventObjObjectEvent
Used for Object Events (triggered by entering/leaveing AoE)

## EventObjModifier

## EventObjDispelCheck
Dispel Check Event

## EventObjImmunityTrigger
Used for triggering the immunity handling query

## EventObjMoveSpeed
Used for getting move speed, and also for model size scaling with Temple+.

## EventObjGetAbilityLoss
Used for Ability Loss status

## EventObjReflexSaveThrow
Used for Reflex Save throws that reduce damage.