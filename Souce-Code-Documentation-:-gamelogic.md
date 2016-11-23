### ActionFunctions.java
Defines all the actions that the mobjs perform. Each state_t points to a different action using the enum thinker_t (in doom/).

### mobj_t.java
Each instance of mobj_t represents a unique mob (monster, weapon, bullet, etc) in the game. Important attributes include type, which contains the index to its type; info, with is actual type (mobjinfo) containing the attributes shared amongst all the mobj of the same type; state; its target (documentation says missiles have their origin as target), etc (this class is actually really well documented, unlike most of the rest of the code)

### UnifiedGameMap.java


