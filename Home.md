## Commands

* [exit](#exit)
* [area](#area)
* [move](#move)
* [bb "BlackBoard"](#bb)
* [bt "BehaviorTree"](#bt)

### <a name="exit"></a>exit
Quits the application.

### <a name="area"></a>area
Handles the area creation

**-c**: Creates a new area

**-l**: List all areas created

**-r < area-name >**: Removes the area < area-name >

**-e**: Edits an area.

Use `area -e rename <area_to_rename> <new_name>` to rename an area.    

Use `area -e space <area_to_edit>` to redefine the space of the area

**-s <area_name>**: Makes `area_name`visible.

### <a name="move"></a>move

**`move <area> <delay(optional)>`**: moves the mouse to a random point inside the area. If delay is specified, the action will begin after the 'delay' seconds.

### <a name="bb"></a>bb [BlackBoard]

**`-s`:** Shows all variables in the BlackBoard of the current BehaviorTree.

**`-i <type> <name> <value>`:** Inserts a new variable in the bb.

*Allowed types: bool, int, float, string, vector, area

### <a name="bt"></a>bt [BehaviorTree]

**`-n <name>`**: Creates a new BehaviourTree

**`-e <name>`**: Enables editing mode for the chosen BT

**`-e quit`**: Disables editing mode (if was enabled). Does not save the changes

**`-e save`**: Saves the changes of the current BT

**`-e savequit`**: Saves the changes and disables edit mode

**`-s`**: Shows the BehaviorTrees available

### BehaviorTree editing mode

*This commands only work if editing mode was enabled for a specific BehaviorTree*

**`bt root`**: Sets the current node to the root node

**`bt <id>`**: Sets the current node to the node with the given id

**`bt -l`**: Lists all the children of the current node

**`bt -i <type> <sub-type>`**: Inserts a node of the given type as a child of the current node. If the type needs any parameters the application will ask for them before inserting the node. 

*See [TreeNodes](https://github.com/traguill/Bot/wiki/Tree-Nodes) for more info.*

**`bt -r <id(optional)>`**: Removes the current node and all of its children. If 'id' is specified the node with the given id will be removed and all of its children

**`bt vars`**: Shows the variables and its value of the current node

**`bt vars <var_name>`**: Allows to change the value of the given variable

