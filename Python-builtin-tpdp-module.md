The **tpdp** module is a new Temple+ builtin module used for exposing many ToEE data types. You can see the contents by typing in the game console

    import tpdp
    dir(tpdp)

Or, just check out the CPP file:<br>
[python_dispatcher.cpp](https://github.com/GrognardsFromHell/TemplePlus/blob/master/TemplePlus/python/python_dispatcher.cpp)

# Data Types

## BonusList

## AttackPacket

## DamagePacket

## SpellEntry

## SpellPacket

## TurnBasedStatus

## D20Action

## D20SpellData

## MetaMagicData

# Event Objects

## EventObjD20Query

## EventObjD20Signal

## EventObjBonusList

## EventObjObjectBonus

## EventObjSavingThrow

## EventObjAttack

## EventObjDamage

## EventObjGetAttackDice
Used for getting the critter's attack dice

## EventObjD20Action

## EventObjTurnBasedStatus

## EventObjSpellEntry

## EventObjSpellCaster
Used for retrieving spell caster specs. New for Temple+!

## EventObjTooltip

## EventObjEffectTooltip
Used creating status effect indicators in the party portrait row and their associated tooltips.

## EventObjObjectEvent
Used for Object Events (triggered by entering/leaveing AoE)

## EventObjModifier

## EventObjDispelCheck

## EventObjImmunityTrigger
Used for triggering the immunity handling query

## EventObjMoveSpeed

## EventObjGetAbilityLoss
Used for Ability Loss status

## EventObjReflexSaveThrow
Used for Reflex Save throws that reduce damage.