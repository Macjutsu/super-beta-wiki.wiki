If there is no actively logged in user (the system is at the login window) then the `super` workflow automatically downloads and installs any macOS updates requiring a restart. Conversely, if a user is actively logged in and the `super` workflow has successfully downloaded an update that requires a restart, then the default behavior is to ask the user if they want to restart now or defer until later.

Regardless of the user being logged in or not, there are a variety of reasons why `super` may automatically defer the update workflow until a later time. For example, if `super` detects an error then it automatically defers until later. More commonly though, an active user is choosing to defer an update restart until later.

## Default Deferral Timer

The number of seconds to defer until the next update workflow attempt if a user choses not to update restart.

__Command option example:__  
`--default-defer=7200`

__Command option disable example:__  
`--default-defer=X`

__Configuration profile example:__  
`<key>DefaultDefer</key>`  
`<string>7200</string>`

Using this option overrides the default deferral time which is set to 3600 seconds (1 hour) via the `$defaultDeferSECONDS` script parameter. Also see the `--menu-defer` option to display a pop-up menu allowing the user to select an alternate deferral time. Times less than 120 seconds or more than 86400 seconds (1 day) are rounded accordingly.

__Update dialog with a 2 hour defer button__
![Update dialog with a 2 hour defer button](https://github.com/Macjutsu/super/blob/main/Images/DefaultDeferDialog.png)

## Focus Deferral Timer

The number of seconds to defer automatically if the system is in user-enabled Focus/Do Not Disturb or when a process has requested that the display not go to sleep (for example, during an active meeting).

__Command option example:__  
`--focus-defer=7200`

__Command option disable example:__  
`--focus-defer=X`

__Configuration profile example:__  
`<key>FocusDefer</key>`  
`<string>7200</string>`

With this option you should also consider using the `--focus-count`, `--focus-days`, or `--focus-date` options to ensure users are offered a chance to defer before an update restart is automatically enforced via soft or hard deadlines. Times less than 120 seconds or more than 86400 seconds (1 day) are rounded accordingly.

## Menu Deferral Timer

Display a deferral time pop-up menu in the non-deadline update restart dialog that allows the user to override the `--default-defer` timer.

__Command option example:__  
`--menu-defer=300,1800,3600,7200`

__Command option disable example:__  
`--menu-defer=X`

__Configuration profile example:__  
`<key>MenuDefer</key>`  
`<string>300,1800,3600,7200</string>`

The time selections are specified with one or more number of seconds that are comma separated with no spaces. The first number in the list is the default selection for the menu, thus it is automatically selected if you also set [the `--defer-dialog-timeout` option](https://github.com/Macjutsu/super/wiki/Display-Behavior#defer-dialog-timeout). Times less than 120 seconds or more than 86400 seconds (1 day) are rounded accordingly.

__Update dialog with pop-up deferral menu__
![Update dialog with pop-up deferral menu](https://github.com/Macjutsu/super/blob/main/Images/MenuDeferDialog.png)

## Error Deferral Timer

The number of seconds to defer if `super` detects an error in the workflow (for example, network or MDM connectivity issues).

__Command option example:__  
`--Error-defer=7200`

__Command option disable example:__  
`--Error-defer=X`

__Configuration profile example:__  
`<key>ErrorDefer</key>`  
`<string>7200</string>`

Using this option overrides the default error deferral time which is set to 3600 seconds (1 hour) via the `$errorDeferSECONDS` script parameter. Times less than 120 seconds or more than 86400 seconds (1 day) are rounded accordingly.

## Recheck Deferral Timer

The number of seconds to defer if no software updates are available or allowed. Enabling this option results in `super` acting as a permanent agent that checks for software updates on a regular basis.

__Command option example:__  
`--recheck-defer=86400`

__Command option disable example:__  
`--recheck-defer=X`

__Configuration profile example:__  
`<key>RecheckDefer</key>`  
`<string>86400</string>`

Logically, this option can not be used along with the `--skip-updates` option. Times less than 120 seconds or more than 2628288 seconds (30 days) are rounded accordingly.

## Delete all deferral timers

Delete all locally set deferral options, resulting in only the default and error deferrals, which are both set to a 3600 seconds (1 hour) default.

__Command option example:__  
`--delete-deferrals`

This option can not be set via a MDM configuration profile. However, any other deferral options that are specified via [a `super` MDM configuration profile](https://github.com/Macjutsu/super/wiki/Configure-Settings#mdm-configuration-profile) remain in effect.