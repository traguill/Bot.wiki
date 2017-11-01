An **Action** node is always a leaf node. It will perform the programmed action and will return: RUNNING if the action is still performing, SUCCESS if the action completed successfully or FAIL if the action couldn't be performed for some reason.
There are the following action sub-types:

 * **move**: Moves the mouse to the area specified.

*Parameters: [area][float(delay)]. Insertion: `bt -i action move`*

 * **click**: Clicks with the left mouse button.

*Parameters: [float(delay)]. Insertion: `bt -i action click`*