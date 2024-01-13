The static `Utilities` class contains several utility methods, such as for loading images and for checking if an array contains a specific value.

## Image loading
The `loadImagePngCpyPx` method is the core image loading method, and should not be used. It takes a `PApplet` instance, an input file path, dimensions of the image (width and height), and the number of divisions in the x and y directions (allowing the loading of images from a spritesheet). It creates an image from the file, scales it to the specified dimensions, and then divides it into smaller images based on the xNum and yNum parameters. These smaller images are stored in a `PImage` array. If an `InterruptedException` is thrown during the image loading process, the method attempts to load the image using the standard Processing `loadImage` method using the `PApplet` instance.

The `loadImagePng` methods are overloads that provide simpler interfaces for loading images, and should be used over `loadImagePngCpyPx`. They call `loadImagePngCpyPx` with appropriate parameters based on their own parameters. They should only be used asynchronously as they contain async method calls.
> Example:  
`Utilities.loadImagePng(this, "img.png", width, height)`

## Arrays
The `contains` method is a simple utility method for checking if an array contains a specific value. It iterates over the array and returns `true` if it finds the value, and `false` otherwise. This method is useful for quickly checking the presence of a value in an array without having to write the loop each time. There are two variants, one for Strings and one for integers.
> Example:  
`Utilities.contains(intArray, 0)`