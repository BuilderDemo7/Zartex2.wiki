`MISSION` is a global variable containing mission data, such as wire collections, logic nodes, actors, objects, etc.

# Keys                     
`.missionData` (READ-ONLY) - A userdata that contains mission data.           
`.missionSummary` - A userdata containing summary data of the mission.        

# Classes
* `LuaMissionScript` (`MISSION`)
* `Actor` : A **actor** in actor definitions
* `Node`  : A **logic node** in node definitions
* `CollectionOfWires` : **Wire collection** containing wire nodes

# Functions : `LuaMissionScript`
List of functions for the class `LuaMissionScript` (`MISSION`) below, with some examples to let you knowing how to use it properly.

## `CollectionOfWires CreateWireCollection(int nWires = 0)`
This function allows you create a collection of wires (wire collection) to the mission data.    
         
Optional Parameters:
* nWires : number of wires you want to instantiate in the same collection of wires
### Example
No example available for this function.
## `Node LogicStart(string note = "", int r = 0, int g = 200, int b = 122)`
This function allows you create a collection of wires (wire collection) to the mission data.    
         
Optional Parameters:
* note : A note you want to add to this definition.
* r    : The amount of red to the color of this definition.
* g    : The amount of green to the color of this definition.
* b    : The amount of blue to the color of this definition.
### Example
`local LogicStart = MISSION.LogicStart("Example Sample - LogicStart")`                       
`-- Debug text (equivalent to print() function, but Driv3r disabled debug text)`                    
`LogicStart.wireCollection.Add(MISSION.DebugText("Hello, World!")) -- adds functionality to LogicStart`    
## `Node Timer(float interval, [ int flags = 1,string note = "", int r = 155, int g = 55, int b = 0)`
A timer node that works like a thread sleep function

Required parameters:
* interval : The interval time of the timer (in seconds).

Optional Parameters:
* flags : A number containing extra information for this definition.
* note  : A note you want to add to this definition.
* r     : The amount of red to the color of this definition.
* g     : The amount of green to the color of this definition.
* b     : The amount of blue to the color of this definition.
### Example
`local LogicStart = MISSION.LogicStart("Example Sample - LogicStart")`                                 
`local Timer = MISSION.Timer(4.5) -- 4 seconds and 500 miliseconds timer`                                 
`LogicStart.wireCollection.Add(Timer) -- adds it's functionality to the logic start`                   
`-- displays a message to the player`                      
`Timer.wireCollection.Add(MISSION.DisplayMessage(0,5))`           
## `Node DebugText(string message, [ int flags = 1, string note = "", int r = 155, int g = 55, int b = 0)`
A disabled function to the game, if you want to debug text with this function you better use it in [Driv3r Xbox Press Demo](https://hiddenpalace.org/Driv3r_(Feb_5,_2004_prototype)).        

Required parameters:
* message : A string of the message you want to show in-game as a debug text.
   
Optional Parameters:
* flags : A number containing extra information for this definition.
* note : A note you want to add to this definition.
* r    : The amount of red to the color of this definition.
* g    : The amount of green to the color of this definition.
* b    : The amount of blue to the color of this definition.
### Example
`local LogicStart = MISSION.LogicStart("Example Sample - DebugText")`                                           
`LogicStart.wireCollection.Add(MISSION.DebugText("Hello, World!")) -- adds the debug text to the logic start.`                                   