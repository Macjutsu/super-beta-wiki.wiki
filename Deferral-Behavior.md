If there is no actively logged in user (the system is at the login window) then the `super` workflow automatically downloads and installs any macOS updates requiring a restart. Conversely, if a user is actively logged in and the `super` workflow has successfully downloaded an update that requires a restart, then the default behavior is to ask the user if they want to restart now or defer until later.

Regardless of the user being logged in or not, there are a variety of reasons why `super` may automatically defer the update workflow until a later time. For example, if `super` detects an error then it automatically defers until later. More commonly though, an active user is choosing to defer an update restart until later.

Also, because the deferral options do not specify a weekday or time of day, [the `--schedule-workflow-active` option](https://github.com/Macjutsu/super/wiki/Workflow-Schedule-Behavior#schedule-workflow-active) can be used to ensure that deferred dialogs and notifications fall within your specified times.

## Automatic macOS Setup Assistant Deferral

If `super` is installed during new system provisioning then it automatically defers until later.

Specifically, `super` looks for the macOS Setup Assistant "done file". If that file is not present on the system then the `super` workflow is automatically defer based on [the `--deferral-timer-default` option](https://github.com/Macjutsu/super/wiki/Workflow-Schedule-Behavior#deferral-timer-default) or the default of 60 minutes.

In other words, it's safe to install super during macOS onboarding (including [Automatic Device Enrollment](https://support.apple.com/guide/security/automated-device-enrollment-secc2cd563ef/web) workflows) so that it's ready for use on new systems as soon as possible.

## Default Deferral Timer

The number of minutes to defer until the next update workflow attempt if a user choses not restart.

__Command option example:__  
`--deferral-timer-default=120`

__Command option disable example:__  
`--deferral-timer-default=X`

__Configuration profile example:__  
`<key>DeferralTimerDefault</key>`  
`<string>120</string>`

Using this option overrides the default deferral time which is set to 60 minutes (1 hour). Times less than 2 minutes or more than 10080 minutes (1 week) are rounded accordingly. Also, if any [days](https://github.com/Macjutsu/super/wiki/Days-Deadlines) or [date](https://github.com/Macjutsu/super/wiki/Date-Deadlines) deadline options are sooner than the default deferral timer then it's reduced to match the closest deadline.

Setting this option also affects the focus deferral timer when any focus deadlines are enabled but you have not specified the `--deferral-timer-focus` option. Further, setting this option also affects the error deferral time unless you specify the `--deferral-timer-error` option. Finally, this deferral timer is automatically selected if you also specify [a dialog timeout option](https://github.com/Macjutsu/super/wiki/Dialog-Timeouts).

## Menu Deferral Timer

Display a deferral time pop-up menu in the non-deadline restart dialog that allows the user to override the `--deferral-timer-default` timer.

__Command option example:__  
`--deferral-timer-menu=5,30,60,120`

__Command option disable example:__  
`--deferral-timer-menu=X`

__Configuration profile example:__  
`<key>DeferralTimerMenu</key>`  
`<string>5,30,60,120</string>`

The time selections are specified with one or more number of minutes that are comma separated with no spaces. Times less than 2 minutes or more than 10080 minutes (1 week) are rounded accordingly. Also, if any [days](https://github.com/Macjutsu/super/wiki/Days-Deadlines) or [date](https://github.com/Macjutsu/super/wiki/Date-Deadlines) deadline options are sooner than any menu deferral timer item then it's reduced to match the closest deadline.

The first number in the list is the default selection for the menu, thus it's automatically selected if the user doesn't choose another time from the menu or you also specify [a dialog timeout option](https://github.com/Macjutsu/super/wiki/Dialog-Timeouts).

__The deferral menu in an update dialog__

![The deferral menu in an update dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/Deferral-Menu-Update-Dialog.png)

## Focus Deferral Timer

The number of minutes to defer automatically if the user has enabled Focus/Do Not Disturb or when a process has requested that the display not go to sleep (for example, during an active meeting).

__Command option example:__  
`--deferral-timer-focus=120`

__Command option disable example:__  
`--deferral-timer-focus=X`

__Configuration profile example:__  
`<key>DeferralTimerFocus</key>`  
`<string>120</string>`

With this option you must also specify at least one of the deadline focus options; `--deadline-count-focus`, `--deadline-days-focus`, or `--deadline-date-focus`. Times less than 2 minutes or more than 10080 minutes (1 week) are rounded accordingly. Also, if any [days](https://github.com/Macjutsu/super/wiki/Days-Deadlines) or [date](https://github.com/Macjutsu/super/wiki/Date-Deadlines) deadline options are sooner than the focus deferral timer then it's reduced to match the closest deadline.

## Error Deferral Timer

The number of minutes to defer if `super` detects an error in the workflow (for example, network or MDM connectivity issues).

__Command option example:__  
`--deferral-timer-error=120`

__Command option disable example:__  
`--deferral-timer-error=X`

__Configuration profile example:__  
`<key>DeferralTimerError</key>`  
`<string>120</string>`

Using this option overrides the default error deferral time which is set to the same value as the `--deferral-timer-default` option. Times less than 2 minutes or more than 10080 minutes (1 week) are rounded accordingly.

## Workflow Relaunch Deferral Timer

The number of minutes to defer if no software updates are available or allowed. Enabling this option results in `super` acting as a permanent agent that checks for software updates on a regular basis.

__Command option example:__  
`--deferral-timer-workflow-relaunch=1440`

__Command option disable example:__  
`--deferral-timer-workflow-relaunch=X`

__Configuration profile example:__  
`<key>DeferralTimerWorkflowRelaunch</key>`  
`<string>1440</string>`

Using this option overrides the default workflow relaunch time which is set to 360 minutes (6 hours). Times less than 2 minutes or more than 43200 minutes (30 days) are rounded accordingly.

Logically, this option can not be used along with the `--skip-updates` option. 

## Reset All Deferral Timers

Reset all locally set deferral timer options to their default setting.

__Command option example:__  
`--deferral-timer-reset-all`

This option can not be set via a MDM configuration profile. However, any other deferral options that are specified via [a `super` MDM configuration profile](https://github.com/Macjutsu/super/wiki/Configure-Settings#mdm-configuration-profile) remain in effect.
