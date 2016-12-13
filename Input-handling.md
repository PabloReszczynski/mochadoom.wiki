Input proccesing:
# awt/DoomFrame.java
DoomFrame creates the Doom Windows (?) and initializes the KeyboardFocusManager.KeyEventDispatcher object that detects the input. DoomFrame contains a MochaEvents object that is called by the KeyEventDispatcher to handle the detected input. KeyEventDispatcher calls the MochaEvents methods keyPressed (line:284) or (line:287) keyReleased with a new KeyEvent.

# awt/MochaEvents.java:
Contains an event_t object called event that's final. It represent the event being handled at the moment. this object has attributes that can be set publicly (type : evtype_t; data1, data2, data3: int). evtype_t it's an enum class that enums the type of input) 
Contains a LinkedList<MochaDoomInputEvent> called eventQueue, that holds all MochaDoomInputEvent, oldest events first and newest last.
Contains a DoomMain object called DM.

## keyPressed(KeyEvent e):void
Calls the method addEvent with a MochaDoomInputEvent argument, initialized with arguments MochaDoomInputEvent.KeyPress (static int) and the KeyEvent e. 

## keyReleased(KeyEvent e):void
Calls the method addEvent with a MochaDoomInputEvent argument, initialized with arguments MochaDoomInputEvent.KeyReleased (static int) and the KeyEvent e. 

## addEvent(MochaDoomInputEvent ev):void
Adds ev to the end of eventQueue, synchronized (that is, it prevents data races by locking and unlocking the method)

## getEvent():void
Process the first element of the eventQueue. Set the attributes of event (the final event_t defined in the class). The attribute data1 is set with a method xlatekey(KeyEvnet e, int rc):int that reads the input key and returns the corresponding int for the key, defined in game/Keys.java.
Then, it calls DM.PostEvent(event).

# doom/DoomMain.java
Contains an event_t[] array called events, that has a max size. This class is well documented on this part
Contains (by inheritance from DoomStatus.java) a boolean[NUMKEYS] gameKeyDown that represents the states of each key. NUMKEYS is the amount of keys, and each element in the array is true if the key it represents is pressed or false otherwise.
## PostEvent(event_t ev):void
## ProcessEvents():void 
## Responder(event_t):boolean 
It sets the corresponding value of gameKeyDown to true;
## BuildTiccmd(ticcmd_t cmd):void
Finally, this method is called by the DoomLoop (which also calls Ticker() after) method in the same class (well documented, so check it). It sets the current ticcmd_t (doom/ticcmd_t.java). 

From the wiki: each game tick corresponds to a ticcmd_t structure; they represent the state of the input devices (keyboard, mouse and joystick) at a given time, and are used to update the game state. 
Ticker() sets the cmd of all players (in our case, THE player) to the current ticcmd_t (which was set by BuildTiccmd). This is how the player finally has access to the current inputs. And this is how all the actions and other methods have access to DoomMain players[0] and are able to read the current inputs and process them.


# Adding new input
If we want to add new inputs, there's two ways to go about it: one is to add it to the Responder method in doom/DoomMain.java. This is the safest and fastest way, but it could be considered bad design (do we even have a choice at this point?): create a new public var that represents the new input, set it to true when pressed, set it to false when released. 
The other is to add a new boolean to ticcmd_t, add 1 to the NUMKEYS, modifiy other things, etc. It'd be harder, but it would be consistent with the rest of the code.


