# Settings

The settings page is quite simple to work with, just change whatever setting you want to change and the change will be applied instantly.

There is just one special case, where this is not true, when changing any settings that belongs to the original SA-MP launcher, GTA SA will require a restart. Those settings are called `legacy Settings`.

# Restoring to default

As of now, this feature hasn't been implemented yet, but it will most likely be included in the next release.

# Explanation of the single settings

## General

### Custom SA-MP Path
> The SA-MP Path will tell the launcher where your San Andreas Multiplayer installation lies, the launcher needs that in order to launch SA-MP and change the SA-MP version if wanted by the user.
> This path will be automatically detected and may only have to be set manually if multiple SA-MP installations exist or if SA-MP couldn't be automatically detected.

### Remember last view
> On the left side of the application you see the menu bar, whenever clicking one of the menu items, another view opens. If this setting is enabled, on startup the client will automatically use the last view that has been used.

## SA-MP

Taken from (http://wiki.sa-mp.com/wiki/Sa-mp.cfg)

| Name | Description |
| ---- | ----------- |
| pagesize | This allows players to set the number of lines displayed in the chat window. It may be set between 10 and 20 lines. The default is 10 lines. This option can be set in-game using the client-side /pagesize command. |g
| fpslimit | This allows players to set a specific FPS limit, when the frame limiter option is enabled in the GTA:SA menu. Values accepted are 20 to 90. The default set by SA-MP is 50. This option can be changed in-game with the client-side /fpslimit command. |
| disableheadmove | This option controls whether player's heads move in the direction they are looking. 1 disables head movements, 0 enables it. This option can be toggled in-game with the client-side /headmove command. |
| timestamp | This allows players to show a local timestamp at the side of chat messages. 1 enables timestamps, and 0 disables them. This can be toggled in-game using the client-side /timestamp command. |
| ime | This controls whether the chat window input supports Input Method text editing and language switching. 1 enables IME, 0 disables it. |

## Appearance

### Dark Theme
> Disables or enables the Dark Theme, this does not have any impact on the way you use the application, it's purely visual.

## Permissions

### Allow this application to shut down San Andreas Multiplayer Client

> If this setting is enabled, the SA-MP client will automatically be shut down if necessary for further action.


### Allow this application to shut down Grand Theft Auto: San Andreas

> If this setting is enabled, Grand Theft Auto: San Andreas will automatically shutdown if necessary for further action.

> Further action for example would be trying to connect to a server or changing the SA-MP version.

## Updates

### Show change log after the application has been updated

> After successfully updating the application, a tray notification will show that when clicked displays a dialog containing the change log.

## Downloads

### Allow caching downloaded SA-MP versions

> If this is enabled, any SA-MP version you install, will automatically be cached and reused the next time u decide to install the same version again.