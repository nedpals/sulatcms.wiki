SulatCMS's plugin system allows you to extend the functionality of the application. Below are the API's used to power and make the plugins work.

This is just the initial implementation of the plugin system API. The functions may change, renamed, or added before the initial stable release.
***
## `activatePlugin(name = String)`
- Activates a deactivated plugin.
- Parameters:
  - `name`: Name of the plugin.

## `deactivatePlugin(name = String)`
- Activates an activated plugin.
- Parameters:
  - `name`: Name of the plugin.

## `fire(name = String, context = Array)`
- Executes an event/function of all the plugins.
- Parameters:
  - `name`: Name of the function/event that needs to be fired. If the function/event is contained in a group, it must be preceded with the group name, followed by a period, then the function to be executed.
  - `context`: Data/functions that will be used inside the event. Take note regardless of how many data/functions will be used inside that event, it must still be passed with an array.

## `initializePlugin(name = String)`
- Initializes a specific activated plugin. 
- Parameters:
  - `name`: Name of the plugin.

## `initializePlugins()`
- Initializes all activated plugins. Usually loaded before the applications loads.

## `registerPlugin(name = String, pluginObj = Object)`
- Creates a new SulatCMS plugin.
- Parameters:
  - `name`: Name of the plugin.
  - `pluginObj`: The plugin's contents. This is where you will put the functions, hooks, and, etc. that extends the application.
