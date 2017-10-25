## Commands

* [exit](#exit)
* [area](#area)
* [move](#move)
* [bb "BlackBoard"](#bb)
* [bt](#bt)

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

**-s <bb_name>:** Shows all variables in the bb selected. 

**`-i <type> <name> <value>`:** Inserts a new variable in the bb.

*Allowed types: bool, int, float, string, vector, area

### <a name="bt"></a>bt [BehaviourTree]
