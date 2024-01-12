## UIManager
This is a non-static class to manage a group of UI elements that will appear on-screen at the same time.
The `add` method can be called to add a new UI element to the manager. `clearUIElements` will empty the array which stores them. `render` should be called every frame to update the active elements.
### UIElement
All UI elements should extend this interface, containing the compulsory method `render`, that will render the element at the saved location.
#### TextButton
A simple button that has only text against a basic background.
#### ImgButton
A button that takes 3 images to display: the basic button, a hovered variant, and a pressed variant.
#### Text
Displays simple text.
#### FPSCounter
Displays the current FPS.
## FadeManager
This class can be used to fade between screens easily. The duration of the fade is set in the constructor, in milliseconds.
### fade
This method is used to initialize a fade, taking as input a function that will be called at the half-way point, as well as an integer value to pass to it.
### update
This should be called every frame and will update the fade accordingly.