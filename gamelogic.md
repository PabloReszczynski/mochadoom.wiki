### ActionFunctions.java
Defines all the actions that the mobjs perform. Each state_t points to a different action using the enum thinker_t (in doom/).

### mobj_t.java
Each instance of mobj_t represents a unique mob (monster, weapon, bullet, etc) in the game. Important attributes include type, which contains the index to its type; info, with is actual type (mobjinfo) containing the attributes shared amongst all the mobj of the same type; state; its target (documentation says missiles have their origin as target), etc (this class is actually really well documented, unlike most of the rest of the code)

### monsters_t.java
This class was added by us. It extends mobj_t, adding the attributes of a monster. These attributes include:
* the contamination status (contaminatedFlags), using the same flag logic present in other parts of the code;
* the contaminate(newContamination) method, 
* the status of the mob, which indicates whether it's a Vampire, Werewolf, both or neither;
* the corresponding API to access this information, in the forms of the methods isAWerewolf, isAVampire, isHybrid, isGhoul

As we progress, we intend to extend this class with the specific functionalities to each monster, keeping only the shared attributes in this class.


### UnifiedGameMap.java


