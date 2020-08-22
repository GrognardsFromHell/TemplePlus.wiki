**Current Release: 1.0.81**


## **Improvements**
<details open>
<summary></summary>
  
1. Faster loading time
1. Display:
    * Upgraded to DX11
    * Fake-fullscreen mode, eliminates mode switching and makes alt+tabbing more convenient
    * Windowed mode resolution is now configurable
    * Lifted resolution limit, 1920x1080 and 1920x1200 now supported
    * New Movie playback method (fixes the flicker on Win10)
    * Thorough rendering reform to improve performance on lower end systems
    * Font Rendering with DirectWrite, with configurable font replacement mapping (tpdata\fonts\mapping.json)
    * Added ImGui library for debug UIs
    * Capped scrolling speed to 66 FPS equivalent to accommodate fast modern systems
1. Dynamic party composition:
    * PC/NPC ratio is now flexible
    * Added ability to temporarily leave PCs at the Hommlet Inn and re-add them later with all stats and equipment intact. (with Co8 only)
1. New Classes:
    * Prestige Classes: Arcane Archer, Arcane Trickster, Assassin, Blackguard, Dwarven Defender, Duelist, Eldritch Knight, Mystic Theurge
    * Non-core classes: (enabled with Non-Core Materials option)
    * Beguiler
    * Favored Soul
    * Fochlucan Lyrist
    * Scout
    * Swashbuckler
    * Warmage
1. New playable Races: (to enable, use the House Rules configuration menu)
    * Subraces: Aasimar, Aquatic Elf, Drow, Duergar, Ghostwise Halfling, Gold Dwarf, Gray Elf, Strongheart Halfling, Svirfneblin, Tallfellow Halfling, Tiefling, Wild Elf, Wood Elf
    * Monstrous Races: Hill Giant, Troll
1. New Feats Added:
    * Deadly Precision
    * Divine Might
    * Greater Two-Weapon Fighting
    * Greater Weapon Specialization
    * Improved Disarm
    * Improved Precise Shot
    * Reckless Offense
    * Sharp-Shooting
    * Superior Expertise
    * Barbarian Rage high level feats: Greater Rage, Indomitable Will, Tireless Rage, Mighty Rage
    * Monk high level feats: Diamond Soul, Quivering Palm, Empty Body, Perfect Self
    * Non-Core feats: (Need to enable Non-Core Materials)
        * Augment Healing
        * Battle Caster
        * Craven
        * Daring Outlaw
        * Deadly Defense
        * Deft Opportunist
        * Divine Armor
        * Divine Shield
        * Divine Spell Power
        * Divine Vigor
        * Extend Rage
        * Extra Music
        * Extra Rage
        * Extra Smiting
        * Extra Stunning
        * Extra Wild Shape
        * Favored Power Attack
        * Improved Buckler Defense
        * Improved Favored Enemy
        * Improved Rapid Shot
        * Improved Skirmish
        * Lingering Song
        * Melee Weapon Mastery
        * Melodic Casting
        * Natural Bond
        * Oaken Resilience
        * Oversized two-weapon fighting
        * Pain Touch
        * Power Critical
        * Powerful Charge, Greater Powerful Charge
        * Practiced Spellcaster
        * Quicken Turn Undead
        * Ranged Weapon Mastery
        * Rapid Metamagic
        * Reckless Rage
        * Staggering Strike
        * Sudden Empower/Enlarge/Extend/Maximize/Quicken/Silent/Still/Widen
        * Swift Ambusher
        * Telling Blow
        * Two Weapon Rend
        * Versatile Unarmed Strike
        * Vexing Flanker
        * Wolverine's Rage
1. New spells: (Co8 only)
   * Foresight
   * Mind Blank
   * Moment of Prescience
   * Ray of Exhaustion
   * Touch of Fatigue
   * Waves of Exhaustion
   * Waves of Fatigue
1. UI
   * Added Alt-click to quickly sell items to vendors or transfer to chests
   * Added Shift+click for long description to vendor inventories
   * Hotkey configuration now gets saved to file, and applies it to new games
   * Spellbook now sorted alphabetically
   * Character Creation:
     * Expanded character creation portraits to 8
     * When picking rolled stats, can now right click to assign stats
   * Added MMB scrolling (hold and move to scroll)
   * Item tooltip when buying items will warn of item non-proficiency
   * Expanded the scrolling margin in windowed mode
   * Item Crafting:
     * Alt-clicking the Create button will keep the window open
     * Improved automatic item naming:
     Will automatically remove the "Masterwork" from the name, update the bonus, and prepend the other effects (so e.g. instead of "Masterwork Ranseur +1 +2 Holy" you'll automatically get "Holy Ranseur +2" in the item name box)
     * Added tooltips for enchantment requirements
     * Enhancement bonus has its own +/- buttons for ease of use
     * Widened UI to accommodate longer names / size 12 font
   * Item description box extra information:
        * Caster Level and Spell School for Potions & Scrolls
        * Whether scrolls are Divine or Arcane
        * Remaining charges for Wands
   * Crafted wands will have their Caster Level appended to their name
   * Console: Replaced with entirely new UI, including menus
   * Levelup lists for Feats & Spells now use the Priory-12 font (as in Co8), made text boxes slightly bigger / more spaced out
   * Added Enter key shortcut support for:
        * UI popup . Affects the "Overwrite save game?", "Are you sure you want to remove this character?" dialogs and a few others.
        * Item Transfer Slider UI
        * Multi-select target picker UI.
   * Bardic Music remaining uses displayed in the radial menu.
   * Radial menu inventory item will display quantity (charges / number of items in the stack) for potions, scrolls and wands.
   * Added charges remaining display for Staffs in inventory UI box
   * Improved Pickpocket feedback on usage result
   * Added Arcane Spell Failure roll to roll history console
   * Ability to right click to assign stats in character creation
   * Ctrl+click in character creation/levelup Skill Increase button will increment by 4. (Alt+click works too)
   * Added "Next" button to looting UI. Allows for quickly cycling nearby lootable critters.
1. High level class features: (levels 11+)
   * XP table now scales to level 20 properly
   * Druids:
        * Extended Animal Companions to level 13 (added Dire Bear)
        * Extended Wild Shape to include Dire Bear (at level 12) and Elementals (Large Elementals at level 16, Huge Elementals at 20)
        Also extended times per day to higher levels (5/day at 14 and 6/day at 18)
   * Rangers get Combat Style Mastery benefits (Improved Precise Shot or Greater Two Weapon Fighting) at level 11.
   * Barbarians:
     * Damage Reduction now extends to higher levels (up to DR 5 at level 19+)
     * Barbarian Rage upgrade feats (Greater Rage, Indomitable Will, Tireless Rage, Mighty Rage)
   * Monk feats: Diamond Soul, Quivering Palm, Empty Body, Perfect Self
   * Bards:
        * Added bard songs Suggestion, Inspire Heroics, Song of Freedom, Mass Suggestion
        * Fascinate is now multitargeting (however, targets will get to roll a saving throw every round in combat!)
        * Inspire Greatness & Heroics multitageting
1. New Tactical Combat Options:
   * Disarm attack
     * Including +2 bonuses to weapons: Ranseur, Spiked Chain, Nunchaku, Flails
     * For those disarmed - "Retrieve Disarmed Weapon" action becomes available to retrieve the disarmed weapon, if possible. Will provoke an AoO if done within combat.
      AI uses this too when disarmed so you can't completely cheese it!
   * Disable Attacks of Opportunity radial menu option (in case you want to preserve your invisibility / sneak status and such)
   * Aid Another - Wake Up (to wake up characters put to sleep)
   * Trip Attack of Opportunity radial menu option - will make your character do Trip attacks on AoOs instead of normal attacks. Requires Improved Trip.
   * Ability to do Trip Attacks as part of Full Attacks.
   * Added "Prefer One-Handed Wield" option to let characters with Bucklers go one-handed rather than two-handed with their weapons.
   * Added option for default action being 5 foot step + full attack when possible.
1. Dungeon Master UI that allows you to spawn creatures and modify them.
1. Python:
    * Python upgraded to 2.7
    * Python API vastly expanded (see e.g. [ObjHandle methods](https://github.com/GrognardsFromHell/TemplePlus/blob/43643d458a4f000b6a7e6d8077b8b60d746cf66b/TemplePlus/python/python_object.cpp#L3488))
    * Added Pybind11 plugin to allow exposing C++ classes & functions to Python.
    * New python module "tpdp" for extending ToEE Modifiers (Conditions) via Python.
    See pymod_example.py inside tpgamefiles.dat.
    * New python builtin module "char_editor" for levelup related things.
    See rules\char_class inside tpgamefiles.dat.
    * New python builtin module "tpactions" for action related things.
    See rules\d20_actions inside tpgamefiles.dat.
1. AI & Monster Abilities
    * Will attempt to retrieve Disarmed weapons
    * Added "Break Free" action across the board (replaces the old "Elixir of Break Free" workaround)
    * Added Rend for Trolls
    * Improved AI targeting intelligence to exclude Spiritual Weapons, warded creatures (from spells like Otiluke's Resilient Sphere), and low-threat summons
    * Intelligent AI characters (int > 3) will wake each other up when put to sleep.
    * Added "Tripping Bite" condition for wolves
    * AI will check for nearby opponents before using potions (to prevent provoking AoOs)
    * AI will now sensibly take 5' steps (e.g. to take advantage of Full Attacks if the target is just out of range)
    * AI will now regard threat level before taking 5' step (i.e. it will disregard things such as low level summons when deciding whether to back off with a 5' step)
    * Improved AI combat activation (KOS AIs will trigger others who are within sight or a short pathable distance, so no more triggering mobs one by one)
    * Archers with no LOS will attempt to approach targets until they have LOS.
    * AI can now throw daggers
1. House Rules Options
    * Freely configurable amount of Point Buy points
    * Max Level raised up to 50 (experimental; change "Max Level" in the configuration utility to enable)
    * HP on levelup configurable to: Normal (random as usual), Average or Max
    * NPC Hitdice configurable: Normal, Average or Max
    * Allow XP overflow option, so it can accumulate beyond the next level's XP
    * Slower Levelling option - substantially slows down XP gain after level 3 so you lag 1-2 levels behind a normal game
    * Fog of War options (normal, unfogged, always fogged)
    * Tolerant Townsfolk option (NPCs will converse with you even if you have monstrous party members)
    * Transparent NPC Stats (shows NPC exact HP and NPC followers' stats in the character UI)
    * Option to disable doors re-locking
    * AIs alerting each other across rooms toggle option
    * Lax Rules options to ease some restrictions:
      * No alignment requirements for Prestige Classes
      * No spell requirements for crafting Magic Arms & Armor and Craft Wondrous Items
      * Point buy stats uncapped (so you can go over 18 and below 8)
      * No alignment restrictions on party members with respect to party alignment
      * Cancels multiclass XP reduction penalties
1. Pathfinding improvements
    * Path nodes can now store the actual distance it takes to travel to their neighbours
    * Maps store precomputed clearance information for faster short-range pathfinding, affording more PF polls for the AI
    * PF zigzagging reduced
    * AI will check if target is surrounded before attempting impossible (and thus costly!) PF queries; speeds up combat for solo characters against many enemies
    * Added some wiggle room for AI Flanking attempts (AIs will now check a range of angles instead of just the diametrically opposed location)
    * General improvements to AI PF to reduce chance of failing to navigate to a target.
1. Spell Improvements
    * Added Wall of Fire spell (available for Co8 users only since it's new-content oriented)
    * Read Magic will now identify all of your party's scrolls and potions with a single casting, if cast in a safe area.
    * Casting Defensively will now forego the concentration check outside of combat.
    * Cause Fear effect tooltip will denote whether it's a Shaken or Frightened status
    * Summon spells by AI casters will transfer over the caster's factions (so that AIs don't attack their summons, and modders no longer have to create a special proto for every case)
    * Touch spell charges will now not discharge unless the touch attempt is successful ("Holding the charge").
    * Added support for Weapon-like Spells, which will benefit from Sneak Attack damage
    Affected spells include:
    Scorching Ray, Chill Touch, Vampiric Touch, Produce Flame, Ray of Frost, Acid Splash, Melf's Acid Arrow, Inflict X Wounds, Disintegrate, Polar Ray, Meteor Swarm, Magic Stone, Searing Light, Flame Tongue
    * Dismiss spell now shows a submenu where you can select individual spells to dismiss
    * Added the missing particle effects to Summon Nature's Ally and Summon Monster spells (Co8 only)
1. Crafting Improvements
   * Expanded Craft Magic Arms & Armor:
        * +4 and +5 enhancement bonuses now possible
        * New weapon [enchantments](http://www.d20srd.org/srd/magicItems/magicWeapons.htm#speed) available: Merciful, Seeking, Speed, Thundering, Wounding
        * New Armor/Shield enchantments available: Spell Resistance 15/17/19, Twilight Armor (-10% spell failure chance; available only with Non-Core Materials enabled), Freedom
   * Altered Scribe Scroll and Craft Wand to support setting the caster level, with item cost adjusted.
   * Crafted Wands now all have 50 charges too! (since you can no longer exploit the system by crafting at your current level without paying extra for it)
1. Moddability
   * New classes can be defined via scripts, and existing ones can similarly be altered:
      * Spells per day, spells known per level, spell lists (you can now create custom spell lists for new classes), spell Readying Type (Vancian / Spontaneous)
      * Class skills and Skill points per level
      * Class bonus feats
      * Hit Dice, BAB type, favored Saving Throw types
   * New races definition infrastructure - similar to the above approach for Class definitions via script
   * Many new python commands useful for modding
   * Feat properties externalized to .tab file
   * New feats definable via .txt files in rules\feats, with scriptable custom prereqs
   * Python based definition of new Modifiers (aka Conditions)
   * Externalized radial menu choices to the rules\spells definition files (this is through added support for "choices: " and "proto choices: " lines)
   * New Action definitions via python files (rules\d20_actions)
   * Support for third-party extender files for many specification files, such as protos.tab. See info in [wiki entry](https://github.com/GrognardsFromHell/TemplePlus/wiki/Files#extender-files).
   * rules\spells entries: extended Moebius' max_targets mod to the following format
   max_Target: -daabc
   So the max number of targets is then
   min(aa, ( caster_level - d + b) / (c+1)
   * Added infrastructure for defining new Status Indicators via formatted text file entries. See [wiki entry](https://github.com/GrognardsFromHell/TemplePlus/wiki/New-Indicators).
   * Generalized Arcane Armor Spell Failure for use with Python Modifiers (use with new query key 
   EK_Q_Get_Arcane_Spell_Failure to modify item failure chance)
   * Added support for Wall-type spells
1. Added logging for to-hit rolls so you can see for yourself if the RNG is fair :)
1. Implemented Trip Weapons (weapons that do not trigger AoO on trip attempts): Flails, Gnome Hooked Hammer, Guisarme, Halberd, Scythe, Sickle, Spiked Chain.
1. Added KotB support
1. (Co8) Ring of Resonance now works for Sorcerers and Bards too
1. Monk gets to choose a feat at level 6 now (Improved Trip or Improved Disarm)
1. Full Attack initiated as a default click action will now allow carryover of remaining attacks if the target becomes unconscious.
1. Cast Defensively will be disregarded out of combat or if there are no threatening critters (it's annoying when you fail the concentration check when out of harm's reach just because you forgot to turn it off!!!)
1. Added sound on levelup (LEVEL_UP.WAV from the original game files)
1. Left clicking on NPCs to talk will now only pick from amongst PCs to perform the action
1. Left clicking on door icons will now only pick from amongst PCs to perform the action
1. Added weapon type: mindblade
1. Added support for modular portrait packs
1. Camping will now consider HD for healing rate (so animal companions don't require a huge amount of days to rest).
1. Resting for 24 hours or more will trigger accelerated healing if you have a Druid or a Cleric in your party (to approximately account for casting healing spells in between rests - benefit is calculated as Cleric spell level x5 or Druid spell level x4).
1. Added Walk Distance option to make characters walk short distances (instead of running). Walk distance is user configurable, override with holding ctrl and toggleable with numlock.

</details>
<br>

## Bug Fixes
<details open>
<summary></summary>

1. Crash issues fixed:
    * Tightened ObjectEvent system, fixes many crashes (e.g. [this](http://www.co8.org/forum/showthread.php?p=138401&highlight=terjon+crash#post138401'), [this](http://www.co8.org/forum/showpost.php?p=128190&postcount=5) and [this](http://www.co8.org/forum/showpost.php?p=128460&postcount=8))
    * Fixed crash from when Balors cast Suggestion on your party (e.g. [this bugreport](http://www.co8.org/forum/showthread.php?p=129952&highlight=post+save#post129952))
    * Fixed crash related to D20 queries returning invalid object handles (e.g. [this bugreport](http://www.co8.org/forum/showthread.php?p=129656&highlight=post+save#post129656))
    * Fixed Co8 shutdown crash
    * Fixed crash caused by crafting Magic Arms and Armor items with too long names
    * Fixed crash caused by bad music stream allocation
    * Fixed crashes resulting from leftover bad handles on initiative list (cleans up when changing maps)
    * Fixed crash issue in the NPC looting function when more than 3 NPCs are present (only appears in non-Co8 games since Co8 has the Humble NPCs mod so it never executes anyway)
    * Fixed Magic Circle vs. Alignment crash issue
    * Fixed Worldmap crash on high resolutions (due to terrain type bitmap)
    * Fixed Worldmap crash when exiting a random encounter map and changing destination to one of the Co8 maps instead of the original destination.
    * Fixed crash when AI tries to back off but target is not set
    * Fixed crash when reopening dialog tab after map change
    * Fixed crash when summon monster proto is undefined
1. Hangup issues fixed:
    * Fixed Fragarach / Scather AoO hang when attacking fire creatures
    * Fixed hang when dual wielding Fragarach + Scather
    * Fixed hang when updating inventories of characters with abnormally high STR from cheats
1. Fixed Secret Door bug (where Secret Doors would stop showing for the rest of the game)
1. Fixed Node lag bug (Off-screen Particle System expiration bug)
1. UI / Visual issues fixed:
    * Fixed issue preventing right clicking from spellbook into memorized after removing spells from memorized by left click
    * Fixed Domain spell Metamagic issue when using the scrollbar
    * Fixed bug when hotkeying the last node in the radial menu (often affects worn items)
    * Fixed hotkey usage for inventory items (it is now tolerant of the exact inventory slot)
    * Fixed savegame screenshots not getting updated when overwriting a save
    * Concealed enemies (hidden or in the Fog of War) will no longer display the targeting circles for AoE spells. (visual fix only - they will still be affected by spells cast if they are within the AoE). Lax Rules overrides this :)
    * Fixed inventory tooltip display of Keen weapons' critical threat ranges (used to add a flat 2 to the range; note that the actual calculation was correct)
    * Fixed Home key / clicking on portrait not centering the screen if Scroll Acceleration is off
    * Fixed casting spell with multiple targets selection issue - will no longer reset targets when mouse goes into fog of war
    * Fixed Craft Wondrous Items prerequisite printout with 'O' condition (e.g. Monk's Belt used to print "null")
1. Spell Fixes:
    * Fixed spell permanency bug ([e.g.](http://www.co8.org/forum/showthread.php?p=137440&highlight=upload#post137440))
    * Fixed Protection From Alignment spells blocking friendly mind affecting spells (such as Bless)
    * Fixed double-charging Sorcerers for spell failure
    * Fixed spells that had inaccurate targeting circle: Cloudkill, Entangle, Grease, Ice Storm, Silence, Stinking Cloud, Web, and more.
    * Fixed touch spells being cast at range sometimes
    * Fixed Vampiric Touch
    * Fixed Stinking Cloud handling of exiting the AoE (previously you could become sickened even after successfully saving and exiting the cloud, and the duration when stepping outside the cloud was not displayed correctly)
    * Healing spells now don’t provoke hostility from NPCs
    * Fixed Enlarge Person gradual shrinkage bug
    * Fixed bug in Spiritual Weapon condition query
    * Fixed culling of spells for Paladins / Rangers who have 0 spells per day without their stat bonus.
    * Hezrou Stench redone as proper condition, instead of the Spell Object workaround which caused many problems.
    * Shocking Grasp damage dice corrected to d6
    * Fixed Restoration not curing Charisma damage
    * Fixed Grease causing slippage to characters with Freedom of Movement
    * Fixed Color Spray - Unconscious not causing Prone status / graphic
    * Fixed Haste stacking
    * Fixed Blink defensive miss chance to 50%
    * Fixed Divine Power preventing Weapon Enh Bonus from stacking
    * Fixed Bard/Sorc spells counting towards the same spell total of castings per day
    * Fixed Spells Dismissal and Banishment with regard to extraplanar creatures (in particular, Elementals)
    * Fixed application of caster level bonuses (e.g. from Domains) for spells with multiple targets. (Affected spells include Holy Word/Dictum which had their caster level insanely inflated and thus killed everyone).
    * Fixed Holy Word/Dictum not working on Neutral targets
    * Fixed Inflict X Wounds to require a successful touch attack.
    * Fixed Goodberries not being created as identified (this prevented them from stacking)
    * Fixed Death Ward blocking all spells when cast as a Death Domain spell
    * Fixed Protection from Alignment protecting against non-Enchantment spells such as Phantasmal Killer
    * Fixed Invisibility not getting properly removed from Dispel Magic
    * Fixed Invisibility permanency glitch
    * Fixed Invisibility Sphere missing Dismiss Spell handler
    * Fixed Shoul spell damage type to be Sonic
    * Fixed Mind Fog doing a Fort save instead of Will save, and wrong spell school in its short description
    * Fixed infinite AoO issue with Greater Invisibility / Sleet Storm / Invisibility Sphere
    * Fixed Aid not giving +1 Temp HP per caster level
    * Fixed spell Resist Elements wrong duration
    * Fixed spells with concentration being interrupted by movement (will now only apply to Run action)
    * Fixed Calm Emotions - will now prevent carrying out offensive actions against unfriendly creatures (rather than friendly ones), will dispel correctly when hostilities are taken, and particles will end correctly.
    * Fixed Ghoul Touch not allowing the direct target a saving throw
    * Fixed bug in Holy Word, Dictum, Blasphemy and Word of Chaos that could mess up the target list (and potentially cause your party members to die)
    * Fixed issue with Reincarnation spell not trigger san_resurrect script
    * Fixed casting spells not breaking concentration on previously cast spells
    * Fixed AoO still being possible despite Stinking Cloud effect (atari bug #184)
    * Fixed Spike Stones / Spike Growth crash when concurrent turns is enabled (atari bug #487)
    * Fixed Remove Fear - will now last 10min/lvl and suppress fear effects
    * Fixed Neutralize Poison - will now last 10min/lvl and protect from poisoning
    * Fixed issue with summons sometimes not attacking - summoned creatures are now stripped of their faction when summoned by a party member
    * Fixed Dispel related issues:
        * Dispel magic now works for > 3rd level spells
        * Break enchantment now can't effect the same target twice in one casting
        * Break enchantment is limited to transmutation and enchantment
        * Dispel alignment/element touch attack now works to dispel spells (no check now) and kill creatures as appropriate
        * The level check cap is now enforced for dispel magic, break enchantment and greater dispel magic
    * Inflict X Wounds spells now use melee touch attack (instead of ranged touch attack)
    * Added missing melee touch attack to the harm spell
1. Ability/Action Fixes:
    * Rogue Crippling Strike damage to Strength corrected to 2 points
    * Dwarves can now Tumble in Heavy Armor
    * Dwarf movement speed now not reduced by medium/heavy encumbrance
    * Trip Attack bug fixed (sometimes it would swap the defender and attacker’s dex/str scores)
    * Can use Charge Attack / Run for longer distances (it was crippled by the pathfinding zig-zag phenomenon for long distances)
    * Fixed charge attack minimum move distance to 10 feet, and is disallowed if fatigued or exhausted.
    * Fixed bug with offhand attacks at higher levels. (game would use the offhand weapon as the 4th attack even if you didn't have Improved Two Weapon Fighting)
    * Fixed Bard's Inspire Greatness
    * Scrolls now provoke AoOs, and are also subject to Cast Defensively to prevent it.
    * Scrolls and Wands are also subject to interruption if silenced.
    * Wild Shape fixes:
        * Movement rate bug due to encumbrance.
        * Corrected number of Natural Attacks, Model Scale and Reach.
        * Fixed use of Charge Attack while Wild Shaped.
        * Fixed not being able to make AoOs
    * Fixed weapon damage dice for Enlarged characters ( 1d10 → 2d8 and 1d12 → 3d6 ).
        * Now also regards usage of off-hand. I.e. it will not enlarge the weapon damage dice if doing so implies that the weapon becomes wielded Two-Handed while using the offhand for a non-buckler Shield or Offhand Weapon. (makes your head spin, doesn't it?)
    * Fixed Power Attack bonus for enlarged characters (similar to above)
    * Fixed Str 1.5x damage bonus for Bucklers when wielding Two-handed weapons
    * Cast Defensively DC corrected to account for spell level
    * Fixed Opportunist ability not refreshing on a new round, and also ensured it doesn't go off on your own attack.
    * Fixed Magic Domain so Clerics can now use Arcane Scrolls & Wands at under half their Cleric level.
    * Fixed crafting when inventory is full issue (was placing the new item in "invisible" slots, will now drop them to the ground and make the crafter notify you of this)
    * Fixed Scribe Scroll allowing you to scribe scrolls that you can't actually cast
    * Fixed scribe scroll / craft wand level for spells that have different levels for different classes (e.g. Bards can now scribe Tasha's Hideous Laughter at level 1)
    * Fixed Whirlwind Attack to allow usage from outside of combat
    * Fixed halfling to-hit bonus with slings
    * Fixed bug when copying scrolls with quantity > 1 that destroyed the whole stack
    * Fixed issue when trying to cast spells / use magic items while NPCs are prebuffing
    * Fixed bug with Pickpocket (where NPCs could steal your armor right off you)
    * Improved Unarmed Strike will now prevent triggering AoOs when doing a Trip attack
    * Fixed Unconscious enemies triggering AoOs / Tumble checks
    * Fixed Sun Domain Greater Turning usage limit (atari bug #71)
    * Fixed Magic Circle vs. Alignment spells not preventing damage from summoned creatures when armed (was checking if target is armed instead of attacker)
    * Fixed manyshot not triggering sometimes
    * Fixed Weapon Finesse when STR modifier is negative
    * Fixed wrong bardic music sounds
    * Fixed low Charisma penalty for Paladin's Divine Grace and Smite Evil
1. Item Fixes:
    * Necklace of Adaptation now properly protects from Stinking Cloud and Cloudkill
    * Fixed enchanted ammo items giving plus to damage for non-ranged weapons
    * Fixed scrolls/potions of different levels stacking, and likewise for divine/arcane scrolls
    * Kukri proficiency is now Martial
    * Wands/Scrolls with multiple options (such as Summon Monster) will now allow you to select an option
    * Fixed crafted items not getting their Long Description (shift+click). The description popup will describe the base item however.
    * Fixed bugs with Boots of Speed (wouldn't reset uses per day when resting, and would replenish uses per day when unequipped)
    * Fixed Bracers of Archery proficiency
    * Fixed Druids being able to cast with metal shields
1. Creature Fixes:
    * Fixed protos.tab parsing of mc_subtype_extraplanar (due to typo it was registered as "extraplan**e**r") and mc_subtype_water (was just plain missing).
    * Fixed poison bugs:
        * Lingering poison effect when there is no secondary damage, such as Dragon Bile
        * Initial Damage and Delayed damage order - first saving throw check, then damage if failed
        * Paralysis duration corrected to be in minutes, not rounds
        * Implemented Unconsciousness effect stub
    * Fixed bug with Banshee Charisma Drain that could cause huge temp HP / charisma drains on a successful save.
    * Fixed Ochre Jellies / Slimes: HP will now split properly, Piercing + Slashing Weapons (like daggers) will cause splitting too, and when below 10 HP will stop splitting and die from the attacks.
    * Fixed lingering Frog Grapple issue when someone else kills the grappling frog
    * Fixed Undead getting Plant immunities (e.g. for spell Entangle; this bug affected Co8 installations due to a holdover from the early pre-patch days)
    * Fixed Fire Monsters ("Monster Subtype Fire") taking 2x damage instead of 1.5x from cold
    * Fixed issue with charmed KOS monsters when their charmer is no longer present in the party
    * Fixed wrong XP requirements for NPC monsters (it disregarded the monster HD for calculating ECL). Note that this means it'll be quite a bit harder to level up Scorpp and Oohlgrist now...
    * Fixed Temp Ability Loss draining stats below 0
    * Fixed handling of 4th natural attack specification in protos.tab
1. Fixed long-distance pathfinding glitch in Hommlet (where some members of your group don't move while others do)
1. Fixed screenshots for windowed mode
1. Fix Colossal creatures (was a typo in size_colossal string)
1. AI fixes:
   * Coup De Grace now works on Unconscious targets (beware!)  
    Toned it down a little so it only does so for targets in range, and then only if it doesn't incur an AOO
   * Approach checks for proximity before executing, correcting the 'endless zig zag till end of turn' phenomenon
   * Fixed Charge Attack causing unarmed AIs to do nonlethal damage and ignore their natural attack data
   * 'Cast Party' will ignore LOS (could cause some issues, but it seems to be meant to be used that way)
   * Fixed bug in the "ChooseRandomSpell" function. Previously it only applied to Cantrips because due to a bug it set the allowable spell levels to 0, now it should work across the board. Applies to AI with blank strategy.tab entry.
   * Fixed AI spellcast targeting so it can now use multiple projectiles (e.g. with Magic Missile).
   * Fixed AI triggering when playing solo character vs. other PCs
   * AI "default cast" strategy and spell target picker now support spell targeting like bless (target mode Personal but with Area of Effect)
1. Fixed the infamous NPC-in-leftmost-portrait bug (which had caused quests not to be completed)
1. Co8-specific fixes:
    * Fixed misaligned buttons in Co8 Transfer Item dialogues
    * Fixed missing Stat text in character creation UI / skill UI
    * Fixed Jaroo passivity
    * Fixed Tutorial map jumppoints (that had been rewired to Hickory Branch and not reverted when the tutorial was re-enabled)
    * Removed overzealous scripting for breaking off good-natured NPCs that got triggered on friendly firing NPCs
    * Fixed ring of resonance not working for Wiz/Clr combos
    * Merchant Scales and Eyeglasses bonuses no longer stack
    * Sleet Storm restored to vanilla state in Co8 (has a lasting effect, and no 2d8 damage for metal armor wearers)
    * Fixed Iuz script bug that could cause multiple St. Cuthberts to spawn when your party runs far away
    * Fixed Neutral Evil vignette acolyte not attacking
    * Fixed Pishella not offering to join after having attacked the Traders
1. Spawning items via console made safe (will not create invalid protos, so you can relax and not worry about corrupting the savegame by using the console)
1. Fixed skill_tumble / skill_use_magic_device python enum mixup
1. Fixed narrow map limits for higher resolutions to prevent "shaking" when scrolling (will now automatically pad out the map limits if narrower than resolution)
1. "levelup" cheat command now gives correct XP to levelup on a per-character basis
1. Fixed protos.tab parser bug for Property columns with a 2nd argument causing the next property to go FUBAR
1. Fixed missing prerequisites description for Stunning Fist.
1. Fixed Roll History printout not regarding natural 20s / 1s
1. Fixed issue with Tolub brawl (initial state was sometimes buggy, made sure to reset it on brawl start). This also allows recycling the brawl procedure.
1. Fixed bug when entering dialog while picking spell target (will now properly end the spell targeting phase when entering dialog)

**Note:** some of these changes require the Co8 modpack to manifest, such as:

* Spell targeting accuracy fix (modified script files)
* Vampiric Touch Fix (modified script file)
* Rend for Trolls (altered protos.tab)
* Ability to leave PCs at Inn (modified script / dialogue)
* New spells
</details>

## Change History

