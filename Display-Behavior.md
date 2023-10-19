The dialogs and notifications displayed by `super` may be ignored by the user, thus preventing the workflow from continuing. To help cope with users who ignore `super` messaging you can adjust several options that affect the behavior of these dialogs and notifications.

Note that options differ between interactive dialogs (that appear in the middle of the screen and are expecting a response from the user) and temporary notifications (that normally appear in the top right and dissmiss automatically). Detailed documentation regarding customizing other display interface options (like using a custom display icon) can be [found here](https://github.com/Macjutsu/super-beta-wiki/wiki/Display-Customization), and customizing the display language can be [found here](https://github.com/Macjutsu/super-beta-wiki/wiki/Display-Language).

## Display Unmovable Dialogs and Notifications

Disable the user's ability to move `super` dialogs and notifications.

__Command option example:__  
`--display-unmovable=ALWAYS,SOFT,HARD,INSTALLNOW,DEFER,USERAUTH,POWER,STORAGE`

__Command option disable example:__  
`--display-unmovable=X`

__Configuration profile example:__  
`<key>DisplayUnmovable</key>`  
`<string>ALWAYS,SOFT,HARD,INSTALLNOW,DEFER,USERAUTH,POWER,STORAGE</string>`

Using this option disables the default behavior of allowing the user to move (by clicking and dragging from the titlebar) `super` dialogs and notifications. However, a user can still ignore the `super` dialog or notification if they enter full-screen mode after notifications or dialogs appear. Consider also using the `--display-hide-background` option to avoid this issue.

You can use any combination of the following display unmovable types:

- Disable the user's ability to move any dialog or notification:  
`--display-unmovable=ALWAYS`

- Disable the user's ability to move dialogs or notifications if a soft deadline has passed:  
`--display-unmovable=SOFT`

- Disable the user's ability to move dialogs or notifications if a hard deadline has passed:  
`--display-unmovable=HARD`

- Disable the user's ability to move dialogs or notifications during the install now workflow:  
`--display-unmovable=INSTALLNOW`

- Disable the user's ability to move the restart or defer dialog:  
`--display-unmovable=DEFER`

- Disable the user's ability to move the user authentication dialog:  
`--display-unmovable=USERAUTH`

- Disable the user's ability to move the power required dialog:  
`--display-unmovable=POWER`

- Disable the user's ability to move the insufficient storage dialog:  
`--display-unmovable=STORAGE`

## Display Hide Background

Hide the background while displaying `super` dialogs and notifications.

__Command option example:__  
`--display-hide-background=ALWAYS,SOFT,HARD,INSTALLNOW,DEFER,USERAUTH,POWER`

__Command option disable example:__  
`--display-hide-background=X`

__Configuration profile example:__  
`<key>DisplayUnmovable</key>`  
`<string>ALWAYS,SOFT,HARD,INSTALLNOW,DEFER,USERAUTH,POWER</string>`

Using this option hides all other windows (including full screen mode) and the background (via blur effect) while displaying `super` dialogs and notifications.

Note that it's not possible to hide the background while displaying the insufficient storage dialog. This is because it would prevent user from being able to access the built-in macOS Storage Settings (or Storage Manager on older macOS systems) to assist the user in removing unnecessary items.

You can use any combination of the following display hide background types:

- Hide the background while displaying any dialog or notification:  
`--display-hide-background=ALWAYS`

- Hide the background while displaying dialogs or notifications if a soft deadline has passed:  
`--display-hide-background=SOFT`

- Hide the background while displaying dialogs or notifications if a hard deadline has passed:  
`--display-hide-background=HARD`

- Hide the background while displaying dialogs or notifications during the install now workflow:  
`--display-hide-background=INSTALLNOW`

- Hide the background while displaying the restart or defer dialog:  
`--display-hide-background=DEFER`

- Hide the background while displaying the user authentication dialog:  
`--display-hide-background=USERAUTH`

- Hide the background while displaying the power required dialog:  
`--display-hide-background=POWER`

## Display Dialogs and Notifications Silently

Do not play the system alert sound when opening `super` dialogs and notifications.

__Command option example:__  
`--display-silently=ALWAYS,SOFT,HARD,INSTALLNOW,DEFER,USERAUTH,POWER,STORAGE`

__Command option disable example:__  
`--display-silently=X`

__Configuration profile example:__  
`<key>DisplaySilently</key>`  
`<string>ALWAYS,SOFT,HARD,INSTALLNOW,DEFER,USERAUTH,POWER,STORAGE</string>`

Using this option disables the default behavior of playing the system alert sound for `super` dialogs and notifications.

You can use any combination of the following display silently types:

- Do not play the system alert sound when opening any dialog or notification:  
`--display-silently=ALWAYS`

- Do not play the system alert sound when opening dialogs and notifications if a soft deadline has passed:  
`--display-silently=SOFT`

- Do not play the system alert sound when opening dialogs and notifications if a hard deadline has passed:  
`--display-silently=HARD`

- Do not play the system alert sound when opening dialogs and notifications during the install now workflow:  
`--display-silently=INSTALLNOW`

- Do not play the system alert sound when opening the restart or defer dialog:  
`--display-silently=DEFER`

- Do not play the system alert sound when opening the user authentication dialog:  
`--display-silently=USERAUTH`

- Do not play the system alert sound when opening the power required dialog:  
`--display-silently=POWER`

- Do not play the system alert sound when opening the insufficient storage dialog:  
`--display-silently=STORAGE`

## Display Notifications Centered

Display `super` notifications in the center of the screen.

__Command option example:__  
`--display-notifications-centered=ALWAYS,SOFT,HARD,INSTALLNOW`

__Command option disable example:__  
`--display-notifications-centered=X`

__Configuration profile example:__  
`<key>DisplayNotificationsCentered</key>`  
`<string>ALWAYS,SOFT,HARD,INSTALLNOW</string>`

Using this option overrides the default behavior of `super` notifications displaying in the top-right corner of the screen.

You can use any combination of the following display silently types:

- Display all notifications in the center of the screen:  
`--display-notifications-centered=ALWAYS`

- Display notifications in the center of the screen if a soft deadline has passed:  
`--display-notifications-centered=SOFT`

- Display notifications in the center of the screen if a hard deadline has passed:  
`--display-notifications-centered=HARD`

- Display notifications in the center of the screen during the install now workflow:  
`--display-notifications-centered=INSTALLNOW`

