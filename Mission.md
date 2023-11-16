`MISSION` is a global variable containing mission data, such as wire collections, logic nodes, actors, objects, etc.

# Keys                     
`.missionData` (READ-ONLY) - A userdata that contains mission data.           
`.missionSummary` - A userdata containing summary data of the mission.        

# Functions
List of functions below, with some examples to let you knowing how to use it properly.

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