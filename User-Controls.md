# User Controls

Access button states based on the names you gave the inputs.

## Button States
- btn: continuously pressed
- btnp: pressed during current frame
- btnr: released during current frame

## Gamepad

The `gamepad` module allows for easy access to gamepads if the browser supports it. 
Enable the gamepad in project settings to give you access to these objects on the global scope.

```
gamepads[id]; // get gamepad state, where id is in the range [0..4] (4 is computer keyboard)
gamepad; // merge states of all gamepads and return a global gamepad state
```

Gamepad state works like keyboard controls: You can get the state of each button, plus the values of analog controls.

```
var state = gamepads[0]; // get state of gamepad id 0

// buttons:
state.btn.A; // state of A button
state.btn.B; // state of B button
state.btn.X; // state of X button
state.btn.Y; // state of Y button
state.btn.start; // state of 'start' button
state.btn.back;  // state of 'back' button
state.btn.up;    // directional pad's up button
state.btn.down;  // directional pad's down button
state.btn.left;  // directional pad's left button
state.btn.right; // directional pad's right button
state.btn.lb; // left bumper button
state.btn.rb; // right bumper button
state.btn.lt; // left trigger button
state.btn.rt; // right trigger button

// button press and release.
// the structure is the same as state.btn but the values are true only
// on button press or release.
state.btnp; // button press
state.btnr; // button release

// analog values
state.x  // x axe value (first stick horizontal)
state.y  // y axe value (first stick vertical)
state.z  // z axe value (second stick horizontal)
state.w  // w axe value (second stick vertical)
state.lt // left trigger analog value
state.rt // right trigger analog value
```

## Default Pixelbox Project

Default buttons for keyboard

- `up`: ArrowUp
- `down`: ArrowDown
- `left`: ArrowLeft
- `right`: ArrowRight
- `A`: Space
- `B`: KeyX

## Configure your own inputs in the Pixelbox App:
Path: `Project` > `Settings` > `Controls`


### Option modules:

Enable/disable the module by clicking the box on the left of the module's name.


### Keyboard:

'+' button at the bottom of the button list adds a new button input.

Click the 'new' area to name the input.

Click the '--' or the '0' area to choose a key and set it as the input.

'X' button to the right deletes the input from the list.

Additional notes:

- Scroll down if you don't see the '+' button.

- If the button input isn't working when you run your project, check if the input appears in the list as it may not been saved correctly. Try re-entering the input again.


### Gamepads

Analog stick to dpad


### Pointer Events:

Allow multitouch

Disable context menu

Hide mouse pointer


## Input Examples:

```
if (btnp.up) {
    // do something when pressed
}
```


