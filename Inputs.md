The VEML document can specify a series of inputs that will be tied to script logic that gets executed whenever the input's state is changed. This page outlines the inputs defined by the VEML specification.

# Input types

| Input Name | Description | Required Arguments | Callback Arguments |
| ---------- | ----------- | ------------------ | ------------------ |
| move | Invoked when a move is performed. On a desktop platform, this is triggered by the WASD/Arrow keys. | None. | <li>x (float) - X axis of the move.</li><li>y (float) - Y axis of the move.</li><li>z (float) - Z axis of the move.</li> |
| endmove | Invoked when a move is completed. | None. | None. |
| look | Invoked when a look is performed. On a desktop platform, this is triggered by a mouse move. | None. | <li>x (float) - X axis of the look.</li><li>y (float) - Y axis of the look.</li><li>z (float) - Z axis of the look.</li> |
| endlook | Invoked when a look is completed. | None. | None. |
| key | Invoked when the specified key is pressed. | <li>key: string - The key to listen for.</li> | None. |
| endkey | Invoked when the specified key press is completed. | <li>key: string - The key to listen for.</li> | None. |
| left | Invoked when the left key is pressed. On a desktop platform, this is triggered by the left mouse button. | None. | None. |
| endleft | Invoked when the left key is released. | None. | None. |
| middle | Invoked when the middle key is pressed. On a desktop platform, this is triggered by the middle mouse button. | None. | None. |
| endmiddle | Invoked when the middle key is released. | None. | None. |
| right | Invoked when the right key is pressed. On a desktop platform, this is triggered by the right mouse button. | None. | None. |
| endright | Invoked when the right key is released. | None. | None. |