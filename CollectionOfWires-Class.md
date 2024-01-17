# Collection Of Wires
`CollectionOfWires` class is `WireCollection` adapted for Lua, where wire nodes are contained here.                   
`WireCollection` is in other words the brain of the mission.
## Members
No public members available for Lua.
## Methods
* Add a new wire node: `void Add(Node node, byte type = 1)`
## Wire Types
* 1: On Success Enable _(The game will enable the selected node if this node succeded)_
* 2: On Success Disable _(The game will attempt to disable the selected node if this node succeded)_
* 3: On Failure Enable _(The game will enable the selected node if this node failed)_                
* 4: On Failure Disable _(The game will attempt to disable the selected node if this node failed)_                    
* 5: On Condition Enable _(No research done so far for this one)_                          
* 6: On Condition Disable _(No research done so far for this one)_                              
* 11: Group Enable _(More used in `GroupBroadcast` node types; will enable or disable the node when activated or deactivated)_
* 12: Group Disable _(More used in `GroupBroadcast` node types; will disable or enable the node when activated or deactivated)_
