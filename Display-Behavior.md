The dialogs and notifications shown by `super` may be ignored by the user, thus preventing the update workflow from continuing. To help cope with users who ignore `super` messaging you can adjust several options that affect the behavior of these dialogs and notifications.

Note that options differ between interactive dialogs (that appear in the middle of the screen and are expecting a response from the user) and temporary notifications (that appear in the top right and dissmiss automatically). There are also two display mechanisms supported by `super`; [IBM Notifier](https://github.com/IBM/mac-ibm-notifications) (the default on macOS 10.15 and newer) and `jamfHelper` via computers managed by [Jamf Pro](https://www.jamf.com/products/jamf-pro/). Detailed documentation regarding customizing other display interface options (like using a custom display icon) can be [found here](https://github.com/Macjutsu/super/wiki/Display-Customization), and customizing the display language can be [found here](https://github.com/Macjutsu/super/wiki/Display-Language).

## Defer Dialog Timeout

Sets an automatic timeout for the defer dialog in seconds. The countdown of the timeout is displayed in the defer dialog.

__Command option example:__  
`--defer-dialog-timeout=600`

__Command option example:__  
`--defer-dialog-timeout=X`

__Configuration profile example:__  
`<key>DeferDialogTimeout</key>`  
`<string>600</string>`

If the defer dialog timeout expires then the "Defer" button is automatically selected. This also increments the counter of any `--soft-count` or `--hard-count` [deferral count deadlines](https://github.com/Macjutsu/super/wiki/Deferral-Count-Deadlines).

Timeouts less than 60 seconds or more than 86400 seconds (1 day) are rounded accordingly. If you are also using the `--menu-defer` and`--display-accessory` options, a limitation of IBM Notifier prevents the timeout countdown from being displayed in the defer dialog. However, the timeout still expires in the specified time.

__Defer dialog with a display timeout__
![Defer dialog with a display timeout](https://github.com/Macjutsu/super/blob/main/Images/TimeoutDefer.png)

## Soft Deadline Dialog Timeout

Sets an automatic timeout for the soft deadline restart dialog in seconds. The countdown of the timeout is displayed in the soft deadline restart dialog.

__Command option example:__  
`--soft-dialog-timeout=600`

__Command option disable example:__  
`--soft-dialog-timeout=X`

__Configuration profile example:__  
`<key>SoftDialogTimeout</key>`  
`<string>600</string>`

If the soft dialog timeout expires then the "Restart" button is automatically selected. In other words, if you set the `--soft-dialog-timeout` option along with any of the `--soft-count`, `--soft-days`, or `--soft-date` options then you are effectively setting the behavior to act as a hard deadline after the soft dialog timeout expires.

Timeouts less than 60 seconds or more than 86400 seconds (1 day) are rounded accordingly. If you are also using the `--menu-defer` and`--display-accessory` options, a limitation of IBM Notifier prevents the timeout countdown from being displayed in the soft deadline dialog. However, the timeout still expires in the specified time.

__Soft deadline dialog with a display timeout__
![Soft deadline dialog with a display timeout](https://github.com/Macjutsu/super/blob/main/Images/TimeoutSoft.png)

## User Authentication Dialog Timeout

On Mac computers with Apple Silicon, the number of seconds to wait for the user to successfully authenticate when presented with the user authenticated dialog. This dialog does not show a visual countdown of the timeout.

__Command option example:__  
`--user-auth-timeout=600`

__Command option disable example:__  
`--user-auth-timeout=X`

__Configuration profile example:__  
`<key>UserAuthTimeout</key>`  
`<string>600</string>`

Using this option overrides the default user authentication timeout which is set to 3600 seconds (1 hour) via the `$userAuthTimeoutSECONDS` script parameter. If the user doesn't authenticate the macOS update/upgrade within this timeout then the workflow exits and tries again later based on the [error deferral timer](https://github.com/Macjutsu/super/wiki/Deferral-Options#error-deferral-timer).

Times less than 120 seconds or more than 86400 seconds (1 day) are rounded accordingly. If you are also using the `--display-accessory` option, a limitation of IBM Notifier prevents the timeout countdown from being displayed in the user authentication dialog. However, the timeout still expires in the specified time.

__User authentication dialog__
![User authentication dialog](https://github.com/Macjutsu/super/blob/main/Images/UserAuthDefaultDialog.png)

## Display Redraw

If a user choses to ignore a dialog or notification (for example, they moved it offscreen) this specifies the number of seconds to wait before closing and then reopening the dialog or notification, thus redrawing it back to it's original open position.

__Command option example:__  
`--display-redraw=60`

__Command option disable example:__  
`--display-redraw=X`

__Configuration profile example:__  
`<key>DisplayRedraw</key>`  
`<string>60</string>`

Avoid low numbers as re-centering results in a "flash" of the dialog. Also when the `--display-redraw`option is used along with `--defer-dialog-timeout`, `--soft-dialog-timeout`, or `--user-auth-timeout` options, display timeout seconds that are too low are automatically corrected to equal three times the display redraw seconds. This correction results in dialogs redrawing twice before the timeout expires.

## Display Dialogs and Notifications Silently

Do not play the system alert sound when opening `super` dialogs and notifications.

__Command option example:__  
`--display-silently` or `-Q`

__Command option disable examples:__  
`--display-silently-off` or `-q`

__Configuration profile example:__  
`<key>DisplaySilently</key>`  
`<true/>`

The option to display silently is not possible when using `jamfHelper` on older systems (macOS 10.14 and earlier) or when also using the `--prefer-jamf-helper` option.

## Prefer `jamfHelper` Dialogs and Notifications

For computers managed by [Jamf Pro](https://www.jamf.com/products/jamf-pro/), use `jamfHelper` instead of [IBM Notifier](https://github.com/IBM/mac-ibm-notifications) for update dialogs and notifications.

__Command option examples:__  
`--prefer-jamf-helper` or `-J`

__Command option disable examples:__  
`--prefer-jamf-helper-off` or `-j`

__Configuration profile example:__  
`<key>PreferJamfHelper</key>`  
`<true/>`

This can be helpful when using [test mode](https://github.com/Macjutsu/super/wiki/Testing-And-Validation) to simulate how update dialogs and notifications appear on systems that don't have IBM Notifier. Older systems (macOS 10.14 and earlier) are not compatible with IBM Notifier. Network issues can also prevent `super` from being able to automatically install a valid copy of IBM Notifier.

### However, `jamfHelper` is limited in functionality compared to IBM Notifier (the default for `super`). Functions that are not possible when using `jamfHelper` include; `--display-silently`, `--help-button`, `--warning-button`, all `--display-accessory` options, and the ability to show the Apple Silicon user authentication dialog.