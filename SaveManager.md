This code defines a static `SaveManager` class, designed to manage the saving and loading of settings or other data. 

The `SAVE_FILE` constant is defined to hold the name of the file where the settings will be saved.

## createSave
The `createSave` method returns a byte array representing the default settings. This method is private and should not be used.

##loadSave
The `loadSave` method attempts to load the settings from the save file. If the file exists, it loads the settings into the SaveManager. If the file does not exist, it creates a new save file with the default settings.

## saveSave
The `saveSave` method saves the current settings to the save file. It takes a `PApplet` (the main Processing sketch) and a byte array (the data to save) as parameters.

## getSetting
The `getSetting` method returns the value of a specific setting. It takes an integer as a parameter, which should correspond to one of the values in the `Setting` enum. In should therefore be called using this enum, for example `getSetting(SaveManager.Setting.FULLSCREEN)`. It returns the value of the setting as an integer.