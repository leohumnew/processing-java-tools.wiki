## UIManager
This is a non-static class to manage a group of UI elements that will appear on-screen at the same time.
The `add` method can be called to add a new UI element to the manager. `clearUIElements` will empty the array which stores them. `render` should be called every frame to update the active elements.
### UIElement
All UI elements should extend this interface, containing the compulsory method `render`, that will render the element at the saved location.
#### Button
This parent class should not be used. `Button` contains the basic functionality for a button and is extended by two others:
* `TextButton`: A simple button that has only text against a basic background.
* `ImgButton`: A button that takes 3 images to display: the basic button, a hovered variant, and a pressed variant.

Both buttons require a callback function to be passed to them, in the form of a `Consumer<Integer>` functional interface.
> Example:  
`Consumer<Integer> buttonClick = i -> println(i);`  
`UIManager.add(new TextButton(x, y, width, height, #ffffff, "text", buttonClick));`

#### Text
Displays simple text.
#### FPSCounter
Displays the current FPS.

***

## FadeManager
This class can be used to fade between screens easily. The duration of the fade is set in the constructor, in milliseconds.
### fade
This method is used to initialize a fade, taking as input a function that will be called at the half-way point in the form of a `Consumer<Integer>`, as well as an integer value to pass to it.
> Example:  
`FadeManager fadeManager = new FadeManager(2000);`  
`fadeManager.fade(callback, 0)`

### update
This should be called every frame and will update the fade accordingly.