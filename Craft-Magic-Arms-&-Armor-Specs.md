File: tprules/craft_maa_specs.tab

Format: tab separated strings (.tab file)
The fields are:  

    id - number  
    modifier name - name of the associated modifier  
		flags - IEST_* flags  
		effBonus - effective armor bonus (used to scale the cost of the enhancement)  
		enhBonus - enhancement bonus. Must be specified even if 0.  
		classReq - class reqs (not implemented; only Ki Weapon requires this currently, and it's not enabled anyway)  
		charReqs - character related prereqs, such as alignment, caster level  
		spellReqs - spell prereqs  
		featReqs - feat prereqs (TODO)  
		antecedent - ID of the antecedent enhancement (used for incremental enhancements such as Weapon Enh. and Armor Enh. bonuses)  