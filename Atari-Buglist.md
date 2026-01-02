Reproducing the [Atari Buglist](http://www.co8.org/community/index.php?threads/the-atari-buglist.4051/) here for convenience (i.e. having all of them on the same page), and also because the Co8 thread isn't being updated anymore.  

Bugs fixed in Temple+:  
002 - Lag at Temple/Nodes  
003 - Power Attack damage when using shield  
027 - Buckler damage when two-handed wielding  
029 - Ability damage can reduce stats below 0  
030 - Remove +4 ranged attack bonus against helpless targets  
031 - Treat sleeping/held (helpless) critters as having 0 dex, held as 0 str. Unconscious already did this, but it was missing from these others  
034 - Remove +4 bonus to avoid being tripped from Improved Trip.  
035 - Opportunist  
039 - Ochre Jellies taking damage from Piercing+Slashing weapons  
042 - Enable sneak attack on Color Spray stun.  Stunning fist seems okay already.  
043 - Monster charge attack nonlethal  
049 - Silence should disrupt scrolls and wands  
051 - Secretdoor bug  
057 - Greater Invisibility infinite AoO  
071 - Greater Turning should be usable once per day, and deduct a Turn Undead charge  
072 - Healing at range  
075 - Wild Shape charge attack bug  
076 - Wild Shape encumbrance bug  
081 - Druids can cast with metal shields  
082 - Inspire Greatness requires level 10  
084 - Inspire Competene wrong icon  
085 - Fascinate multitarget  
090 - Bracers of Archery proficiency  
098 - Crash due to long crafted item name  
115,248 - Scrolls/Wands with spell selection  
116 - Double charge for miscasting sorcs/bards  
119 - Don't do begin-round break free from hold effects when character has freedom of movement; if you succeed, it wastes your turn.  
123 - Crafting items when inventory full issue  
124 - Fixed failing to copy one scroll letting you retry others  
132 - Divine Power BAB not stacking with Weapon Enh. bonus  
135 - weapon damage dice when enlarged (I think Longsword was actually ok but others weren't)  
138 - Enlarge Person: Stacks with Righteous Might, resulting in a character model two size categories larger than normal.
139 - AI doesn't try to Break Free (replaces Co8 fix)  
143 - grease vs. freedom of movement  
149 - color spray knocking prone  
150 - haste stacking  
157 - Magic Circle vs Evil AoE  
160 - Mind fog  
161 - No interaction of Magic Missle with Mirror Image
170 - Rays of Enfeeblement: cannot be empowered  
171 - Ray of Enfeeblement stacks with itself
179 - Shocking grasp d8  
180 - Sleet Storm infinite AoO issue (same as 057 really)  
184 - Stinking Cloud: Nauseated creatures still make Attacks of opportunity but not normal attacks.  
209 - Calm Emotions particles (and other fubars...)  
211 - Inspire Greatness particle fx stackage  
267 - Necklace of Prayer Beads  
274 - Moathouse viper deals the wrong kind of ability damage
275 - Hydras have too few attack of opportunity
280 - Enemy summons enmity (lack summoner factions)  
294 - Heal spell hostility  
343 - You can pick feat twice despite it being greyed out (by rightclick)  
406 - Halfling druid was not proficient in the "small quarterstaff"
413 - losing turns from concurrent turns  
415 - Prot. from Align. preventing  
431 - Neck. of Adaptation  
433 - Double door issue  
444 - Balor CTD (actually related to suggestion spell)  
473 - Vampiric touch  
473 - NPC in leftmost slot  
487 - Spike stones / growth crash  
493 - Ghoul Touch spell paralyzes with no saving throw  
495 - Fragarach/Scather lockup  
504 - Crafting cost integer overflow  
506 - Doors re-locking (added as house rule option)  
513 - Boots of Speed refresh when re-equipping  
(probably) 521 - potions sometimes don't stack  
536 - Fixed issue when selecting multiple targets for spell and the mouse goes into Fog of War  
556 - Trip dex/str bug  
570 - Halfling bonus to slings  
571 - Combat reflexes miscalculated number of bonus AoOs  
572 - Copy scroll from stack destroyed the whole stack  
576 - Remove Fear doing nothing  
582 - Gnome sorcerers are not proficient with small quarterstaffs
583 - Chain lightning crash when large number of targets
593 - Blinded creatures weren't limited to 1/2 movement


<span style="color: #808080"><strong>001</strong>  
Misreported  
<em>When clicking on unexplorable map area, game pauses several seconds.</em></span>  
<em><span style="color: #808080">(is actually pathfinding issue)</span></em>  

<strong><span style="color: #000066">002</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Lengthy lag when exploring some parts of temple, especially the nodes. Possibly due to pathfinding and fire animations.  
(Was actually particle effect expiry issue)</span></em>  

<strong>003</strong>  
Fixed: Co8 4.0.0 / Temple+  
<em>Power attack incorrectly giving +2 damage per point assigned instead of +1 damage for onehanded weapons wieled with a shield. </em>  

<strong>004</strong>  
Fixed: Co8 3.0.3  
<em>Items can be marked as an NPC's when they are no longer in the NPC's inventory.</em>  

<span style="color: #ff9999"><strong>005</strong>  
Fixed: Troika 1  
<em>In close quarters, sometimes monsters will appear in the walls when random encounters occur.</em>  
(Shittily fixed, monster now just spawn on top of you)</span>  

<strong>006</strong>  
Fixed: Co8 3.0.3  
<em>Zombies do not have the proper immunities to backstab.</em>  

<strong>007</strong>  
Fixed: Troika 1  
<em>Crafting items while items are equipped causes CTD.</em>  

<strong>008</strong>  
Fixed: Co8 3.0.3  
<em>Fleeing from combat is not possible.</em>  

<strong>009</strong>  
Fixed: Co8 3.0.3  
<em>Saving countess tilahi does not reward you with the blue elf armor.</em>  

<strong>010</strong>  
Fixed: Co8 4.0.0  
<em>Halflings do not get a +4 bonus to hide.</em>  

<strong>011</strong>  
Confirmed  
<em>Metamagic feat for sorcerors creates two spells instead of one</em>.  

<strong>012</strong>  
Misreported  
<em>Pathfinding sometimes fails and characters stand in place</em>.  

<strong>013</strong>  
Misreported  
<em>Summon spells failing when undead in party. Same with companions. Not a bug as there is a 5 summoned creature limit.</em>  

<strong>014</strong>  
Confirmed  
<em>No radial menu option for an evil cleric to remove Rebuked and Commanded undead from the party.</em>  

<strong>015</strong>  
Fixed: Co8 5.5.0  
<em>Evil clerics summoning or controlling undead have them become paralyzed. Dominated undead become paralyzed after 24 hrs. This may occur after resting and/or travelling for that long. **Re-verified by Aeroldoth w/Co8 5.0.1. According to the Atari thread, this bug was never actually known to have been fixed, just couldn't be reproduced.</em>  

<strong>016</strong>  
Fixed: Co8 5.0.0  
<em>Gnolls have innapropriate damage resistance.</em>  

<strong>017</strong>  
Cannot reproduce  
<em>Some bugbears have innapropriate damage resistance.</em>  

<strong>018</strong>  
Fixed: Co8 5.0.0  
<em>Galeb Dhurs' magic resistance should be overcome by magic weapons but is not.</em>  

<strong>019</strong>  
Confirmed  
<em>When casting spells, sometimes the cursor does not change.</em>  

<strong>020</strong>  
Comfirmed  
<em>Quicksave files can often be corrupted.</em>  

<strong>021</strong>  
Fixed: Troika 1  
<em>Dwarf wearing silver plate armor causes CTD.</em>  

<strong>022</strong>  
Fixed: Co8 3.0.4  
<em>Many NPCs get odd feat choices on level up.</em>  

<strong>023</strong>  
Fixed: Co8 3.0.0  
<em>Ogres not getting their AC bonus leaving them with AC 8.</em>  

<strong>024</strong>  
Fixed: Troika 2  
<em>When wearing a buckler with a two hand weapon or two weapon combo, a larger shield can be swapped into the place of the buckler by right clicking.</em>  

<strong>025</strong>  
Fixed: Co8 4.0.0  
<em>Power attack does not reduce to-hit ability for monks.</em>  

<strong>026</strong>  
Fixed: Troika 2  
<em>Light weapons should not give 1.5X str bonus when wiedled in 2 hands.</em>  

<strong><span style="color: #000066">027</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Two handed weapons with a buckler should still give 1.5x str bonus.</span></em>  

<strong>028</strong>  
Fixed: Troika 2  
<em>Magical projectiles add their bonus to melee attacks as well.</em>  

<strong><span style="color: #000066">029</span></strong>  
<span style="color: #000066">Fixed Temple+ 1.0.76</span>  
<em><span style="color: #000066">Ability scores should not be drainable below 0.</span></em>  

<strong>030</strong>  
Fixed:  Temple+ 1.0.94  
<em>The +4 to attack roll for Helpless creatures should occur only on melee strikes, not ranged strikes.</em>  

<strong>031</strong>  
Fixed:  Temple+ 1.0.94  
<em>Paralyzed and sleeping opponents should get -5 Dex Penalty just like unconscious opponents.</em>  

<strong>032</strong>  
Confirmed  
<em>Prone bonuses/penalties should not apply to sleeping opponents since they are already Helpless.</em>  

<strong>033</strong>  
Cannot reproduce  
<em>Rogues with Improved Trip suffer a -4 non-lethal damage penalty to trip attack attempts.</em>  

<strong>034</strong>  
Fixed:  Temple+ 1.0.94  
<em>Characters get +4 vs. trip attempts from Improved Trip.</em>  

<strong><span style="color: #000066">035</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Opportunist ability does not seem to function.</span></em>  

<strong>036</strong>  
Fixed: Co8 5.0.1  
<em>Drinking potions causes no AoOs</em>.  

<strong>037</strong>  
Confirmed  
<em><em>A character hit by an AoO and paralyzed is allowed to complete his action. Similarly Entangled/Webbed enemies are allowed to complete their action before the spell takes effect. </em></em>  

<strong>038</strong>  
Fixed: Co8 7.0.0  
<em>Summoned creatures should appear on your turn and act immediately. **Clarification: Summoned creatures should appear just after the caster in the initiative queue and act immediately. Sometimes though the creature appears and does not act, or appears elsewhere in the queue.</em>  

<strong><span style="color: #000066">039</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Weapons that do BOTH piercing and slashing damage (ie dagger/scythe), will bypass an Ochre Jelly's immunities and not cause it to split.</span></em>  

<strong>040</strong>  
Confirmed  
<em><em>Blind characters can make ranged attacks</em>.</em>  

<strong>041</strong>  
Misreported  
<em>Uncanny Dodge does not prevent flatfooted characters from being Sneak Attacked. It does, however, correctly allow them to apply their Dex bonus to AC while flatfooted.</em>  

<strong>042</strong>  
Fixed:  Temple+ 1.0.94  
<em>Stunned characters should be vulnerable to Sneak Attack. They are not.</em>  

<strong><span style="color: #000066">043</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Creatures with natural weapons do non-lethal damage when they charge. This includes the Juggernaut and the assorted boars.</span></em>  

<strong>044</strong>  
Confirmed  
<em>The Web spell incorrectly requires a saving throw every round a character is within the area. There should be a single save when the spell is cast or when they first enter the area. The web spell also does not provide cover as it should.</em>  

<strong>045</strong>  
Fixed: 5.5.0  
<em>Activating a bard's Inspire Courage in combat will cause the correct icon to appear, but the bonuses won't actually be applied to the character until the combat is over. If the ability is activated outside of combat, however, it will work during any subsequent combats you engage in. The bonuses should apply to all members of the party in range as soon as the ability is activated, whether in combat or out.</em>  

<strong>046</strong>  
Fixed: Co8 5.5.0  
<em>Suggestion (a 3rd level spell) allows the player to add any creature as an NPC to the party. This is the equivalent of Dominate Monster, which is a 9th level spell.</em>  

<strong>047</strong>  
Confirmed  
<em>PCs may occasionally pass though doors without opening them. If combat subsequently starts, the door may then become unopenable in combat mode, effectively trapping the PC on the other side of the door with the combatants.</em>  

<strong>048</strong>  
Confirmed  
<em>The ability damage icon occasionally appears when PCs have not sustained any ability damage.</em>  

<strong><span style="color: #99ffcc">049</span></strong>  
<span style="color: #99ffcc">Fixed Temple+ 1.0.75 (except staves; it applies to any item of type obj_t_generic with the OIF_NEEDS_SPELL flag)  
<em>The Silence spell does not prevent use of items that require verbal commands to use, like scrolls, wands and staves</em>.</span>  

<strong>050</strong>  
Fixed: Co8 7.3.0  
<em>You can sell a summoned shillelagh for a hefty sum, despite the fact that it vanishes when the spell is over. (So you can cast it over and over and keep selling it.)</em>  

<strong><span style="color: #000066">051</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Sometimes secret doors become undetectable/ladder icons wont appear for whole game afetr that.</span></em>  

<strong>052</strong>  
Cannot reproduce  
<em>A ftr X/caster Y is considered a caster X+Y by the game, resulting in unfillable spell slots.</em>  

<strong>053</strong>  
Cannot reproduce  
<em>Level advancement for restricted classes may be broken (ftr->monk could take no further monk lvls).</em>  

<strong>054</strong>  
Misreported  
<em>Multiclassing, ToEE fails to recog. feats/features of the new class, hampering feat selection, etc.</em>  

<strong>055</strong>  
Fixed: Co8 4.0.0  
<em>Martial Weapon Proficiency: All does not grey out any Martial Weapon Proficiency and does not enable Weapon Focus for Martial Weapons in that same levelup. But the feat does work after the levelup and Weapon Focus can be taken in future levelups.</em>  

<strong>056</strong>  
Confirmed  
<em>Dismissing NPCs after they die may result in nearby loot becoming unretrievable (happened at node guardian).</em>  

<strong><span style="color: #000066">057</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Greater Invisibility: NPCs get infinite AoOs any time a PC provokes an AoO from an NPC under the effect of the spell.</span></em>  

<strong>058</strong>  
Confirmed  
<em>Sometimes a condition occurs when PCs become hostile (after animating dead or struck by damage without an enemy in sight). This condition prevents accessing doors to change maps till the hostile state ends by triggering a random encounter.</em>  

<strong>059</strong>  
Irrelevent due to Humble NPCs  
<em>NPC still mark loot that they don't take as non-lootable post patch. ("The items affected in this way are coins, gems, jewelry, arrows & quarrels.")</em>  

<strong>060</strong>  
Fixed: Co8 7.3.0  
<em>Chest and barrels should not be marked as empty before you open them.</em>  

<strong>061</strong>  
Misreported  
<em>Locked door next to Zuggtmoy's throne leads nowhere. (unfinished area?)</em>  

<strong>062</strong>  
Confirmed  
<em>A condition occurs that Ranger/Rogues sometimes lose their first favored enemy and the leveling process is stuck when a second favored enemy is taken. (not easy to reproduce)</em>  

<strong>063</strong>  
Fixed: Co8 4.0.0  
<em>Barbarians STILL get movement penalties on wearing medium armor post patch 1.</em>  

<strong>064</strong>  
Misreported  
<em>Paladin Detect Evil doesn't seem to work all the time. **Clarification: when the paladin first activates this ability, nothing is reported. Only on the next round, after scanning a certain area for a full round, are evil creatures detected. This complies with the rules for Detect spells.</em>  

<strong>065</strong>  
Fixed: Co8 4.0.0  
<em>Stunning attacks for Monks can be used more often than possible: lvl 1 Monks can use 3X/day (should be 1).</em>  

<strong>066</strong>  
Confirmed  
<em>Track ability detects NPCs in the party.</em>  

<strong>067</strong>  
Fixed: Co8 4.0.0  
<em>Cleric domains (Trickery, Travel) giving class skills do not retain the skills (as class skills) past lvl 1.</em>  

<strong>068</strong>  
Confirmed  
<em>"Invisibility to Undead" affects humans as well - get a _2 attack bonus.</em>  

<strong>069</strong>  
Fixed: Co8 1.0.0 / Troika 2  
<em>Strength domain gives access to Cat's Grace (lvl 2 spell).</em>  

<strong>070</strong>  
Fixed: Troika 1  
<em>Lawful cleric w/ Law domain and Order's Wrath cannot craft Axiomatic weapons.</em>  

<strong><span style="color: #000066">071</span></strong>  
<span style="color: #000066">Fixed Temple+ 1.0.65</span>  
<em><span style="color: #000066">Cleric w/ Sun domain can use greater turning more than once a day (Clerics with sun domain are allowed to do this - in one of the posts in here the reason is stated).</span></em>  

<strong><span style="color: #000066">072</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">All healing spells (except for mass healing spells) should have range touch, however in ToEE this does not always work the way it should. Sometimes a cleric can be 5-6 meters away from the character he's healing.</span></em>  

<strong>073</strong>  
Confirmed  
<em>Evil clerics can cast Lantern Archon (a good aligned spell).</em>  

<strong>074</strong>  
Confirmed  
<em>Evil clerics of Obad-hai channel positive energy.</em>  

<strong><span style="color: #000066">075</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Charging wildshapes do not get their animal form attack.</span></em>  

<strong><span style="color: #000066">076</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">On combat rounds following a wildshape action, the druid's movement rate is reduced to 5. This is because the encumbrance of the player before shapeshifting is being calculated in seemingly. This affects my druid in every combat round where an enemy is present. Pressing "C" when no enemies are around the druid has a full movement. Happens even when druid not encumbered seemingly.</span></em>  

<strong>077</strong>  
Confirmed  
<em>NPCs will start sneaking when a player character starts to sneak.</em>  

<strong>078</strong>  
Confirmed  
<em>If a party member is sneaking, animal companions (black bear) are limited to five foot moves.</em>  

<strong>079</strong>  
Misreported  
<em>Druid gets only 1 attack in a form allowing multiple attacks.</em>  

<strong>080</strong>  
Misreported  
<em>Druids don't get Woodland stride (not implemented/not of real use).</em>  

<strong><span style="color: #000066">081</span></strong>  
<span style="color: #000066">Fixed Temple+ v1.0.78</span>  
<em><span style="color: #000066">Druids can still cast spells and use druid special abilities when wearing metal shields and bucklers.</span></em>  

<strong><span style="color: #000066">082</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Inspire Greatness: not available until lvl 10 (should be lvl 9). Multiple Inspire Greatness icons above character portrait (?).</span></em>  

<strong>083</strong>  
Fixed: Co8 5.0.2  
<em>Inspire Courage: does not improve to +2 at lvl 8. **Clarification: Inspire Courage never stops because the bard is considered to be continually singing until they do something that prevents singing (casting a spell, resting, falling unconcious, traveling overland) at which point it ends after 5 rounds, per the rules. Starting Inspire Courage counts as a standard action in-game.</em>  

<strong><span style="color: #000066">084</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Inspire Competence: works but shows wrong tab above portrait.</span></em>  

<strong><span style="color: #000066">085</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Fascinate never improves wrt number of creatures fascinated.</span></em>  

<strong>086</strong>  
Cannot reproduce  
<em>Bard songs (inspire courage, morale bonus) does not stack with Prayer (luck bonus).</em>  

<strong>087</strong>  
Confirmed  
<em>Aura of courage Icon sometimes not visible above player portraits (after resting or loading a game).</em>  

<strong>088</strong>  
Confirmed  
<em>Aura of courage Icon still visible even when Paladin is unconscious or dead.</em>  

<strong>089</strong>  
Confirmed  
<em>Aura of courage Icon still visible even if char are > 10' from Paladin.</em>  

<strong><span style="color: #000066">090</span></strong>  
<span style="color: #000066">Fixed Temple+ v1.0.78</span>  
<em><span style="color: #000066">Bracers of archery don't work correctly. They should give bow proficiency to such classes as wizards, sorcerers, clerics and druids, but they don't give it.</span></em>  

<strong>091</strong>  

<strong>092</strong>  
Fixed: Co8 4.0.0  
<em>Power attack if power attacking and fighting with two weapons, to-hit penalty should still apply to the off hand weapon, even if the bonus damage does not.</em>  

<strong>093</strong>  
Fixed: Co8 4.0.0  
<em>Power attack can be selected at Str 12.</em>  

<strong>094</strong>  
Fixed: Co8 4.0.0  
<em>Greater Spell Focus does not work.</em>  

<strong>095</strong>  
Fixed: Co8 4.0.0  
<em>Quick Draw is selectable even if +1 BAB requirement is not met.</em>  

<strong>096</strong>  
Cannot reproduce  
<em>Silent Spell feat isn't working.</em>  

<strong><span style="color: #000066">097</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">There is no ceiling (max 3) for number/power of enchantments put on crafted weapons. **Clarification: per the rules, you can add any number of enhancements to a weapon as long as the total plus value of all of them does not exceed +10.</span></em>  

<strong><span style="color: #000066">098</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Crafting: CTDs occur when the name string exceeds maximum parameters.</span></em>  

<strong>099</strong>  
Fixed: Co8 5.0.2  
<em>Crafted spell resistant armors do not have spell resistance.</em>  

<strong>100</strong>  
Fixed: Co8 5.0.2  
<em>Shocking Burst is listed as cold damage; Icy Burst is listed as negative energy damage.</em>  

<strong>101</strong>  
Fixed: Co8 4.0.0  
<em>Further enhancements cannot be added to already magical shields. Masterwork shields work fine though.</em>  

<strong>102</strong>  
Fixed: Co8 5.0.2  
<em>Clicking on Create button straightaway after selecting any already enchanted armor or shield gives it a +3 enhancement for free!</em>  

<strong>103</strong>  
Fixed: Co8 4.0.0  
<em>Incorrect XP requirement for applying enhancements to already magical items: E.g. to make a +2 long sword into +2 shock should cost S/B the cost of the +2 shock - cost of +2 (720 - 320) = 400 Xp. Instead, it is 80 XP. It is taking it as though it is a +1 enhancement (since your bumping it up by 1), instead of the value of the what your making minus the original value.</em>  

<strong>104</strong>  
Fixed: Co8 4.0.0  
<em>Widen spell doesn't work. It also only takes up a spell slot 1 level higher (not 3).</em>  

<strong>105</strong>  
Fixed: Co8 4.0.0  
<em>Heighten spell increases spell DC by one less than it should.</em>  

<strong>106</strong>  
Fixed: Co8 4.0.0  
<em>Skill focus: UMD is applied to Tumble.</em>  

<strong>107</strong>  
Fixed: Co8 4.0.0  
<em>Skill focus: Perform does nothing.</em>  

<strong>108</strong>  
Confirmed  
<em>Shopkeepers repeat their barter lines when the barter screen opens</em>.  

<strong>109</strong>  
Misreported  
<em>Combat Reflexes should allow AoO even when flatfooted.</em>  

<strong>110</strong>  
Fixed: Co8 4.0.0  
<em>Extend Spell does not work correctly. An extended spell may show 20/20 instead of 10/10 when cast initially but this drops to 9/10 after the first round.</em>  

<strong>111</strong>  
Fixed: Co8 5.0.2  
<em>Spontaneous casters have their no. of spells castable decremented if they cast a spell known in their spont. caster class, regardless of source (ie sorceror who knows fireball using a wand of fireballs has lvl 3 spells castable decremented with each use. Same goes for casting spells from another class, ie: Bard/Sorc, Druid/Bard). May still be present with wands.</em>  

<strong>112</strong>  
Fixed: Co8 4.0.0  
<em>If you edit a metamagic spell to remove the metamagic feat, the spell disappears and is replaced with a copy of the spell prior to it on the spell list.</em>  

<strong>113</strong>  
Confirmed  
<em>For Sorcs: exchanging ray of enfeeblement for grease results in having an extra copy of enlarge person - seems to hold true for all spell replacement.</em>  

<strong>114</strong>  
Confirmed  
<em>Extended cleric spells converted to heals do not remove the spell from memory.</em>  

<strong><span style="color: #000066">115</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Spells with secondary selection (spells requiring selection of a subtype) do not function properly when implemented as wands/scrolls. Such spells include, but may not be limited to: endure elements, summon monster (x), restoration spells, etc.</span></em>  

<strong><span style="color: #000066">116</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Miscasting spells loses 2 spells instead of 1 for Sorcs and Bards.</span></em>  

<strong>117</strong>  
Unconfirmed  
<em>When casting Dismissal to interrupt an enemy spellcaster (for instance, a salamander) through Ready vs. Spell, the enemy spell still goes off even if the enemy is Dismissed.</em>  

<strong>118</strong>  
Confirmed  
<em>Spell-like abilities (salamander's fireball) are counterspellable.</em>  

<strong>119</strong>  
Fixed:  Temple+ 1.0.94  
<em>The interaction of freedom of movement and hold person is bugged. Freedom of movement correctly allows you to take actions while held. However, you still have the condition "held" and attempt Will saves every round to break free; on the round that you succeed, you are unable to act. So, you get actions if you fail the save; when you pass, you lose your turn and are rid of the hold.</em>  

<strong>120</strong>  

<strong>121</strong>  
Misreported  
<em>No divination spells for 4th or 5th level. No illusion spells for 0 and 5th level. Transmuter also lacks 3rd level transmutation spells. (is CR).</em>  

<strong>122</strong>  
Fixed: Co8 4.0.0  
<em>Specialist spellcasters who level have their specialist spell lists shifted to regular slots...Specialist Wizard : spell list changes order so wrong "bonus" spell appears. Simply going in and out of spell selection in the inventory seems to mess up spells for specialist wizards. The specialized spell jumps a slot, sometimes two leaving the slot filled with a spell from a different school. While testing I found all spells would stay in their place sometimes, or just one level of spells would stay in place, although I'm not sure why. Most of the time it seems to switch the spells around.</em>  

<strong><span style="color: #000066">123</span></strong>  
<span style="color: #000066">Fixed Temple+ (will now drop on floor)</span>  
<em><span style="color: #000066">Scribing when pack completely full - no scroll scribed. That spell remain unscribable on repeat attempts . The item seems to be going into an unreachable slot.</span></em>  

<strong>124</strong>  
Fixed:  Temple+ 1.0.94  
<em>You can reattempt to copy a scroll which you failed the first time by failing to copy another scroll and then going back to the first one (new scroll flagged as Invalid).</em>  

<strong>125</strong>  
Confirmed  
<em>Call lightning: once resisted by SR, cannot damage target that resisted (even if successive checks fail).</em>  

<strong>126</strong>  
Confirmed  
<em>Charm person: acts like Dominate (should not make your allies attack you, even w/ AoO) Attacked creatures do not receive a +5 bonus for Will save Vs Charm Person . (?)enemies do not check for another save to break the charm.</em>  

<strong>127</strong>  
Cannot reproduce  
<em>Clairvoyance: once cast, when party moves the automap does not reflect the party's movements.</em>  

<strong>128</strong>  
Fixed: Co8 3.0.0  
<em>Daze: checks for size instead of hit dice as criteria.</em>  

<strong>129</strong>  
Misreported  
<em>Death Ward: does not seem to work vs. Slay Living.</em>  

<strong>130</strong>  
Confirmed  
<em>Detect secret doors: not working (seems that many detect spells are problematic).</em>  

<strong>131</strong>  
Fixed Co8 3.0.0  
<em>Dismissal: works against non-outsiders/non-undead (dismissed Paida).</em>  

<strong><span style="color: #000066">132</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Divine Power: spell AB bonus does not stack with weapon enhancements.</span></em>  

<strong>133</strong>  
Unconfirmed  
<em>Doom: when cast by enemy casters stacks with itself.</em>  

<strong>134</strong>  
Confirmed  
<em>Spell permanency: Enlarge Person: if cast by NPC on a party member in combat, becomes permanent.</em>  

<strong><span style="color: #000066">135</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Enlarge person: does not increase weapon damage IE a longsword should move up from 1d8 to 2d6 damage.</span></em>  

<strong>136</strong>  
Fixed: Co8 5.7.0  
<em>Enlarge Person: When it wears off, characters who equipped large weapons 1H while enlarged still wield them this way.</em>  

<strong>137</strong>  
Fixed: Co8 5.0.2  
<em>Enlarge Person: Weapon reach does not increase.</em>  

<strong>138</strong>  
Fixed: Temple+ v1.0.96
<em>Enlarge Person: Stacks with Righteous Might, resulting in a character model two size categories larger than normal.</em>  

<strong><span style="color: #000066">139</span></strong>  
<span style="color: #000066">Fixed: Co8 4.0.0 / Co8 5.0.2 / Temple+</span>  
<em><span style="color: #000066">Entangle/Web/Grease: enemies never/seldom attempt to break free.</span></em>  

<strong>140</strong>  
Confirmed  
<em>Gaseous Form: target can still perform melee attacks ; Characters had no problem attacking while in gaseous form, but the spell expired as soon as they did so. The spell also expires as soon as they are hit by an attack.</em>  

<strong>141</strong>  
Fixed: Co8 3.0.0  
<em>Goodberries: stay in your inventory after use, each character can still only "USE" one a day , but they can use it on somebody else.</em>  

<strong>142</strong>  
Confirmed  
<em>Grease: trips the untrippable.</em>  

<strong><span style="color: #000066">143</span></strong>  
<span style="color: #000066">Fixed Temple+</span>  
<em><span style="color: #000066">Grease: doesn't check free action or ring of free action.</span></em>  

<strong>144</strong>  
Cannot reproduce  
<em>Grease: may have odd effects when cast over 2 rooms affecting NPCs only (marking as CNR unless someone can specify what the exact bug is).</em>  

<strong>145</strong>  
Cannot reproduce  
<em>Greater Invisibility: duration when casting from a wand lasts for 1 round. </em>  

<strong>146</strong>  
Confirmed  
<em>Greater Invisibility: Bonus to attack effect stack.</em>  

<strong>147</strong>  
Fixed: Co8 3.0.0  
<em>Guidance: spell duration is 6 minutes (should be 1 min).</em>  

<strong>148</strong>  
Confirmed  
<em>Gust of Wind: does temporary stun opponents but they don't appear "knocked over" graphic wise, Creatures dont fall over till the end of battle even though dead. Small creatures such as goblins knocked over but sometimes bandits not knocked over.</em>  

<strong><span style="color: #000066">149</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">Color spray: see 148 description.</span></em>  

<strong><span style="color: #000066">150</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">Haste: Stacks when cast 2 times on same character (not targeting same character with 1 spell)(Slow may be similarly bugged as well).</span></em>  

<strong>151</strong>  
Fixed: Co8 3.0.0  
<em>Ice Storm: lasts for 2 rounds (not 1) but deals damage once.</em>  

<strong>152</strong>  
Misreported  
<em>Invisibility: not giving any advantage save AC and initial bonus to hit.</em>  

<strong>153</strong>  
Confirmed  
<em>Invisibility: Status not affected by invisibility purge.</em>  

<strong>154</strong>  
Confirmed  
<em>Invisibility: Use of wands does not deactivate.</em>  

<strong>155</strong>  
Misreported  
<em>Invisibility: Erratic status when initiating dialogue.</em>  

<strong>156</strong>  
Confirmed  
<em>Invisibility Sphere: causes permanent invisibility for some party members on changing maps, graphics-wise and gameplay-wise.</em>  

<strong>157</strong>  
Fixed Temple+ v1.0.83  
<em>Magic Circle vs Evil: No +2 AC bonus for those within its 10' radius against evil creatures.</em>  

<strong>158</strong>  

<strong>159</strong>  
Unconfirmed  
<em>Magic Circle vs Evil: Intermittent invulnerability also reported from non-summoned creatures.</em>  

<strong><span style="color: #000066">160</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">Mind Fog: incorrectly rolling vs. fortitude. Saves not implemented (targets always get -10 will saves).</span></em>  

<strong>161</strong>  
Fixed: Temple+ 1.0.95  
<em>Magic Missile: can't hit mirror images.</em>  

<strong>162</strong>  
Fixed: Co8 3.0.0  
<em>Mordekainen's Faithful Hound: they become permanent.</em>  

<strong>163</strong>  
Fixed: Co8 3.0.0  
<em>Produce Flame: maximum bonus damage should be capped at +5.</em>  

<strong>164 </strong>  
Unconfirmed  
<em>Protection From Evil: sometimes makes characters invulnerable to non-summoned creatures.</em>  

<strong>165</strong>  
Confirmed  
<em>Protection From Evil: Should only work vs natural attacks. Protection From Evil: Should not stop Balor's weapons.</em>  

<strong>166</strong>  

<strong>167 </strong>  
Unconfirmed  
<em>Protection From Evil: Should be cancelled once protected player attacks a summoned creature.</em>  

<strong>168</strong>  
Fixed: Co8 4.0.0  
<em>Raise dead and con  

1. Humans, Half-Orcs, Half-Elves, and Halflings all consistently receive -2 reduction in CON upon being raised.  

2. Dwarves and Gnomes both consistently receive 0 reduction in CON upon being raised. (Both have +2 Constitution racial trait.)  

3. Elves consistently receive -4 reduction in CON upon being raised. (Elves have -2 Consitution racial trait.)  

(Note re Elves: if CON reduced to below 0 via repeated raisings, number reduced jumps higher and CON goes into negative numbers. e.g., tested on pre-generated PC elf Malee, starting CON 8. First Raise Dead reduced CON to 4; Second Raise Dead reduced CON to -3.)</em>  

<strong>169</strong>  
Cannot reproduce  
<em>Raise Dead: raised characters sometimes only have Dex 1.</em>  

<strong>170</strong>  
<span style="color: #000066">Fixed Temple+ v1.0.83</span>  
<em>Rays of Enfeeblement: cannot be empowered.</em>  

<strong>171</strong>  
Fixed: Temple+ 1.0.99  
<em>Rays of Enfeeblement: should not stack. C. Also confirmed in the rules.</em>  

<strong>172</strong>  
Fixed: Co8 7.5.0  
<em>Rays of Enfeeblement: Weapon Focus (Ray) gives no AB bonus.</em>  

<strong>173</strong>  
Cannot reproduce.  
<em>Rays of Enfeeblement: Point Blank Shot feat gives no bonus either. This has either been fixed or misreported</em>  

<strong>174</strong>  
Misreported  
<em>Remove Fear: doesn't work against Balor/Zuggi fear. NAB as the spell does not work in that manner.</em>  

<strong>175</strong>  
Confirmed  
<em>Righteous Might: penalizes the character twice for the size (-1 spell and -1 size).</em>  

<strong>176</strong>  
Confirmed  
<em>Righteous Might: does not give +4 natural AC bonus.</em>  

<strong>177</strong>  
Fixed: Co8 5.0.2  
<em>Righteous Might: does not give longer reach.</em>  

<strong>178</strong>  
Confirmed  
<em>Righteous Might: gives +1 to hit.</em>  

<strong><span style="color: #000066">179</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">Shocking Grasp: damage deals d8/lvl up to 5d8 (should be d6/lvl up to 5D6).</span></em>  

<strong><span style="color: #000066">180</span></strong>  
<span style="color: #000066">Fixed: Co8 4.0.0 / Temple+</span>  
<em><span style="color: #000066">Sleet Storm: a PC who gets caught and slips, will get AoOed infinitely by an enemy, upon standing.</span></em>  

<strong>181</strong>  
Fixed: Co8 5.0.0  
<em>Spiritual Weapon: does not bypass DR (I confirmed this after second patch on falrinth. Still a bug as of co83.0.1.)</em>  

<strong><strong>182</strong></strong>  
Confirmed / Fixed: Co8 4.0.0 partial.  
<em>Spiritual Weapon: AB not correctly implemented.</em>  

<strong>183</strong>  
Confirmed  
<em>Stinking Cloud: monsters do not exit cloud.</em>  

<strong>184</strong>  
<span style="color: #000066">Fixed Temple+</span>    
<em>Stinking Cloud: Nauseated creatures still make Attacks of opportunity but not normal attacks.</em>  

<strong>185</strong>  
Confirmed  
<em>Stinking Cloud: Sometimes killed creatures still make saving throws for stinking cloud.</em>  

<strong>186</strong>  
Unconfirmed  
<em>Web: Permanent Web upon failing last check.</em>  

<strong>187</strong>  
Confirmed  
Essentially a duplicate of 037  

<em>Web: monsters who fail the save can continue to move if their final placement takes them outside the area of effect of the spell. **Clarification: Monsters failing a save while moving through a web are only held at the end of the move, not the beginning. If their move ends outside the spell area, they are not webbed at all. Also applies to Entangle.</em>  

<strong>188</strong>  
Cannot reproduce  
<em>Cannot be scribed into spellbook: Summon Monster 1.</em>  

<strong>189</strong>  
Fixed: Co8 1.0.0  
<em>Cannot be scribed into spellbook: Resist Energy.</em>  

<strong>190</strong>  
Fixed: Co8 3.0.0  
<em>Cannot be scribed into spellbook: Protection vs. Energy.</em>  

<strong>191</strong>  
Fixed: Co8 1.0.0  
<em>Cannot be scribed into spellbook: Wind Wall.</em>  

<strong>192</strong>  
Fixed: Co8 1.0.0  
<em>Cannot be scribed into spellbook: Animate Dead.</em>  

<strong>193</strong>  
Fixed: Co8 1.0.0  
<em>Cannot be scribed into spellbook: Bestow Curse.</em>  

<strong>194</strong>  
Fixed: Co8 1.0.0  
<em>Cannot be scribed into spellbook: Greater Invisibility.</em>  

<strong>195</strong>  
Fixed: Co8 1.0.0  
<em>Cannot be scribed into spellbook: Contagion.</em>  

<strong>196</strong>  
Fixed: Co8 3.0.0  
<em>Cannot be scribed into spellbook: Animal Growth.</em>  

<strong>197</strong>  
Fixed: Co8 3.0.0  
<em>Cannot be scribed into spellbook: Blight.</em>  

<strong>198</strong>  
Fixed: Co8 1.0.0  
<em>Cannot be scribed into spellbook: Dismissal.</em>  

<strong>199</strong>  
Cannot reproduce  
<em>Order's Wrath has no spell prerequisites for crafting.</em>  

<strong>200</strong>  
Fixed: Co8 3.0.0  
<em>Neutralize Poison has no spell prerequisites for crafting.</em>  

<strong>201</strong>  
Fixed: Troika 1  
<em>Fireball scribed by 5th level wizard produces a 5th level fireball spell.</em>  

<strong>202 </strong>  
Confirmed  
<em>Scribed spells sometimes use caster level and sometimes use lowest casting level (should be only the latter).</em>  

<strong>203</strong>  
Fixed: Co8 3.0.0  
<em>Unscribable to scrolls: Ice Storm.</em>  

<strong>204</strong>  
Fixed: Co8 3.0.0  
<em>Unscribable to scrolls: Protection from Law.</em>  

<strong>205</strong>  
Fixed: Co8 3.0.0  
<em>Unscribable to scrolls: Identify.</em>  

<strong>206</strong>  
Fixed: Co8 1.0.0  
<em>Wand of Blindness/Deafness has no crafting spell prerequisite.</em>  

<strong>207</strong>  

<strong>208</strong>  
Confirmed  
<em>Evil priests are prevented from casting Magic Circle Against Good, even if they do not have the evil domain. I am not sure whether this is in line with 3rd edition rules or not. In any case if it is meant to be a restriction the same evil priest can simply scribe magic circle against evil onto a scroll. Apparently there is no prohibition making magical items with restricted spells! Somehow, re able to scibe them, though.</em>  

<strong><span style="color: #000066">209</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">Calm Emotions: permanent particle effect.</span></em>  

<strong>210</strong>  
Fixed: Co8 7.0.0  
<em>Good Hope can leave particle effect on character permanently.</em>  

<strong><span style="color: #000066">211</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">Inspire Greatness leaves motes above character heads.</span></em>  

<strong>212</strong>  
Unconfirmed  
<em>Falrinth's Ghoul Touch is permanent.</em>  

<strong>213</strong>  
Unconfirmed  
<em>Falrinth's Silence is permanent.</em>  

<strong>214</strong>  
Unconfirmed  
<em>Falrinth's Grease is permanent.</em>  

<strong>215</strong>  
Unconfirmed  
<em>Falrinth's Charm Person is permanent.</em>  

<strong>216</strong>  
Misreported  
<em>Meld Stone to Earth causes 0 movement for afflicted chars in next fight (permanent?). **Clarification: Meld into Stone has a very long duration. As with all effects that hinder movement, PCs are able to move normally during exploration (even if paralyzed, stoned, whatever) but as soon as combat begins, the effect affects their movement. Casters will have to stop concentration to end the spell (and regain movement). May still exist in the form of generic spell permanency.</em>  

<strong>217</strong>  
Unconfirmed  
<em>Wind Wall is permanent. Enemies have to make concealment checks when using ranged weapons long after the spell has ended. (the spell animation does not remain.) </em>  

<strong>218</strong>  
Unconfirmed  
<em>Strength increase from Death Knell is permanent.</em>  

<strong>219</strong>  
Confirmed  
<em>Lesser Globe of Invulnerability effect is permanent for Falrinth.</em>  

<strong>220</strong>  
Unconfirmed  
<em>Ghoul Touch effect does not wear off.</em>  

<strong>221</strong>  
Unconfirmed  
<em>Invisibility still permanent post patch (cast by Zaxis).</em>  

<strong>222</strong>  
Unconfirmed  
<em>Spike Growth is still reported as permanent post patch.</em>  

<strong>223</strong>  

<strong>224</strong>  
Unconfirmed  
<em>Ice Storm permanent visuals if cast from a screen or two away (no combat initiation).</em>  

<strong>225</strong>  
Fixed: Co8 4.0.0  
<em>If a skill is a class skill to ANY of your classes, the max you can raise it is char level + 3 even when raising it cross-class. Instead of allowing a Rog1/Clr1 to raise Hide to 5, the game allows me to spend a total of 5 points, 4->4.5 (4 spent as Rogue, 1 spent as Cleric) or 0->2.5 (0 spent as Rogue, 5 spent as Cleric).</em>  

<strong>226</strong>  
Fixed: Co8 4.0.0  
<em>If leveling increases your Int enough to get an additional skill point (that level), you don't get it.</em>  

<strong>227</strong>  
Fixed: Co8 4.0.0  
<em>If you level up under the influence of an Int booster you get extra skill point(s).</em>  

<strong>228</strong>  
Confirmed  
<em>Searching for secret doors is DC 0.</em>  

<strong>229</strong>  
Fixed: Co8 5.0.2  
<em>Spell stat gain and Artifact stat gain: no bonus spells added for WIS & INT >18.</em>  

<strong>230</strong>  
Confirmed  
<em>Negative Dex penalties not applied correctly with certain armors (Hedrack's plate or full plate +1) and Dex modif of -1 gives +1 to AC; (Chainmail +1) and Dex modif of -2, -3, -4 gives +2 to AC.</em>  

<strong>231</strong>  
Fixed: Co8 3.0.0  
<em>MW light Xbow unusable by halflings due to wrong size entry. Wonnilon's repeating crossbow has the same problem.</em>  

<strong>232</strong>  
Fixed: Co8 3.0.0  
<em>Dagger of Venom is worth only 1gp.</em>  

<strong>233</strong>  
Fixed: Co8 3.0.0  
<em>Some items have their price/weights/magic flags listed very wrong (We need to specify each one of these).</em>  

<strong>234</strong>  
Fixed: Troika 2  
<em>Dust of Disappearance has no creation cost (0 xp, 0 gold).</em>  

<strong>235</strong>  
Fixed: Co8 3.0.0  
<em>Item rewards from Black Jay for his wife's ring still need to be identified.</em>  

<strong>236</strong>  
Fixed: Co8 3.0.0  
<em>Holy Sword +1 gives +3 to attack (Melany's dowry sword).</em>  

<strong>237</strong>  
Fixed: Co8 3.0.0  
<em>Demons summoned by the four gems seem to be permanent for most people.</em>  

<strong>238</strong>  
Fixed: Co8 3.0.0  
<em>Javelins are two-handed weapons and they shouldn't be.</em>  

<strong>239</strong>  
Confirmed  
<em>Halfling siangham is not included in exotic weapon proficiency/weapon focus/weapon specialization feats (no regular sianghams in the game).</em>  

<strong>240</strong>  
Fixed: Co8 3.0.0  
<em>Monks are not proficient with halfling sianghams.</em>  

<strong>241</strong>  
Fixed: Co8 3.0.0  
<em>There are very limited sling stones to be found and merchants don't restock them.</em>  

<strong>242</strong>  
Fixed: Co8 3.0.4  
<em>No Fireball scrolls found in the game (necessary for destroying Golden Skull).</em>  

<strong>243</strong>  
Fixed: Co8 4.0.0  
<em>No bard instruments sold in the game.</em>  

<strong>244</strong>  
Fixed: unknown  
<em>Potion description says they weigh 1 pound, but they actually weigh 0.</em>  

<strong>245</strong>  
Fixed: Troika 2  
<em>Amulet of Mighty Fists only gives a bonus to hit, and not to damage as it should.</em>  

<strong>246</strong>  
Fixed: Troika 1  
<em>Crafting a wand of Magic Missile w/ lvl 5 wiz creates a wand that can cast 6 missiles per cast.</em>  

<strong>247</strong>  
Fixed: Troika 1  
<em>Someone with a wizard created a wand of fireballs w/ save DC 11. Min. for a 3rd lvl spell is 14.</em>  

<strong><span style="color: #000066">248</span></strong>  
<span style="color: #000066">Essentially a duplicate of 115  
Fixed: Temple+</span>  
<em><span style="color: #000066">Wands of Summon Monster: Cannot select monster you want to summon. After casting a regular summon monster spell, that becomes the default monster for a wand. Applies to scribed scrolls of summon monster as well.</span></em>  


<strong>249</strong>  

<strong>250</strong>  
Fixed: Co8 3.0.0 (suboptimal fix)  
<em>Rope of entanglement doesn't work.</em>  


<strong>251</strong>  
Fixed: Co8 3.0.0  
<em>Oohlgrist's emerald belt is magical but does nothing and needs to be reidentified upon reloading.</em>  

<strong>252</strong>  
Fixed: Co8 3.0.0  
<em>Chime of opening not working.</em>  

<strong>253</strong>  
Fixed: Co8 3.0.0  
<em>Potion of Heroism does not work.</em>  

<strong>254</strong>  
Fixed: Co8 4.0.0  
<em>Potion of Superheroism does not work.</em>  

<strong>255</strong>  
Fixed: Co8 3.0.0  
<em>Javelin of lightning cannot cast Lightning Bolt as described.</em>  

<strong>256</strong>  
Fixed: Troika 2  
<em>Bracers stack (same inventory space)(effect of Archery and Armor bracers also stack).</em>  

<strong>257</strong>  
Confirmed  
<em>Multiple Amulets of Natural Armor can occupy the same slot but their effects do not stack.</em>  

<strong>258</strong>  
Confirmed  
<em>All the Cure spells occasionally heal 1 hp. The bonus from caster level and dice seems to be applied to the maximum, but not to the minimum.</em>  

<strong>259</strong>  
Fixed: Co8 5.5.0  
<em>Wonnilon's repeating XBow still needs reloading like regular Xbow.</em>  

<strong>260</strong>  
Confirmed  
<em>Magic Weapon on Lareth's Staff of Striking gives Enhancement Bonus +200 (or 213).</em>  

<strong>261</strong>  
Fixed: Co8 5.5.0  
<em>Sickle is selectable as a Weapon Proficiency/Focus but sickle is not coded as an item at all in the game.</em>  

<strong>262</strong>  
Fixed: Co8 3.0.0  
<em>Masterwork Guisarme has most of its fields coded as Masterwork Battleaxe.</em>  

<strong>263</strong>  
Fixed: Co8 3.0.0  
<em>Jaer's Spheres of Fire: Not transferred to PCs as per dialogue.</em>  

<strong><span style="color: #000066">264</span></strong>  
<span style="color: #000066">Fixed: Troika 2</span>  
<em><span style="color: #000066">Jaer's Spheres of Fire: defaults to a melee weapon instead of ranged on single attack.</span></em>  

<strong><span style="color: #000066">265</span></strong>  
<span style="color: #000066">Fixed: Troika 2</span>  
<em><span style="color: #000066">Jaer's Spheres of Fire: incorrect damage values in long description.mes.</span></em>  

<strong>266</strong>  
Confirmed  
<em>The Chain Lightning wand found in falrinth chest 2 remains buggy. Wand seems to give proper number of targets as indicated but actual number of targets may not follow 3.5e rules strictly.</em>  

<strong><span style="color: #000066">267</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">Necklace of Prayer Beads doesn't work.</span></em>  

<strong>268</strong>  
Confirmed  
<em>Spugnoir doesn't get 2 new spells per level, nor do his skills ever increase.</em>  

<strong>269</strong>  
<em>Confirmed  
Meleny doesn't get a feat at 3rd level.</em>  

<strong>270</strong>  

<strong>271</strong>  

<strong>272</strong>  
Fixed: Co8 5.0.0  
<em>Groaning Spirit taking full damage from weapons despite incorporeality.</em>  

<strong>273</strong>  
Fixed: Co8 3.0.3  
<em>Will o' the Wisps spell immunity not working.</em>  

<strong>274</strong>  
Fixed: Temple+ 1.0.98  
<em>Snake venom (moathouse viper) is supposed to deal Con damage, but it deals Str damage.</em>  

<strong>275</strong>  
Fixed: Temple+ 1.0.94  
<em>Hydras have one AoO per round. It should be one per head.</em>  

<strong>276</strong>  
Fixed: Co8 5.0.0  
<em>Ettins apply half of Str bonus damage to off-hand attacks (should be full, as per Mon. Man.).</em>  

<strong>277</strong>  
Fixed: Co8 7.3.0  
<em>Lantern Archons (Summon Monster 4) are supposed to use ranged touch attacks. Instead, they attack normally (with a Strength penalty too) making them far too weak.</em>  

<strong>278 </strong>  
Unconfirmed  
<em>Iuz's AI broken wrt characters w/mirror image.</em>  

<strong><span style="color: #000066">279</span></strong>  
<span style="color: #000066">Fixed: Troika 1</span>  
<em><span style="color: #000066">Monsters (Lamia) and wildshaped druid-bears have penalties on damage for no reason. (ie 1d8-4 damage)</span></em>  

<strong><span style="color: #000066">280</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">Elementals that are summoned by enemy spellcasters are considered enemies of the spellcasters who summoned them.</span></em>  

<strong>281</strong>  
Misreported  
<em>Sargen (a wizard) has no spells. **Clarification: not a bug. Sargen has no spells in the PnP module.</em>  

<strong>282</strong>  
Fixed: Co8 5.9.0  
<em>Ashrem (a cleric) has no domains.</em>  

<strong>283</strong>  
Misreported  
<em>Monsters cast Bull's Strength on the party.</em>  

<strong>284</strong>  
Misreported  
<em>Smigmal will be permanently invisible (undispellable) if you let her go the first time, then come back. NAB as she uses dust of disappearance.</em>  

<strong>285</strong>  
Confirmed  
<em>Trolls sometimes become unkillable. A 2nd visit to an unkilled troll results in the 1st attack taking a long time to complete and the 2nd attack never happens leaving you stuck. This happens to ogres as well if you leave them unconscious the first time. Also to werewolves. Maybe also in other cases.</em>  

<strong>286 </strong>  
Fixed: Co8 5.0.0  
<em>Spiders require a Conc check to cast Web. **Clarification: All monsters with special abilities that are also spells are required to make Concentration checks by the engine. In Co8 5.0 this was fixed by giving all monsters with abilities that shouldn't require Concentration checks Concentration scores high enough to make failing check impossible.</em>  

<strong>287</strong>  
Fixed: Co8 3.0.3  
<em>Skels/Zombs have no immunity to Tasha's HL.</em>  

<strong>288</strong>  
Fixed: Co8 5.0.0  
<em>Terjon and NE vignette acolyte receive +20 to Will save from racial bonus.</em>  

<strong>289</strong>  
Confirmed  
<em>Bugged hostile state/conversation with Belsornig. Often he goes through the dialog, hires you, and then the juggernaught goes hostile. One time I charmed him during battle and killed his minions and then he went into the dialog, and afterwards I was unable to speak to him.</em>  

<strong>290</strong>  
Fixed: Co8 5.0.1  
<em>After recruited and released, Otis no longer sells masterwork items.</em>  

<strong>291</strong>  
Fixed: Co8 5.0.1  
<em>After recruited and released Burne doesn't sell his stock of scrolls.</em>  

<strong>292</strong>  
Unconfirmed  
<em>If a scared/turned enemy finds an exit to run out of you never see him again and are stuck there hitting the space bar.</em>  

<strong>293</strong>  
Confirmed  
<em>Zert could not attack any enemies (at least in the moat house) unless he chose Full Attack. Erratically reproducible.</em>  

<strong><span style="color: #000066">294</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">Casting Mass Cure on party makes Otis hostile(?). The spell has also been reported to make other NPCs hostile.</span></em>  

<strong>295</strong>  
Fixed: Troika 2 / Co8 3.0.0 / Co8 5.0.1  
<em>Paida becomes unfriendly after being rescued and later hostile.</em>  

<strong>296</strong>  
Misreported  
<em>Break Enchantment cast on Dala is a hostile effect.</em>  

<strong>297</strong>  
Unconfirmed  
<em>After "Raise Dead", NPCs do not act like party members but have party member dialog options.</em>  

<strong>298</strong>  
Fixed: Co8 3.0.0  
<em>Courier from lord wizard Sargen wont talk to me.</em>  

<strong>299</strong>  
Unconfirmed  
<em>Killing party members (NPCs) to make room for Lareth causes Lareth to go hostile, botching the quest.</em>  

<strong>300</strong>  

<strong>301</strong>  

<strong>302</strong>  
Fixed: Co8 3.0.0  
<em>Gem summoned demons often do nothing in combat.</em>  

<strong>303</strong>  
Confirmed  
<em>Scorpp is able to wear human size armor.</em>  

<strong>304</strong>  
Fixed: Co8 3.0.0  
<em>Scorpp wields xbow instead of club.</em>  

<strong>305</strong>  
Confirmed  
<em>Sometimes spells show as black in radial menu even when they are useable.</em>  

<strong>306</strong>  
Fixed: Co8 4.0.0  
<em>Longspear should be a simple weapon, not martial.</em>  

<strong>307</strong>  
Misreported  
<em>Rogues should get all simple weapon feats. NAB because longspear not counted as an actual simple weapon so marking as NAB to reduce confusion.</em>  

<strong>308</strong>  
Fixed: Co8 5.0.2  
<em>Armor which is already enchanted is not further enchantable.</em>  

<strong><span style="color: #000066">309</span></strong>  
<span style="color: #000066">Fixed: Troika 1</span>  
<em><span style="color: #000066">Spells of the conjuration school should not allow for spell resistance.</span></em>  

<strong>310</strong>  
Confirmed  
<em>NPC rogues cannot search (e.g., for secret doors) or pickpocket other characters. NPCs are unable to go through door icons to new areas, open chests, or loot bodies for the party.</em>  

<strong>311</strong>  

<strong>312</strong>  
Fixed: Co8 5.0.1  
<em>Cuthbert still not responding properly if Iuz already killed.</em>  

<strong>313</strong>  
Confirmed  
<em>Sometimes in large battles, creatures turn on their own members (Jackalweres fight Jackals, Zert fights Elmo, etc).</em>  

<strong>314</strong>  

<strong>315</strong>  
Irrelevent due to Humble NPCs  
<em>Coin types which the NPC did not originally have are transferrable.</em>  

<strong>316</strong>  
Fixed: Co8 ???  
<em>Summoned demons (eg Balor) still have power gems in their inventory when they die.</em>  

<strong>317</strong>  
Fixed: Co8 3.0.0  
<em>Thrommel attaches himself like a charmed creature to the party when the party already has max followers.</em>  

<strong><span style="color: #000066">318</span></strong>  
<span style="color: #000066">Fixed: Troika 1</span>  
<em><span style="color: #000066">I could tell Romag I already took care of the giant snake in the banquet hall even if I didn't.</span></em>  

<strong>319</strong>  
Fixed: Co8 5.9.0  
<em>Quest items are not given if your inventory is full.</em>  

<strong>320</strong>  
Confirmed  
<em>Black Jay's dying sheep quest will be broken if you talk to Corl and let him go home before getting the quest.</em>  

<strong>321</strong>  
Fixed: Co8 3.0.0  
<em>Exposing the spies in the trading post doesn't give 200 gp.</em>  

<strong>322</strong>  
Cannot reproduce  
<em>After visiting the ToEE, upon meeting Rentsch he behaves as if he knows you even if he doesn't, and options to complete the Wat quest are available.</em>  

<strong>323</strong>  
Confirmed  
<em>Drinking Contest in Hommlet allows use of two or more characters in a row.</em>  

<strong>324</strong>  
Confirmed  
<em>Tolub brawl fight: He sometimes falls unconscious (instead of giving up), allowing you to loot him. If allowed to heal, reinitiates same dialogue as before - branded cheater if fail to down him in one hit. Another character can take the first character's place. **Clarification: caused by brawling Tolub till his hps are EXACTLY zero. Fight result does not register and you are allowed to rebrawl him with odd consequences</em>  

<strong>325</strong>  
Fixed: Co8 5.5.0  
<em>The eye of the tiger quest fight with Tolub is bugged. 50% of the time he yells cheater and ends the quest regardless of what I do.</em>  

<strong>326</strong>  
Fixed: Co8 3.0.0  
<em>After completing Allrem's second quest with the violent option, I did not get the third quest.</em>  

<strong>327</strong>  
Fixed: Co8 5.0.0  
<em>If you finish a subtemple leader's quests, but don't go to the Greater Temple right away, the game will assume that when you do get down there you are in the company of the first priest. This produces incoherent dialog. It's particularly bad if you do Belsornig's quests last, since he doesn't accompany you down to the Greater Temple himself.</em>  

<strong><span style="color: #000066">328</span></strong>  
<span style="color: #000066">Fixed: Troika 2</span>  
<em><span style="color: #000066">Romag's 3rd quest allows acknowledgement of killing Belsornig even if you had not done so.</span></em>  

<strong><span style="color: #000066">329 </span></strong>  
<span style="color: #000066">Fixed: Troika 2</span>  
<em><span style="color: #000066">Valden not awarding wooden spiked shields for Paida's rescue.</span></em>  

<strong><span style="color: #000066">330</span></strong>  
<span style="color: #000066">Fixed: Troika 2</span>  
<em><span style="color: #000066">In Hedrack's dialogue character's name appears as %pcname%.</span></em>  

<strong>331 </strong>  
Fixed: Co8 3.0.0  
<em>The "Thief" quest in Nulb is never awarded.</em>  

<strong>332</strong>  
Fixed: Co8 3.0.0  
<em>The teamster's dialogue does not figure in making the traders' courier easier to identify and to complete the quest.</em>  

<strong>333</strong>  
Fixed: Troika 2  
<em>Large weapons equippable as offhand weapons by right clicking.</em>  

<strong>334</strong>  
Misreported  
<em>Loading a pre-patch saved game turns my +2 Spear into a door. Also, door listed as a creature killed. **Clarification: Not really a bug, as ToEE simply default IDs unidentified objects as doors.</em>  

<strong>335</strong>  
Confirmed  
<em>Quick-weapon slots routinely borrow weapons from other slots or just plain vanish.</em>  

<strong>336</strong>  
Confirmed  
<em>Character creation: rolled scores with no number > 13 are not rerolled consistently.</em>  

<strong>337</strong>  
Confirmed  
<em>Logbook keys are always listed as unused even if you use them on chests.</em>  

<strong>338</strong>  
Confirmed  
<em>Rolled stat boxes are accessible in point buy.</em>  

<strong>339</strong>  
Fixed: Temple+ 1.0.85 (converted to House Rules option that works for all attack types)  
<em>Percentage chance to hit shown for unarmed attacks (pressing tab) actually it is hitting alt or alt tab that does this.</em>  

<strong>340</strong>  
Fixed: Co8 5.0.1  
<em>Upon clicking on a potion in the radial menu, post patch, cursor switches to windows white arrow.</em>  

<strong>341</strong>  
Fixed: Co8 5.??  
<em>Ending cutscenes shows Thrommel dead even if resurrected/raised in-game.</em>  
(casting Raise Dead now executes the san_resurrect script)  

<strong>342</strong>  
Confirmed  
<em>Some locked doors can be walked through in and out of combat mode. (Temple lvl 2, central stair room, east door.)</em>  

<strong>343</strong>  
Fixed Temple+ v1.0.83  
<em>You can pick the same feat twice, even if it's greyed out. (Precise shot, Cleave.)</em>  

<strong>344</strong>  
Fixed: Co8 7.3.0  
<em>Romag doesn't appear in the log of creatures killed.</em>  

<strong>345</strong>  
Fixed:  
<em>"Mother Screng's Herb SHIP - Third Floor" (should be SHOP). Displayed as such in the Townmap: Current Map list.</em>  

<strong>346</strong>  
Fixed: Troika 1  
<em>Spell Resistance: Info panel inverts success and failure with actual in-game effect.</em>  

<strong>347</strong>  
Fixed: Troika 1  
<em>Cure Light Wounds, Mass: hyperlink broken in the die window.</em>  

<strong>348</strong>  
Misreported  
<em>Some creatures in log listed with 0 and negative CR. **Clarification: This is how the game engine handles creatures with fractional CRs. CR1/2=0 CR 1/3=-1, etc.</em>  

<strong>349</strong>  
Fixed: Co8 5.0.1  
<em>Level 10 rogue feat bug: most feats golden and once picked one, cannot be cancelled for something else. Tested and partially confirmed. All available Level 10 Rogue feats appear in gold except the following: Exotic Weapon Proficiency; Martial weapon Profinciency; Skill Focus; Weapon Finesse; Weapon Focus. However, didn't have any trouble replacing selected feats with new ones.</em>  

<strong>350</strong>  
Confirmed  
<em>Slain NPCs respawn at their original location (Scorpp, Burne).</em>  

<strong>351</strong>  
Confirmed  
<em>Characters can sometimes walk through magically held doors (ToEE dungeon lvl 1).</em>  
Essentially a duplicate of #342  

<strong>352 </strong>  
Unconfirmed  
<em>Char. creation doesn't advance from Stats to Race when switching between the Advanced and Basic stat gen.</em>  

<strong>353</strong>  
Cannot reproduce  
<em>Bows with shock property fire separate arrow/shock animations CNR has either been fixed or is system specific.</em>  

<strong>354 </strong>  
Unconfirmed  
<em>Detect magic does not work on corpses (well, on magic items which are on corpses.. )</em>  

<strong>355</strong>  
Fixed: Co8 4.0.0  
<em>If you have a cross-class skill at x.5 and raise it to natural number, the calculation on the right side panel shows your new skill level with one point too low. However, when you are done leveling the value is correct.</em>  

<strong>356</strong>  
Fixed: Co8 4.0.0  
<em>Skill Focus does not display proper focus in die window.</em>  

<strong>357</strong>  
Fixed: Co8 3.0.1  
<em>Chill Touch incorrectly displayed as Transmutation instead of Necromancy.</em>  

<strong>358</strong>  

<strong>359</strong>  
Confirmed  
<em>Selling to Shop keepers. There are open slots left but it says they are "full".</em>  

<strong>360</strong>  
Confirmed  
<em>F9: This does not always load your quicksave. It loads your most recent save, be it either a quicksave, autosave (from changing areas) or manual save.</em>  

<strong>361</strong>  
Fixed: Co8 5.0.1  
<em>Cutlass as piercing rather than slashing.</em>  

<strong>362</strong>  
Confirmed  
<em>People in the inn in hommlet will attack if the party has zombies or lacedons in them, but not if it has skeletons or skeleton gnolls. The priests in the church and the people in Rufus and Burne's tower don't mind zombies, skeletons, or skeleton gnolls, but they attack if lacedons are in the party.</em>  

<strong>363</strong>  
Misreported  
<em>Commanded undead never quit and travel with you until you either kill them or have them killed. **Clarification: not a bug; done by design.</em>  

<strong>364</strong>  
Unconfirmed  
<em>Raised NPCs may be Hostile.</em>  

<strong>365</strong>  
Misreported  
<em>Mordenkainen's private sanctum: not available. More of a feature request than a bug.</em>  

<strong>366</strong>  
Confirmed  
<em>Wands of Identify don't charge you for material components when crafting them.</em>  
Related bug - 443 - same issue with Stoneskin wand.  

<strong>367</strong>  
Misreported  
<em>Can trip w/ all weapons. NAB because it is doing an unarmed trip.</em>  

<strong>368</strong>  
Confirmed  
<em>All reach weapons can attack @ 5'.</em>  

<strong>369</strong>  
Misreported  
<em>Tasha's Hideous Laughter should have a -4 DC if creature is not your race. **Clarification: the -4 DC modifier is present, just expressed differently. Was never a bug to start with.</em>  

<strong>370</strong>  
Misreported  
<em>You can hold a charge of a melee touch spell indefinitely. **Clarification: this was done by design and seems to be in accordance with 3.5e rules.</em>  

<strong>371</strong>  
Fixed: Co8 4.0.0  
<em>Cleric of St. Cuthbert can't choose the strength domain.</em>  

<strong>372</strong>  
Confirmed  
<em>Combat Reflexes does not allow multiple AoOs if opponents move simultaneously.</em>  

<strong>373</strong>  
Fixed: Co8 5.0.0  
<em>There is a max limit of 5 summoned creatures/animal companions/animated undead (?) for a party.</em>  

<strong>374</strong>  
Misreported  
<em>Knowledge Arcana/Alchemy not implemented. **Clarification: lack of feature implimentation isn't a bug.  
Potions not identifiable by Spellcraft. **Clarification: Co8 1.0.0 adjusted Read Magic to ID potions to compensate.</em>  

<strong>375</strong>  
Misreported  
<em>Game lags when clicking on bodies. **Clarification: too general to test.</em>  

<strong>376</strong>  
Unconfirmed  
<em>Game lags when equipping second spiked chains on the same character.</em>  

<strong>377</strong>  
Fixed: Co8 3.0.1  
<em>Greater Command in the Cleric spell memorization area doesn't have any short text describing what it does.</em>  

<strong>378</strong>  
Confirmed  
<em>Rarely, action hourglass will be less full than it should be.</em>  

<strong>379</strong>  
Confirmed  
<em>Sometimes spell/arrow art remains on screen.</em>  

<strong>380</strong>  

<strong>381</strong>  
Unconfirmed  
<em>Console screen shows up when bartering.</em>  

<strong>382</strong>  
Unconfirmed  
<em>Characters making reflex saves every 2 seconds (with no result).</em>  

<strong>383 </strong>  
Unconfirmed  
<em>Save corruption: loaded quick save has all character stats @0, equipment has no effect.</em>  

<strong>384</strong>  
Unconfirmed  
<em>Entering fire node: radial menu has permanent green line linking char avatars to the radial menu.</em>  

<strong>385</strong>  
Fixed: Troika 2  
<em>CTD w/ bardic spellcasting.</em>  

<strong>386</strong>  
Unconfirmed  
<em>CTD killing/fighting Vrock.</em>  

<strong>387</strong>  
Cannot reproduce  
<em>Paying for the night at the Welcome Wench sometimes results in you getting gold to spend the night.</em>  

<strong>388</strong>  

<strong>389</strong>  
Unconfirmed  
<em>Lareth falls back to his old dialogue outside the back entry into the temple: he asks what we're doing there and then calls in his lieutenant...</em>  

<strong>390</strong>  
Confirmed  
<em>Some NPCs become hostile upon leaving the group/after completing Moathouse.</em>  

<strong>391</strong>  
Cannot reproduce  
<em>Windwall: may cause lockups.</em>  

<strong>392</strong>  
Unconfirmed  
<em>Glitterdust: sometimes causes enemies (behemoth frog) to skip turns when it blinds them.</em>  

<strong>393</strong>  
Cannot reproduce  
<em>Golden Orb of death prevents healing and buff spells from working - closed as it is most likely that the character is suffering from the permanent globe of invulnerability bug that comes from falrinth.</em>  

<strong>394</strong>  
Cannot reproduce  
<em>Gloves of Dexterity+2 equipped at a natural dex of 20 won't add up 1 point on the AC dex modifier. This is almost undoubtedly due to the dex limit on armor types.</em>  

<strong>395</strong>  
Confirmed  
<em>Level 10 bard did not receive songs "Inspire Greatness" and "Intimidate". A player with 17 perform got inspire greatness but not intimidate.</em>  

<strong>396</strong>  
Unconfirmed  
<em>Cannot use intimidate on fascinated creature.</em>  

<strong>397</strong>  
Misreported  
<em>If Lareth is a party member and is attacked by PC party members, he does not fight back or attempt to run. **Clarification: all NPCs are scripted NOT to turn hostile while in the party. This was done by design in the 1st official patch.</em>  

<strong>398</strong>  
Fixed: Co8 5.0.0  
<em>Some XP awards: a single Eye of the Deep earns my 10th level party ~1200 xp each.</em>  

<strong>399</strong>  
Unconfirmed  
<em>When doing Animate Dead on a dead party member, made him disappear and drop all his items on the ground, yet he is still in the party and you can select him but it will just give a circle around where his body is supposed to be. Cannot revive him with the priest in Hommlet, it just doesn't do anything when you aim the resurrect arrow on his portrait.</em>  

<strong>400</strong>  
Cannot reproduce  
<em>Sometimes when in dialog mode and while keeping your mouse still, the screen will go in slow small movements to the bottom left. It's not a big movement but is noticable and can get kind of annoying when you're reading the dialog choices. CNR - almost certainly the user's setup.</em>  


<strong>401</strong>  
Fixed: Co8 4.0.0  
<em>ToEE does not allow spells to be memorized in a higher level slot than normal (it should per the rules).</em>  

<strong>402</strong>  
Unconfirmed  
<em>If you have Cavanaugh in your party as an NPC and at any time he is killed in battle, any pc paladins will become fallen.</em>  

<strong>403</strong>  
Fixed: Co8 4.0.0  
<em>Nature sense, the druid bonus feat that is supposed to give +2 to survival, does not appear to do anything. It certainally does not give a visible bonus to survival, according to the character sheet.</em>  

<strong>404</strong>  
Misreported  
<em>The help screen for animal companions says you can have lizards, panda bears and brown bears at the start, but they do not appear on the radial menu for starting animal companions. [They show up as levels increase).</em>  

<strong>405</strong>  
Misreported  
<em>Halfling druids get the bonus feat martial weapon longspear (which is not supposed to be a martial weapon anyway), even though they are too small to use it. Halflings should be able to use a small sized longspear, and it being martial weapon is just a separate bug.</em>  

<strong>406</strong>  
Fixed: Temple+ v1.0.96
<em>My halfling druid was not proficient in the "small quarterstaff" I bought off the smith in holmlet, but my human druid was.</em>  

<strong>407</strong>  
Fixed: Co8 5.??  
<em>Demonic allies summon demons not on your side.</em>  

<strong>408</strong>  
Fixed: Troika 2  
<em>Critical hits do not confirm when the roll is exactly the same as the AC of the target.</em>  

<strong>409</strong>  
Confirmed  
<em>Magic items and armor can erratically be rendered effective in animal form by going to the world map and then back to area map.</em>  

<strong>410</strong>  

<strong>411</strong>  
Confirmed  
<em>Rumor pages don't scroll.</em>  

<strong>412</strong>  
Fixed: Troika 2  
<em>RNG very suspicious.</em>  

<strong><span style="color: #000066">413</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">If several monsters go as a group prior to one of your PCs, your PC will lose all their action time for no apparent reason. **Clarification: disabling concurrent turns appears to resolve the bug in all known cases.</span></em>  

<strong>414 </strong>  
Fixed: Co8 ???  
<em>Potion of haste does not work.</em>  

<strong><span style="color: #000066">415</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">Protection from evil effect prevents casting bless on PCs.</span></em>  

<strong>416</strong>  
Fixed: Co8 ???  
<em>Healing summoned demons makes them hostile.</em>  

<strong>417</strong>  
Confirmed  
<em>Occasionally after loading a savegame, one of my characters is frozen in place and won't move. Clicking a navigation icon to a new area solves the problem. (workaround exists - make character sneak and then stop sneaking.)</em>  

<strong>418</strong>  
Fixed: Co8 3.0.0  
<em>Potion of charisma does not work.</em>  

<strong>419</strong>  
Misreported  
<em>Patch not enabled for trymedia buyers. **Clarification: Trymedia users get all 3 Atari patches.</em>  

<strong>420</strong>  
Confirmed  
<em>'Too many zero level spells' bug not fixing saved games of sorcerors with this problem. **Clarification: this bug is caused by trying to switch a level 0 spell for another one. The old level 0 spell should have been cancelled/unlearned but it isn't and therefore you get a new level 0 spell for free, finally resulting in 1 excess slot to be filled as are just enough level 0 spells for Sorcs.</em>  

<strong>421</strong>  
Confirmed  
<em>Saving during a fight gives up the turn of the character currently active. **Clarification: this occurs because when you press the Return/Enter key to save a game, that keystroke apparently is carried on to the fight. Pressing Enter for a particular character makes him/her end the turn. If you reload the save you just made, you'll see that everything is as it should be and the character didn't really give up the turn afetr all</em>  

<strong>422</strong>  
Cannot reproduce  
<em>Characters sometimes stop accruing experience after reaching 10th level.</em>  

<strong>423</strong>  
Misreported  
<em>Appraise skill capped at 19. **Clarification: as it is at a cap of 19, you are already selling items at 97% of their actual value (each rank of Appraise increases selling price by 3% from a base selling price of 40%). Removing the cap will enable selling prices to exceed buying prices.</em>  

<strong>424</strong>  
Misreported  
<em>Clicking on dead body in combat loses attack for pc. **Clarification: is this actually a bug? Shouldn't looting in combat be considered as using a turn and therefore result in loss of any other action (ie attack)?</em>  

<strong>425</strong>  
Misreported  
<em>Masterwork breastplate causes char torso to be invisible.</em>  

<strong>426</strong>  
Misreported  
<em>Animal companions not controllable. NAB but a design decision.</em>  

<strong>427</strong>  

<strong>428</strong>  

<strong>429</strong>  
Confirmed  
<em>Invisibility effects via spell or ring, when going to a new area, it loses its "Fade" effect even though the creature is still invisible. The fade effect for the ring of invisibility stopped working when changing maps by going through door icons, but stayed when using the world map (tested in hommlet). Invisibility cast with a wizard was fine. The description for the ring reads "A ring of invisibility grants the wearer invisibility, as per the spell." However the ring has no duration and creates no tab above the character portrait.</em>  

<strong>430</strong>  
Confirmed  
<em>Druids: animal familiars wont be named. They'll always be called the base animal even if you give them a name. They DO show up when selected.</em>  

<strong><span style="color: #000066">431</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">Necklace of Adaption should stop stinking cloud effects but character with it on was still nauseated.</span></em>  

<strong>432</strong>  
Confirmed  
<em>HOT KEYS: Hot-Key when assigned to OPEN lock does not work on doors. It still works on chests.</em>  

<strong>433</strong>  
Confirmed <span style="color: #000066">, workaround in Temple+ v1.0.85</span>  
<em>When you come across a set of double doors that are both locked, if you unlock one and move through it the rest of the party will get caught on the locked door even though they could walk around it through the open one.</em>  
In Temple+, double doors will be unlocked together now.

<strong>434</strong>  
Cannot reproduce  
<em>I used a wand of identify while I was looting the BULL FROG KING in the swamps north of nulb. I got a strange dialog that was like a store with an identify button. I was able to pay 100 gp to identify my items but the dialog window would not go away till I exited the area. CNR - seems a freak ocurence.</em>  

<strong>435</strong>  
Confirmed  
<em>The "HAND" icon that appears when a door is open/closable does not always appear when the mouse is over a usable door. Clicking will work even though the icon is still the normal arrow. </em>  

<strong>436</strong>  
Misreported  
<em>Entering a new area sometimes makes a character appear on the OTHER side of wall, usually an npc. - *routine sectoring issue than can be corrected per instance.</em>  

<strong>437</strong>  
Confirmed  
<em>AI: Umberhulks confusion ability seems to be like a fireball. The point they activate it at effects all people in range even ones the hulks cant see. A hulk's confusion ability only works when somebody actually looks at them. It's a semi-gaze attack. If you're blind or cant see them (like they're invisible), they shouldnt be able to confuse you. Also, umberhulks seem to activate the "ability" for about 3 rounds whether or not they're in melee or getting chopped up and don't attack. I thought the effect was in ADDITION to their melee attacks and only really worked the first time you saw the particular creature.</em>  

<strong>438</strong>  
Confirmed  
<em>When a player is affected by ray of enfeeblement and it runs out, it wont recalculate your encumberance till you move an item in your inventory.</em>  

<strong>439</strong>  
Unconfirmed  
<em>Invisibility only stops creatures seeing you , not hearing you... creatures should get listen checks.</em>  

<strong>440</strong>  
Confirmed  
<em>Sometimes multiple enemies can occupy the same space when moving simultaneously. Also happens with PC and NPC sometimes.</em>  

<strong>441</strong>  
Cannot reproduce  
<em>The help for 2-weapon fighting style, (when I looked at elmo's feats) takes you to the help for "maximize spell".</em>  

<strong>442</strong>  
Fixed: Co8 3.0.0  
<em>Haste does not seem to stack with barbarian and monk speed bonus.</em>  

<strong>443</strong>  
Confirmed  
<em>Crafting wands of stoneskin does not charge properly for the material component cost (should be # of charges x spell cost).</em>  
Essentially identical to 336.  

<strong><span style="color: #000066">444</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">CTD fighting balor much of the time.  
*** actually related to issue with suggestion spell ***</span></em>  

<strong>445</strong>  
Fixed: Co8 3.0.0  
<em>On the first of the Temple, in the room that spawns the earth elementals, one of the two morningstars in the chest is actually a +1 morningstar. However, it's not indicated as magical, and cannot be identified. The only way to find out is to equip it (adds +1 to hit), or try to sell it (the price offered corresponds to a +1 weapon, not a masterwork weapon.</em>  

<strong>446</strong>  
Fixed: Co8 5.0.0  
<em>Many armor types seem to have incorrect skill check modifiers. We need to verify exactly which and start a PR for each.</em>  

<strong>447</strong>  

<strong>448</strong>  
Misreported  
<em>Casting ice storm into an area with one already causes no damage. NAB - this is actually according to the rules.</em>  

<strong>449</strong>  
Fixed: Troika 1  
<em>Dexterity mod being reduced by chain gloves.</em>  

<strong>450</strong>  
Fixed: Troika 1  
<em>Dexterity mod being reduced by chain boots.</em>  

<strong>451</strong>  
Fixed: Troika 1  
<em>Speed being reduced by heavy and medium armor gloves and boots.</em>  

<strong>452</strong>  
Fixed: Co8 5.0.0  
<em>Werewolf challenge rating inaccurate.</em>  

<strong>453</strong>  
Fixed: Co8 5.0.0  
<em>Juggernaut CR inaccurate.</em>  

<strong>454</strong>  
Misreported  
<em>Unicorn ring does nothing. NAB as there are no unicorns in the game.</em>  

<strong>455</strong>  
Fixed: Co8 3.0.3  
<em>Emerald belt of Oolgrist does nothing.</em>  

<strong>456</strong>  
Unconfirmed  
<em>Paladin smite should not be a full round action or require you to right click on the target first.</em>  

<strong>457</strong>  
Confirmed  
<em>If an animal companion is killed and immediately resurrected, it is no longer a member of the party and it must be dismissed.</em>  

<strong>458</strong>  
Fixed: Co8 5.0.0  
<em>Elvish prisoner dialogue does not give option to tell them way out if party bluffs/negotiates way in but has already exited.</em>  

<strong>459 </strong>  
Unconfirmed  
<em>The woodcutters quest in hommlet can be completed by just telling him that you killed the spiders, even if you haven't.</em>  

<strong>460</strong>  

<strong>461</strong>  

<strong>462</strong>  

<strong>463</strong>  
Fixed: Co8 3.0.0  
<em>You can choose Dwarven Urgosh as a weapon in specialization and weapon focus but there isnt a Dwarven Urgosh in the game.</em>  

<strong>464 </strong>  
Fixed: Co8 6.0.0  
<em>NPCs that die are permanently treated by other NPCs as though they are dead, even if they are later resurrected. Example: if Meleny gets killed while in your party but then you raise her, and then go talk to her dad, it triggers a hostile response from him and his other daughter. They act as if she's still dead, even though she's standing right there. This includes all NPCs with "is dead" flags. The san_resurrect script attachment point does not work.</em>  

<strong>465</strong>  

<strong>466</strong>  
Co8 Specific (whatever that means)  
<em>Wizards don't get all their bonus spells known at 1st level. Wizards are supposed to begin play with all 0 level spells (except from prohibited schools if specializing) and three 1st level spells, plus one additional 1st level spell for each point in INT bonus the wizard has. The game is granting one less spell at 1st level when the wizard has a bonus INT modifier.</em>  

<strong>467</strong>  
Fixed: Co8 5.0.3  
<em>Using the anarchic crafting enhancement when a cleric crafts causes CTD or hard lock.</em>  

<strong>468</strong>  
Fixed: Troika 2  
<em>Crafting with a wizard then trying to craft item with a cleric does not allow the cleric to modify any crafting done by the wizard. The wizard's crafting is invisible. the reverse is also true. Weapons can still be crafted/enhanced, though.</em>  

<strong>469</strong>  

<strong>470</strong>  

<strong>471</strong>  
Fixed: Co8 4.0.0  
<em>In water node granks men casting spells on themselves causing CTD or system lockups that require hard boot.</em>  

<strong>472</strong>  
Confirmed  
<em>Detection spells and abilities have been disabled by the second patch.</em>  

<strong><span style="color: #000066">473</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">Vampiric touch does 1-6 + the level's caster instead of 1-6 x the level's caster. Does not work as other touch based spells and requires the caster target self.</span></em>  

<strong><span style="color: #000066">473</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">When NPCs in the first slot, quest log never gets updated regarding completed quests etc. until a player character is in the first slot.</span></em>  

<strong>474</strong>  
Fixed: Co8 7.3.0  
<em>When I entered the bandit hideout using the ladder near Falrinth's lair, two of my characters appeared in an adjacent room, totally separated from my party. I had eight characters at the time. Same thing happens with the secret stairs by Lubash.</em>  

<strong>475</strong>  
Fixed: Co8 4.0.0  
<em>Wandering monsters (encountererd when travelling on the map) appear intermixed inside my group instead of encountering them at a distance. **Note: Fix still allows for random encounters triggered while resting to have monsters positioned amongst the party.</em>  

<strong>476</strong>  
Confirmed  
<em>When Balor uses fear, all of my characters get the fear icon and fear affect around them, even though some of them sometimes can act normally, even when close to the Balor.</em>  

<strong>477</strong>  
Confirmed  
<em>When Balor charms one of my party members, the Balor and efreet still attack him.</em>  

<strong>478</strong>  
Confirmed  
<em>When I expend the protection on Falrinth's Stoneskin, his Minor Globe collapses as well, even though its effect is still active.</em>  

<strong>479</strong>  
Unconfirmed  
<em>Extreme load lag the first time Iuz' floor symbol in level 4 of the temple is displayed (this didn't happen the second time I took a new party through, although there was some significant load lag as I approached Hedrack's temple room).</em>  

<strong>480</strong>  
Confirmed  
<em>Mouse lag during combat when mouse pointer moves to a difficult or impossible to get to position.</em>  

<strong>481</strong>  
Unconfirmed  
<em>Sometimes spells simply don't go off, as if they were affected by magic resistance.</em>  

<strong>482</strong>  
Confirmed  
<em>When an action can't be performed due to range it is simply unavailable - does not show that it is out of range or whatever.</em>  

<strong>483</strong>  
Unconfirmed  
<em>On a reloaded save on level 4, a lone ogre shaman appeared in our room and was not in the room where we lost the battle with him before the reload.</em>  

<strong>484</strong>  
Fixed: Co8 5.0.1  
<em>Shop inventories become full and won't accept more items to sell.</em>  

<strong>485</strong>  
Confirmed  
<em>At times, creature or object selection is difficult because of the the mouse pointer also being on a door, corpse or party member. Coup de gracing is at times especially difficult because of this, especially in large battles. It seems the mouse criteria for selection isn't unified. Sometimes you can target a creature at its feet, but you can target a party member at their shoulders, so if a character is graphically in the way of a helpless creature, you can't select the creature.</em>  

<strong>486</strong>  
Confirmed  
<em>Sometimes a creature is taken down to a status of (null) when they reach 0 hit points. When it comes to be its turn in battle, it does nothing, and its turn doesn't end, so the battle can't end. This only happened once, I figured the two were related (being at null and not acting in combat).</em>  

<strong><span style="color: #000066">487</span></strong>  
<span style="color: #000066">Fixed Temple+ 1.0.68</span>  
<em><span style="color: #000066">Spike Stones cause repeated CTD's while creatures are walking across them, too often to want to depend on the spell. (Was a bug related to concurret turns)</span></em>  

<strong>488</strong>  

<strong>489</strong>  
Confirmed  
<em>Touch attacks should be able to cast, move, and attack all in the same round. This is an exception to the normal move/attack rules, as cited on P140/141 od the PHB.</em>  

<strong>490</strong>  
Unconfirmed  
<em>Bastard swords are not used twohanded when the offhand is free and the character has exotic weapon proficiency: bastard sword.</em>  

<strong>491</strong>  
Misreported  
<em>Spiked growth seems to do about double the damage it should do. (I checked this out and only when walking through the whole thing do they get damage in the 20s. Since the RADIUS is 30 feet that means 1d4 per 5 feet = 12d4 = max of 48 damage.)</em>  

<strong>492</strong>  
Unconfirmed  
<em>Zuggtmoy not immune to the ghoul touch spell.</em>  

<strong><span style="color: #000066">493</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">Victims always paralyzed by ghoul's touch, somtimes even when they make their saving throws.</span></em>  

<strong>494</strong>  
Confirmed  
<em>Any character with craft arms and armor is being allowed to make +3 items with any other craft abilities they have the prerequisites for, regardless of their level.</em>  

<strong><span style="color: #000066">495</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">When wielding Scather against salamanders and the Balor with my CG fighter, on my turn, the fire damage I take from hitting them causes me to try to make additional return swings against them, locking up my turn, forcing me to halt the program. (Another bug report about the Scather/Frag issues with damage shields.)</span></em>  

<strong>496</strong>  
Unconfirmed  
<em>When Poison damage is applied, the lettering above your character is spelled "Posion".</em>  

<strong>497</strong>  
Confirmed  
<em>Zombies raised by Iuz attack hedrack. Happens in other various palces such as when fighting Senshock and in many larger battles. Enemies become confused and then attack their allies. Seems to be somewhat related to combat starting off with an area effect spell sometimes.</em>  

<strong>498</strong>  
Confirmed  
<em>Carrion crawler's attack rate is EXTREMELY slow.</em>  

<strong>499</strong>  
Fixed: Co8 4.0.0  
<em>When Iuz reanimates forces and turns them into zombies, their loot is gone (I lost the Boots of Speed this way when the Captain was in the Hedrack battle - this is not confirmed).</em>  

<strong>500</strong>  
Confirmed  
<em>Node bosses (and romag) sometimes try to cast a spell on summoned bears, and it fails because the bear is "not a person", or in other cases, "not a critter".</em>  

<strong>501</strong>  

<strong>502</strong>  
Unconfirmed  
<em>Occasionally when taking a 5 foot step (especially in the water nodes) it is treated as a standard action and does not let you do anything else.</em>  

<strong>503</strong>  
Fixed: Co8 5.?? DLL fixes  
<em>When crafting, if you craft each + bonus one at a time you only are charged 80 experience points for each crafting instead of the normal amount. This also applies to other crafting items as well, such as making a holy longsword for only 80 xp more.</em>  

<strong><span style="color: #000066">504</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">When crafting you can put so many enchantments on it that the crafting cost goes negative and you will actually get PAID to craft the item...in copper pieces no less.</span></em>  

<strong>505</strong>  
Confirmed  
<em>Fighting the balor, the lead character was charmed. I charmed him back and from then on when I tried to use the right click menu the right click came up for the leader instead of the currently active player character.</em>  

<strong>506</strong>  
Fixed Temple+ (as House rule option)  
<em>The doors in the area above Alremm constantly relock themselves when the party leaves.</em>  

<strong>507</strong>  
Confirmed  
<em>Charming belsornig during the battle with him and them winning causes him to go into the conversation with him at the end of the battle, but when you come back later he will no longer speak to you.</em>  

<strong>508</strong>  
Fixed: Co8 5.9.0  
<em>The cleric you find in the air node cannot choose domain spells.</em>  

<strong>509</strong>  
Fixed: Co8 4.0.0  
<em>NPCs sell items that you give to them...such as a wand for zaxis to use during combat. Ideally, NPCs should never sell ANYTHING. Then the player should be allowed to sell any NPC item including looted stuff, but the money would go to the NPC.</em>  

<strong>510</strong>  
Unconfirmed  
<em>Zaxis either does not have an instrument on hire or is selling it.</em>  

<strong>511</strong>  
Fixed (or misreported?)  
<em>While elmo gets the improved two weapon fighting feat, the bonuses never apply.</em>  
Verified that he benefits from TWF. Perhaps it was reported for a weapon that was previously not marked as light, thus not counting for the light offhand condition.  

<strong>512</strong>  
Fixed: Co8 5.0.0  
<em>The orc prisoners both start with 14 hitpoints, which for one at least is impossible because they both start at level 2.</em>  

<strong><span style="color: #000066">513</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">The boots of speed can be reactivated after taking them off and putting them back on. If they are once a day items this should not be the case - if they are permanent items they should alsways be on and not get deactivated by map changes and saving and loading.</span></em>  

<strong>514</strong>  

<strong>515</strong>  
Confirmed  
<em>In the ego section dozens of goblins will be listed separately sometimes, causing many of the entries not to show up.</em>  

<strong>516</strong>  
Misreported  
<em>Sometimes, the quest tab for nulb does not show up in a new game. - *this only happens if you haven't been to Hommlet and received a quest there yet, which should only happen artificially.</em>  

<strong>517</strong>  
Misreported  
<em>Talking to Burne after going to the temple of elemental evil gets an odd dialogue to the effect of 'why don't you buy me a drink there, mister' or something else very out of character. - *normal behavior with generic greeting enabled NPCs (like Burne) due to having the drinking champion reputation.</em>  

<strong>518</strong>  
Misreported  
<em>The game does not seem to give the experience penalty for having too many classes properly. A dwarf barbarian/fighter/thief got to level 10 at 45000 XP. NAB because the experience modifier is applied when the character actually gets the experience points from combat etc.</em>  

<strong>519</strong>  
Confirmed  
<em>NPCs who die in your party disappear when you go to the map area, and can never be resurrected again.</em>  

<strong>520</strong>  
Confirmed  
<em>Balor's charm and other charms sometimes permanent - seems to be the case for NPCs.</em>  

<strong>521</strong>  
Confirmed  
<em>Sometimes potions stack, and sometimes they don't.</em>  

<strong>522</strong>  
Unconfirmed  
<em>4th attacks by the balor are labeled 3rd attack.</em>  

<strong>523  

524  

525  

526  

527  

528  

529  

530  

531  

532</strong>  

<strong>533</strong>  
Misreported  
<em>In a battle in which we are all incapacitated, it awards us XP and if we raised a level, it tells us so just before we get the death screen. - *normal behavior; the game ends when all players die or are unconscious.</em>  

<strong>534</strong>  
Confirmed  
<em>If characters stop because of a locked door, it allows them to occupy the same space.</em>  

<strong>535</strong>  
Unconfirmed  
<em>When choosing full attack and selecting an opponent while not in combat, if you have more than 3 swings, you aren't allowed to take them, even though the sword icon says you have that many swings coming. After repeated clicking on the opponent, after the second attack, your turn is over.</em>  

<strong><span style="color: #000066">536  
Fixed Temple+ 1.0.65</span></strong>  
<em><span style="color: #000066">When selecting multiple targets for a spell, if you move the spell selection icon to a bad place on the screen, all selections are cancelled. This usually happens when you move the icon to a place that the caster can't see or can't move to.</span></em>  

<strong>537</strong>  
Misreported  
<em>Rearranging the spells you want to memorize for your next rest session can cause you to lose spells you currently have memorized (On my wizard, I replaced one of my Cone of Colds with Teleport without resting and in my redial menu, I had only one Cone of Cold memorized when I should have had 2.)</em>  

<strong>538</strong>  

<strong>539</strong>  

<strong>540</strong>  
Cannot reproduce  
<em>A sorceror at 7th level is reported to not have been able to choose any 3rd level spells - they simply do not show up as options. Seems to be a freak occurence or subtle bug that does not show often, or user error.</em>  

<strong>541</strong>  
Fixed: Co8 4.0.0  
<em>WINXPSP2 problems with toee. It's either DirectX 9.0c, XPSP2, or both. Resting in open area and getting random encounter by resting, on the encounter 50% of the time will not trigger a combat. The creatures will stand next to the party forever but you have to trigger the combat manually by hitting the C key. C button works for looting during combat. I cannot open or close just the doors anymore. I have to click past the past the door to make a person or party run through it. The best way to describe it is that any action that makes the white hand hover (like over a dead body or a door) fails to work outside of combat, but if you can find that action on the radial menu that always works.This also affects new games and all saves.</em>  

<strong>542</strong>  
Fixed: Co8 5.0.0  
<em>Bards miscast spells sometimes when wearing leather armor and an elvish shield, when they should not.</em>  

<strong>543</strong>  
Unconfirmed  
<em>Buckler penalty for two handers and dual wielders is -1 to attack across the board, whereas it should be - the number of the penalty and zero for magic/masterwork bucklers.</em>  

<strong>544</strong>  
Fixed: Troika 2  
<em>Trip attacks should take only the dodge AC instead of the full ac - trip attacks miss far too often - it is a touch attack.</em>  

<strong>545</strong>  

<strong>546</strong>  

<strong>547</strong>  
Confirmed  
<em>Enemies should not cast spells at or otherwise attack the spiritual weapon.</em>  

<strong>548</strong>  
Confirmed  
<em>Blind creatures should not be able to target characters normally.</em>  

<strong>549</strong>  
Confirmed  
<em>Blind creatures should not get AoO.</em>  

<strong>550</strong>  
Unconfirmed  
<em>Spells which enlarge players make them invulnerable to spells which after only a person such as charm person, etc.</em>  

<strong>551</strong>  
Unconfirmed  
<em>Summoned celestial creatures do not smite evil.</em>  

<strong>552</strong>  
Confirmed  
<em>Summoned fiendish dire wolf should get a free trip attack every round.</em>  

<strong>553</strong>  

<strong>554</strong>  

<strong>555</strong>  
Confirmed  
<em>Druids and rangers can't ever seem to get companions from the alternate companion list.</em>  

<strong><span style="color: #000066">556</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">For characters with higher dex than strength, their dex modifier should be used instead of their strength modifier for avoiding trips, but instead the dex of their attacker is being used (!!)</span></em>  

<strong>557</strong>  
Unconfirmed  
<em>Enlarge person: Does not increase monk unarmed damage.</em>  

<strong>558</strong>  
Fixed Co8 5.0.2
<em>Inspire courage seems to give no bonus against cause fear spell.</em>  

<strong>559</strong>  
Confirmed  
<em>Casting suggestion on ettins and hill giants several times has stated they are charmed, and then they continue attacking as normal.</em>  

<strong>560</strong>  
Confirmed  
<em>Casting dominate animal on the worg with scorpp causes it to say it is charmed, and then it attacks me as normal.</em>  

<strong>561</strong>  
Confirmed  
<em>Sometimes AoO will happen when there is a wall between the character and a monster. A message saying 'target blocked' comes up, and the AoO is wasted even if the monster or character then moves in to attack against reach.</em>  

<strong>562</strong>  
Fixed: Co8 5.0.0  
<em>Experience rewards for the two troll animal keepers seem way too low. Party got less than ten exp each and yet they got more than 100 for any random encounter trolls.</em>  

<strong>563</strong>  
Confirmed  
<em>Bugbears with 2 hand swords should not have reach.</em>  

<strong>564</strong>  
Fixed: Co8 3.0.0  
<em>Zombies do not have immunity to cloudkill.</em>  

<strong>565</strong>  
Misreported  
<em>Paladins do not fall for murdering innocents. - *not really a bug.</em>  

<strong><span style="color: #000066">566</span></strong>  
<span style="color: #000066">Misreported</span>  
<em><span style="color: #000066">Good NPCs should generally leave a party that is very evil. - *not really a bug.</span></em>  

<strong>567</strong>  

<strong>568</strong>  
Unconfirmed  
<em>Invisibility sphere sometimes causes CTD.</em>  

<strong>569</strong>  
Unconfirmed  
<em>Cleric using a longspear seems to be able to heal at 10 feet away.</em>  

<strong><span style="color: #000066">570</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">Halflings don't receive +1 bonus when using slings.</span></em>  

<strong>571</strong>  
Fixed: Temple+ 1.0.86  
<em>Combat Reflexes feat is troublesome.</em>  
Was giving dex mod AOOs instead of 1+dex mod.

<strong><span style="color: #000066">572</span></strong>  
<span style="color: #000066">Fixed: Temple+</span>  
<em><span style="color: #000066">Copying a scroll removes all instances of it from your backpack</span></em>  

<strong>573</strong>  
Unconfirmed  
<em>Various crafting prerequisites bugs.</em>  

<strong>574</strong>  
Unonfirmed  
<em>Greater Turning doesn't work with a level 2 cleric.</em>  

<strong>575</strong>  
Unconfirmed  
<em>Kella suffers no penalty when equipping non-proficient Holy Ranseur found in temple.</em>  

<strong><span style="color: #000066">576  
Fixed: Temple+ v1.0.70</span></strong>  
<em><span style="color: #000066">Remove Fear spell is useless.</span></em>  

<strong>577</strong>  
Unconfirmed  
<em>Frost and cold bypass damage resistance.</em>  

<strong>578</strong>  
Unconfirmed  
<em>Druids have a base speed of 10.</em>  

<strong>579</strong>  
Unconfirmed  
<em>Still Spell doesn't work.</em>  

<strong>580</strong>  
Unconfirmed  
<em>Manyshot feat is troublesome.</em>  

<strong>581</strong>  
Confirmed  
<em>Death Ward does not protect vs Bodak Gaze.</em>  

<strong>582</strong>  
Confirmed  
<em>Gnome sorcerers are not proficient with small quarterstaffs.</em>  

<strong><span style="color: #000066">583  
Fixed: Temple+</span></strong>  
<em>Chain Lightning crashes the game when cast with more than 12 targets.</em>  

<strong>584</strong>  
Unconfirmed  
<em>Blind-Fight does not trigger when attack missed due to concealment.</em>  

<strong>585</strong>  
Confirmed  
<em>Boots of Speed always activated upon entering new map regardless of 'charge' remaining.</em>  

<strong>586</strong>  
Unconfirmed  
<em>Detect secret doors does absolutely nothing to help you find a secret door.</em>  

<strong>587</strong>  
Unconfirmed  
<em>no sound effects when war fans are used.</em>  

<strong>588</strong>  
Unconfirmed  
<em>druid shapeshifted into large animals ain't getting any size bonus when trying to trip someone or being the victim of such an attack.</em>  

<strong>589</strong>  
Unconfirmed  
<em>My halfling bard with 6 str is getting damage malus when hitting with a short bow.</em>  

<strong>590</strong>  
Unconfirmed  
<em>When a divine metamagic spell is instantly converted to a healing spell (possibly inflict spells as well), it does not use up the spell.</em>  

<strong>591</strong>
Unconfirmed
<em>The game doesn't seem to make a dispel check against glyph of warding traps.</em>

<strong>592</strong>
Unconfirmed
<em>mobs shouldn't get attacks of opportunity <strong>591</strong>when blinded.</em>  

<strong>593</strong>  
Fixed: Temple+ 1.0.99  
<em>You should move at half movement when blind.</em>  

<strong>594</strong>  
Unconfirmed  
<em>monks don't get to flurry with monk weapons.</em>  

<strong>595</strong>  
Unconfirmed  
<em>Prayer spell is a luck bonus which should affect undead, I think it's currently counted as a moral bonus.</em>  

<strong>596</strong>  
Confirmed  
<em>When I Wild Shaped Kella into the shape of a Hill Giant, she started off always doing exactly 7 damage each time that she hit (which is her Strength Modifier while in the shape of a Hill Giant) because she wasn't rolling any dice damage for her unarmed strikes. Later on, while still in the shape of a Hill Giant, she started always adding +2 damage to her total damage because she had a Longsword +2 equipped when she changed shape to a Hill Giant. The damage that Kella does while in Hill Giant shape is bugged.</em>  
