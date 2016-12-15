### ActionFunctions.java

_Class_

Defines all the actions that the mobjs perform. Each state_t points to a different action using the enum thinker_t (in doom).

### mobj_t.java

_Class_

Each instance of mobj_t represents a unique mob (monster, weapon, bullet, etc) in the game. Important attributes include type, which contains the index to its type; info, with is actual type (mobjinfo) containing the attributes shared amongst all the mobj of the same type; state; its target (documentation says missiles have their origin as target), etc (this class is actually really well documented, unlike most of the rest of the code)

### IMonster.java

_Interface_

This interface was added specifically to be used by the new monsters that have been added to the game in order to obtain information about which monster they are and how much damage they receive from weapons bot regular and nonregular.

### monsters_t.java

_Class_

This class was added by us. It extends mobj_t, adding the attributes of a monster. These attributes include:
* the contamination status (contaminatedFlags), using the same flag logic present in other parts of the code;
* the contaminate(newContamination) method, 
* the status of the mob, which indicates whether it's a Vampire, Werewolf, both or neither;
* the variables for how long the monster has been alive and it's current speed based on the time of day
* the corresponding API to access this information, in the forms of the methods isAWerewolf, isAVampire, isHybrid, isGhoul

This class implements the **IMonster** interface, however it sets all boolean values to false and returns a standard value of 1 when receiving damage.

### SpecialMonsters.java

_Class_

This class extends monster_t and overrides methods regarding whether the monster can contaminate and if they are resistant to regular weapons.

### Leecher.java

_Class_

A leecher is a type of monster that extends **SpecialMonsters** and who can either be a vampire or a ghoul. It has a method to determine if the monster is a leecher o not.

### Vampire.java

_Class_

The first type of special monster implemented in the project. It extends Leecher and has special abilities like flight, spawn of bats when weak, regeneration of health when attacking other monsters, resistance to regular weapons and weakness to special weapons (holy water and wooden stick).

### Ghoul.java

_Class_

This monster inherits the same attributes as a leecher, meaning health regeneration, but is weaker than a vampire.

### werewolf_t.java

_Class_

The second type of special monster added to the project. This monster has abilities such as increased speed and resistance to regular weapons, as well as weakness to silver bullets.

### Hybrid.java

_Class_

The Hybrid monster inherits the flight abilities from the Vampires and is resistant to silver bullets.

