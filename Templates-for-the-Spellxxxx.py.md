# Templates to use in spells
 ## In the `Spellxxxx - SpellName.py`:
## Script structure:
In the normal spell script you typically only need to import:
```
from toee import * 
```
The spell is broken down into several steps:
```
def OnBeginSpellCast(spell):
    print "Righteous Fury OnBeginSpellCast"
    print "spell.target_list=", spell.target_list
    print "spell.caster=", spell.caster, " caster.level= ", spell.caster_level
```
Except for projectile spells, this is where the magic happens:
```
def OnSpellEffect(spell):
    print "Righteous Fury OnSpellEffect"
```
On Begin round is usually empty:
```
def OnBeginRound(spell):
    print "Righteous Fury OnBeginRound"
```
The next two only exist, when the spell is a projectile spell:
```
def OnBeginProjectile(spell, projectile, index_of_target):
    print "Ray of Light OnBeginProjectile"
```
Here happens the magic for protectile spells:
```
def OnEndProjectile( spell, projectile, index_of_target ):
    print "Ray of Light OnEndProjectile"
```
And the last one is usually empty again:
```
def OnEndSpellCast(spell):
    print "Righteous Fury OnEndSpellCast"
```
## OnSpellEffect/OnEndProjectile components:
### Target
a spell has either one target:
```
spellTarget = spell.target_list[0]
```
or a list of targets, you need to loop through them:
```
for spellTarget in spell.target_list:
```
### Remove target(s)
If you do **not add a condition** the spell will end and **you have to remove the target(s)** from the target_list
Single target:
```
spell.target_list.remove_target(spellTarget.obj)
```
Multiple targets:
```
targetsToRemove = [] #before the loop; create an empty list
targetsToRemove.append(spellTarget.obj) #in the loop, append the target to the targetsToRemove list
spell.target_list.remove_list(targetsToRemove) #after the loop; remove the targets
```

### End the spell
**Always** add this line for safety reasons, even if the spell should not end
```
spell.spell_end(spell.id)
```
### Spell duration
```
spell.duration = 0
```
Values I used so far:
> `0 (instantanious or swift round action)`
> `1 * spell.caster_level (1 round/caster_level)`
> `10 * spell.caster_level (1 minute/caster_level)`
> `100 * spell.caster_level (10 minute/caster_level)`
> `600 * spell.caster_level (1 hour/caster_level)`
> `14400 (1 day)`

### Game Particles
You can add game particles to the spell. If the particles are not permanent you can simply do:
```
game.particles('Fizzle', spellTarget.obj)
```
If the effect is permanent, you have to add it to the spell registry or the effect will stick after the spell is expired:
```
spellTarget.partsys_id = game.particles('sp-Expeditious Retreat', spellTarget.obj)
```
### Deal Damage
Define the damage:
```
# define the dice used for the damage
spellDamageDice = dice_new('1d8')
# define the number of dice rolled, ususally they are capped at aspecific caster_level; use min(a, b) to set the cap
spellDamageDice.number = min(spell.caster_level, 5)
# define the bonus to the dice roll; can also be capped using min(a, b); typically used in heal spells
spellDamageDice.bonus = min(spell.caster_level, 5)
```
for reflex save damage spells you can directly include the damage in the save:
```
if spellTarget.obj.reflex_save_and_damage(spell.caster, spell.dc, D20_Save_Reduction_Half, D20STD_F_NONE, spellDamageDice, D20DT_SONIC, D20DAP_UNSPECIFIED, D20A_CAST_SPELL, spell.id):
    spellTarget.obj.float_mesfile_line('mes\\spell.mes', 30001)
else:
    spellTarget.obj.float_mesfile_line('mes\\spell.mes', 30002)
```
  for other damage spells (typically sonic or untyped) you have to use the normal save:
 ```
 #Saving throw:
 if spellTarget.obj.saving_throw_spell(spell.dc, D20_Save_Fortitude, D20STD_F_NONE, spell.caster, spell.id): #success
     #this float uses the spell.mes ID 30001 (Saving throw successful!)
    spellTarget.obj.float_mesfile_line('mes\\spell.mes', 30001)
     #deal half damage
    spellTarget.obj.spell_damage_with_reduction(spell.caster, D20DT_SONIC, spellDamageDice, D20DAP_UNSPECIFIED, DAMAGE_REDUCTION_HALF, D20A_CAST_SPELL, spell.id)
else: #failure
    #this float uses the spell.mes ID 30002 (Saving throw failed!)
    spellTarget.obj.float_mesfile_line('mes\\spell.mes', 30002) 
    # full damage
    spellTarget.obj.spell_damage(spell.caster, D20DT_SONIC, spellDamageDice, D20DAP_UNSPECIFIED, D20A_CAST_SPELL, spell.id)` 
```  
  the damage descriptor is pulled from the rules\[xxxx - spell_name].txt file
### Heal
All heal spells have both lines included
```
spellTarget.obj.spell_heal(spell.caster, spellDamageDice, D20A_CAST_SPELL, spell.id)
spellTarget.obj.healsubdual(spell.caster, spellDamageDice, D20A_CAST_SPELL, spell.id)
```
### Add a self created condition (tpModifier script)
Most of the time you simply add a condition with its two standard arguements (spellID and spellDuration)
```
spellTarget.obj.condition_add_with_args('sp-Blessing of Bahamut', spell.id, spell.duration)
```
If more arguements are needed, simply add them to the end though you may need change something in the tpModifer script as well then (I will mention it there too):
```
spellTarget.obj.condition_add_with_args('sp-Righteous Fury', spell.id, spell.duration, tempHitPoints)
```
There is a limit to how many you can add, but I have not discovered a spell that would run into that limit.

### Add an existing non spell condition
```
spellTarget.obj.condition_add('Prone')
```
[ToEE Condition List](https://github.com/GrognardsFromHell/DllDocumentation/wiki/Conditions-(List))
[ToEE Condition List Part 2](https://github.com/GrognardsFromHell/DllDocumentation/wiki/Conditions-(List)-page-2-M-Z)
### Add an existing spell condition.
I still don't know how to do this actually without producing permanency spell effects. If you simply do:
```
spellTarget.obj.condition_add_with_args('sp-Deafness', spell.id, spell.duration)
```
The spell does not expire properly, because when the spell ends it tries to find itself in the in the spell registry but does not find itself there as it can't find itself with the combination of the spell ID and its spell_enum (which is of course different to the original spell cast) and will not expire, leaving the condition on the target forever.
[Details are found here](https://github.com/GrognardsFromHell/TemplePlus/wiki/Spell-Expiry)
I already tried a few things to address this problem, but have not found a working solution yet.
### Projectiles
In OnBeginProjectile:
```
projectile.obj_set_int(obj_f_projectile_part_sys_id, game.particles('sp-Ray of Frost', projectile))
```
And then in the OnEndProjectile:
```
game.particles_end(projectile.obj_get_int(obj_f_projectile_part_sys_id))
```
### Other useful commands
Freetext float (remove the ", tf_red" if float should be white):
```
spellTarget.float_text_line("Not same faith", tf_red)
```
Create a freeform history entry:
```
game.create_history_freeform("{} is ~blinded~[TAG_BLINDED]\n\n".format(spellTarget.obj.description))
```
Do a dice roll manually:
```
blindnessDurationDice = dice_new('1d4')
blindnessDuration = blindnessDurationDice.roll()
``` 
### Weapon Focus(Ray) fix
Shiningted wrote a fix for ray spells, I have included it in my ray spells as well (please correct me, if they are not needed anymore). I just made it more readable. Please note that **not every projectile spell is a ray spell**.
Before the spell effect in OnEndProjectile add:
```
####################################################
#     Using Shiningteds Weapon Focus(Ray) Fix      #
####################################################
if spell.caster.has_feat(feat_weapon_focus_ray):
    casterHasWfRay = True
else:
    casterHasWfRay = False

if casterHasWfRay:
    if spell.caster.has_feat(feat_greater_weapon_focus_ray):
        casterHasGreaterWfRay = True
    else:
        casterHasGreaterWfRay = False

if casterHasWfRay:
    savedOriginalDexterityValue = spell.caster.stat_base_get(stat_dexterity)
    if casterHasGreaterWfRay:
        applyBonusToDexterity = savedOriginalDexterityValue + 4
    else:
        applyBonusToDexterity = savedOriginalDexterityValue + 2
    spell.caster.stat_base_set(stat_dexterity, applyBonusToDexterity)
####################################################
```
After the spell effect in OnEndProjectile add:
```
####################################################
#     Using Shiningteds Weapon Focus(Ray) Fix      #
####################################################
if casterHasWfRay:
    spell.caster.stat_base_set(stat_dexterity, savedOriginalDexterityValue)
####################################################
```
## Examples
### Add a conditional condition
```
def OnSpellEffect(spell):
    print "Angelskin OnSpellEffect"
    
    spell.duration = 1 * spell.caster_level # 1 round/level
    spellTarget = spell.target_list[0]
    spellTargetAlignment = spellTarget.obj.stat_level_get(stat_alignment)
    
    if spellTargetAlignment == ALIGNMENT_LAWFUL_GOOD: #Angelskin works only on LG targets
        spellTarget.obj.condition_add_with_args('sp-Angelskin', spell.id, spell.duration)
        spell.target_list.partsys_id = game.particles('sp-Heroism', spellTarget)
    else:
        spellTarget.obj.float_text_line("Wrong Alignment", tf_red)
        game.particles('Fizzle', spellTarget)
        spell.target_list.remove_target(spellTarget)
        
    spell.spell_end(spell.id)
```
### Deal subdual damage to an intelligent evil target:
```
def OnSpellEffect(spell):
    print "Awaken Sin OnSpellEffect"

    spellTarget = spell.target_list[0]
    spell.duration = 0
    spellDamageDice = dice_new('1d6')
    spellDamageDice.number = min(spell.caster_level, 10) #capped at CL 10
    neededAlignment = [ALIGNMENT_EVIL, ALIGNMENT_NEUTRAL_EVIL, ALIGNMENT_LAWFUL_EVIL, ALIGNMENT_CHAOTIC_EVIL]

    if spellTarget.obj.stat_level_get(stat_intelligence) >= 3: #Target needs an intelligence score of 3+
        intelligentEnough = True
    else:
        intelligentEnough = False
    
    if spellTarget.obj.stat_level_get(stat_alignment) in neededAlignment: #Target needs to be evil
        hasNeededAlignment = True
    else:
        hasNeededAlignment = False

    if intelligentEnough and hasNeededAlignment:
        #Saving Throw to negate; Awaken Sin is not a touch attack spell
        if spellTarget.obj.saving_throw_spell(spell.dc, D20_Save_Will, D20STD_F_NONE, spell.caster, spell.id): #success
            spellTarget.obj.float_mesfile_line('mes\\spell.mes', 30001)
            game.particles('Fizzle', spellTarget.obj)
        else:
            spellTarget.obj.float_mesfile_line('mes\\spell.mes', 30002)
            spellTarget.obj.spell_damage(spell.caster, D20DT_SUBDUAL, spellDamageDice, D20DAP_UNSPECIFIED, D20A_CAST_SPELL, spell.id)
            spellTarget.obj.float_text_line("Stunned", tf_red)
            spellTarget.obj.condition_add_with_args('Stunned', 1, 0)
            if spellTarget.obj.is_unconscious(): #if unconscious after damage from awaken sin, additional wisdom damage
                wisdomDamageDice = dice_new('1d6')
                wisdomDamageDice.number = 1
                wisdomDamage = wisdomDamageDice.roll()
                spellTarget.obj.condition_add_with_args('Temp_Ability_Loss', stat_wisdom, wisdomDamage)
    else:
        spellTarget.obj.float_text_line("Immune", tf_red)
        game.particles('Fizzle', spellTarget.obj)

    spell.target_list.remove_target(spellTarget.obj)
    spell.spell_end(spell.id)
```
### Add a negative condition to multiple targets on a failed save:
```
def OnSpellEffect(spell):
    print "Loves Lament OnSpellEffect"
    
    targetsToRemove = []
    spell.duration = 0

    wisdomDamageDice = dice_new('1d6')
    spellDurationDice = dice_new('1d4')

    game.particles('sp-Sound Burst', spell.caster)

    for spellTarget in spell.target_list:
        #Save to negate spell
        if spellTarget.obj.saving_throw_spell(spell.dc, D20_Save_Fortitude, D20STD_F_NONE, spell.caster, spell.id): #success
            spellTarget.obj.float_mesfile_line('mes\\spell.mes', 30001)
            game.particles('Fizzle', spellTarget.obj)
            targetsToRemove.append(spellTarget.obj)
        else:
            spellTarget.obj.float_mesfile_line('mes\\spell.mes', 30002)
            wisdomDamage = wisdomDamageDice.roll()
            spellDuration = spellDurationDice.roll()
            spellTarget.obj.condition_add_with_args('sp-Loves Lament', spell.id, spellDuration, wisdomDamage)
            spellTarget.obj.condition_add('Nauseated Condition', spellDuration)

    spell.target_list.remove_list(targetsToRemove)
    spell.spell_end(spell.id)
```
### Conditional Instant Kill:
```
def OnSpellEffect(spell):
    print "Heart Ripper OnSpellEffect"
    
    spell.duration = 0
    spellTarget = spell.target_list[0]

    #game.particles('sp-Sound Burst', spell.caster)

    spellTargetRacialImmunity = False
    immunityList = [mc_type_construct, mc_type_elemental, mc_type_plant, mc_type_ooze, mc_type_undead]

    for spellTargetType in immunityList:
        if spellTarget.obj.is_category_type(spellTargetType):
            spellTargetRacialImmunity = True

    if spellTarget.obj.d20_query(Q_Critter_Is_Immune_Critical_Hits):
        spellTargetRacialImmunity = True
    
    if spellTargetRacialImmunity:
        spellTarget.obj.float_text_line("Unaffected due to Racial Immunity")
        game.particles('Fizzle', spellTarget.obj)
    else:
        if spellTarget.obj.saving_throw_spell(spell.dc, D20_Save_Fortitude, D20STD_F_NONE, spell.caster, spell.id):
            spellTarget.obj.float_mesfile_line('mes\\spell.mes', 30001)
            game.particles('Fizzle', spellTarget.obj)
        else:
            spellTarget.obj.float_mesfile_line('mes\\spell.mes', 30002)
            if spellTarget.obj.hit_dice_num > spell.caster_level: #If creatures HD > spell.caster_level, can't be instant killed
                durationDice = dice_new('1d4')
                stunDuration = durationDice.roll()
                spellTarget.obj.condition_add('Stunned', stunDuration)
                game.particles('sp-Daze2', spellTarget.obj)
            else:
            ###### added, so xp will be granted ######
                damageForXpDice = dice_new("1d1")
                spellTarget.obj.damage(spell.caster, D20DT_UNSPECIFIED, damageForXpDice)
            ######       xp grant fix end       ######
                game.particles('sp-Slay Living', spellTarget.obj)
                spellTarget.obj.critter_kill() #needs a death ward check

    spell.target_list.remove_target(spellTarget.obj)
    spell.spell_end(spell.id)
```
### A ray spell:
```
    def OnEndProjectile( spell, projectile, index_of_target ):
    print "Ray of Light OnEndProjectile"
    ####################################################
    #     Using Shiningteds Weapon Focus(Ray) Fix      #
    ####################################################
    if spell.caster.has_feat(feat_weapon_focus_ray):
        casterHasWfRay = True
    else:
        casterHasWfRay = False

    if casterHasWfRay:
        if spell.caster.has_feat(feat_greater_weapon_focus_ray):
            casterHasGreaterWfRay = True
        else:
            casterHasGreaterWfRay = False

    if casterHasWfRay:
        savedOriginalDexterityValue = spell.caster.stat_base_get(stat_dexterity)
        if casterHasGreaterWfRay:
            applyBonusToDexterity = savedOriginalDexterityValue + 4
        else:
            applyBonusToDexterity = savedOriginalDexterityValue + 2
        spell.caster.stat_base_set(stat_dexterity, applyBonusToDexterity)
    ####################################################

    spellTarget = spell.target_list[0]
    spell.duration = 0
    game.particles_end(projectile.obj_get_int(obj_f_projectile_part_sys_id))

    if spell.caster.perform_touch_attack(spellTarget.obj) & D20CAF_HIT:
        spellTarget.partsys_id = game.particles('sp-Arcane Eye-END', spellTarget.obj)
        blindnessDurationDice = dice_new('1d4')
        blindnessDuration = blindnessDurationDice.roll()
        spellTarget.obj.condition_add('Blindness', blindnessDuration)
        spellTarget.obj.float_text_line("Blinded", tf_red)
        game.create_history_freeform("{} is ~blinded~[TAG_BLINDED]\n\n".format(spellTarget.obj.description))
    else:
        spellTarget.obj.float_mesfile_line('mes\\spell.mes', 30007)
        game.particles('Fizzle', spellTarget.obj)

    ####################################################
    #     Using Shiningteds Weapon Focus(Ray) Fix      #
    ####################################################
    if casterHasWfRay:
        spell.caster.stat_base_set(stat_dexterity, savedOriginalDexterityValue)
    ####################################################

    spell.target_list.remove_target(spellTarget.obj)
    spell.spell_end(spell.id)
```
### Conditional heal spell:
```
def OnSpellEffect(spell):
    print "Faith Healing OnSpellEffect"
    
    spell.duration = 0 #current round
    spellTarget = spell.target_list[0].obj
    spellCasterDeity = spell.caster.get_deity()
    spellTargetDeity = spellTarget.get_deity()
    spellDamageDice = dice_new('1d8')
    spellDamageDice.bonus = min(spell.caster_level, 5) #capped at CL 5

    if spellCasterDeity == spellTargetDeity:
        if spellTarget.is_category_type(mc_type_undead): #undeads take damage from heal spells
            #save for half damage:
            if spellTarget.saving_throw_spell( spell.dc, D20_Save_Will, D20STD_F_NONE, spell.caster, spell.id ): #success
                spellTarget.float_mesfile_line('mes\\spell.mes', 30001)
                #why negative and not positive? copied from cure spells
                spellTarget.spell_damage_with_reduction( spell.caster, D20DT_NEGATIVE_ENERGY, spellDamageDice, D20DAP_UNSPECIFIED, DAMAGE_REDUCTION_HALF, D20A_CAST_SPELL, spell.id )
            else:
                spellTarget.float_mesfile_line('mes\\spell.mes', 30002)
                spellTarget.spell_damage(spell.caster, D20DT_NEGATIVE_ENERGY, spellDamageDice, D20DAP_UNSPECIFIED, D20A_CAST_SPELL, spell.id) #why negative and not positive? copied from cure spells
        else:
            spellTarget.spell_heal(spell.caster, spellDamageDice, D20A_CAST_SPELL, spell.id)
            spellTarget.healsubdual(spell.caster, spellDamageDice, D20A_CAST_SPELL, spell.id)
        game.particles('sp-Cure Light Wounds', spellTarget)
        
    else:
        spellTarget.float_text_line("Not same faith", tf_red)
        game.particles('Fizzle', spellTarget)

    spell.target_list.remove_target(spellTarget)
    spell.spell_end(spell.id)
```