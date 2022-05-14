The VEML document can specify a series of inputs that will be tied to script logic that gets executed whenever the input's state is changed. This page outlines the inputs defined by the VEML specification.

# Input types

| Input Name | Description | Required Arguments | Callback Arguments |
| ---------- | ----------- | ------------------ | ------------------ |
| move | Invoked when a move is performed. On a desktop platform, this is triggered by the WASD/Arrow keys. | None. | <li>x (float) - X axis of the move.</li><li>y (float) - Y axis of the move.</li><li>z (float) - Z axis of the move.</li> |
| endmove | Invoked when a move is completed. | None. | None. |


* move - Invoked when a move is performed. On a desktop platform, this is triggered by the WASD/Arrow keys.

  Required Arguments:

  * None.

  Callback Arguments:

  * x: float - X axis of the move.

  * y: float - Y axis of the move.

  * z: float - Z axis of the move.

* endmove - Invoked when a move is completed.

  Required Arguments:

  * None.

  Callback Arguments:

  None.

* look - Invoked when a look is performed. On a desktop platform, this is triggered by a mouse move.

  Required Arguments:

  * None.

  Callback Arguments:

  * x: float - X axis of the look.

  * y: float - Y axis of the look.

  * z: float - Z axis of the look.

* endlook- Invoked when a look is completed.

  Required Arguments:

  * None.

  Callback Arguments:

  * None.

* key - Invoked when the specified key is pressed.

  Required Arguments:
  
  * key: string - The key to listen for.

  Callback Arguments:

  * None.

* endkey - Invoked when the specified key press is completed.

  Required Arguments:

  * key: string - The key to listen for.

  Callback Arguments:

  * None.

* left - Invoked when the left key is pressed. On a desktop platform, this is triggered by the left mouse button.

  Required Arguments:

  * None.

  Callback Arguments:

  * None.

* endleft - Invoked when the left key is released.

  Required Arguments:

  * None.

  Callback Arguments:

  * None.

* middle - Invoked when the middle key is pressed. On a desktop platform, this is triggered by the middle mouse button.

  Required Arguments:

  * None.

  Callback Arguments:

  * None.

* endmiddle - Invoked when the middle key is released.

  Required Arguments:

  * None.

  Callback Arguments:

  * None.

* right - Invoked when the right key is pressed. On a desktop platform, this is triggered by the right mouse button.

  Required Arguments:

  * None.

  Callback Arguments:

  * None.

* endright - Invoked when the right key is released.

  Required Arguments:

  * None.

  Callback Arguments:

  * None.