TODO
_Mob_ refers to each individual monster, weapons, bullet in the game. _Mobj_ is the type of mob.

_Class_ is a "normal" class

_Enum Class_ is a class that only serves as an enumerator for different intances of another class. Search "enum java" in google to understand what enum does.

## data/
### mobjinfo_t.java
_Class_ 

Each instance of mobjinfo_t (portmanteau of Mob, Object, and Info, followed by a sufix t (_what does it mean?_)) represents a type of mobj (the type of Monster, Weapon, Bullet, etc). This class should be left untouched unless you want to add new attributes to the monsters, and then those attributes must be initialized (reccomendation: Overload with another constructor, to prevent changing the rest of the code).

### state_t.java
_Class_

Each instance of state_t represents a state in which a mob can be. Each unique mob has access to its type (mobjinfo_t) and state through the lists defined in info.java. The state tells each unique mob which sprite (points to it using the spritenum.java) and frame to show, how long it lasts in this state, to which state it should change after being done, etc. the state also contains the action it performs (it uses **doom/think\_t.java** to point to the action: think_t is an Enum Class, and the actual actions are defined in **gamelogic/ActionFunctions.java** (...))

### mobjtype_t.java
_Enum Class_

Applies enum (that is, enumerate using natural integers) to the types of Mob. This includes monsters, weapons, bullets. Adding a new Mob requires adding it here.

### spritenum_t.java
_Enum Class_

Applies enum (that is, enumerate using natural integers) to the different sprites.

### info.java
_Class_

_God Class_ and pretty much the most important class in Data (and maybe the whole code). Initializes all the instances of state_t and mobjinfo_t in two lists (one for each class). Notice that the order in which the state_t and mobjinfo_t are initialized is relevant: it must coincide with the respective **enum** for each class (the enum for state_t is in **defines/**, not in **data/** (wtf). The different monsters and weapons have access to their type and state through these lists (which is why both lists are static) using the enum as index (which is why is important to keep the order of the enums in info). 




