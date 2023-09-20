If there is no actively logged in user (the system is at the login window) then the `super` workflow automatically downloads and installs any macOS updates requiring a restart. Conversely, if a user is actively logged in and the `super` workflow has successfully downloaded an update that requires a restart, then the default behavior is to ask the user if they want to restart now or defer until later.

Deferral days deadlines allow you to specify the maximum number of days after that the user is allowed to defer after the "zero day". As a default, the zero day is automatically set to the date and time when `super` identifies (via local `softwarupdate`) that a restart-required software update is available. You can set multiple deferral days deadlines with one of each type; focus, soft, and hard.

__Days deadline dialog__
![Days deadline dialog](https://github.com/Macjutsu/super/blob/main/Images/DaysDateDialog.png)

## Focus Days Deadline

The maximum number of days that automatic deferrals are allowed if the system is in user-enabled Focus/Do Not Disturb or when a process has requested that the display not go to sleep (for example, during an active meeting). After the focus days deadline has passed, the update restart dialogs always appear even if the user is in Focus/Do Not Disturb.

__Command option example:__  
`--focus-days=3`

__Command option disable example:__  
`--focus-days=X`

__Configuration Profile Example:__  
`<key>FocusDays</key>`  
`<string>3</string>`

When used along with the `--soft-days` or `--hard-days` options, logically the `--focus-days` value must always be the least number of days. Also, other maximum [count deadlines](https://github.com/Macjutsu/super/wiki/Deferral-Count-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Deferral-Date-Deadlines) that have passed can override the focus days deadline.

You should also consider setting the `--focus-defer` option, otherwise the focus deferral timer is based on [the `--default-defer` timer](https://github.com/Macjutsu/super/wiki/Deferral-Options).

When using [test mode](https://github.com/Macjutsu/super/wiki/Testing-And-Validation), you can simulate being past the maximum focus days deadline by specifying a value of "0":  
`--focus-days=0`

## Soft Days Deadline

The maximum number of deferral days allowed before showing a soft deadline dialog. A soft deadline displays an interactive update restart dialog indicating that no more deferrals are allowed.

__Command option example:__  
`--soft-days=5`

__Command option disable example:__  
`--soft-days=X`

__Configuration Profile Example:__  
`<key>SoftDays</key>`  
`<string>5</string>`

When used along with the `--focus-days` or `--hard-days` options, logically the `--soft-days` value must always be more than the `--focus-days` value and less than the `--hard-days` value. Also, other maximum [count deadlines](https://github.com/Macjutsu/super/wiki/Deferral-Count-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Deferral-Date-Deadlines) that have passed can override the soft days deadline.

When using [test mode](https://github.com/Macjutsu/super/wiki/Testing-And-Validation), you can simulate being past the maximum soft days deadline by specifying a value of "0":  
`--soft-days=0`

__Soft days deadline dialog__
![Soft days deadline dialog](https://github.com/Macjutsu/super/blob/main/Images/SoftDaysDialog.png)

## Hard Days Deadline

The maximum number of days allowed before before the computer automatically restarts for updates without asking the user for approval. However, the user is notified that a restart is pending.

__Command option example:__  
`--hard-days=7`

__Command option disable example:__  
`--hard-days=X`

__Configuration Profile Example:__  
`<key>HardDays</key>`  
`<string>7</string>`

When used along with the `--focus-days` or `--soft-days` options, logically the `--hard-days` value must always be the most number of days. Also, other maximum [count deadlines](https://github.com/Macjutsu/super/wiki/Deferral-Count-Deadlines) or [date deadlines](https://github.com/Macjutsu/super/wiki/Deferral-Date-Deadlines) that have passed can override the soft days deadline.

When using [test mode](https://github.com/Macjutsu/super/wiki/Testing-And-Validation), you can simulate being past the maximum hard days deadline by specifying a value of "0":  
`--hard-days=0`

__Hard days deadline notification__
![Hard days deadline notification](https://github.com/Macjutsu/super/blob/main/Images/HardDaysNotification.png)

## Apple Silicon User Authentication

On Mac computers with Apple silicon, [if no update credentials are provided for enforcement](https://github.com/Macjutsu/super/wiki/Requirements), then the user is prompted for their local password even if a soft or hard days deadline has passed.

__Days deadline user authentication dialog__
![Days deadline user authentication dialog](https://github.com/Macjutsu/super/blob/main/Images/UserAuthDaysDialog.png)

## Manual zero day override

Instead of having the days deadline counter automatically select the day zero date, this option sets a specific date and time as day zero.

__Command option example:__  
`--zero-day=2022-09-01:12:00`

__Command option disable example:__  
`--zero-day=X`

__Configuration Profile Example:__  
`<key>ZeroDay</key>`  
`<string>2022-09-01:12:00</string>`

__Note that you need to manually update this value every time you want to set a new day zero.__

## Restart All Deferral Days Counters

Use this option to restart the automatically selected zero day date and time, thus allowing for the maximum number of days allowed for deferral again.

__Command option example:__  
`--restart-days`

This option can not be set via a MDM configuration profile. However, if you also use the manual `--zero-day` option to override the automatically selected zero day, as this also overrides the restart days option.

## Delete All Days Deadlines

Delete all locally set maximum days deadlines and manual day zero date, thus returning to the default of an unlimited number of days allowed for deferrals.

__Command option example:__  
`--delete-days`

This option can not be set via a MDM configuration profile. However, any other deferral options that are specified via [a `super` MDM configuration profile](https://github.com/Macjutsu/super/wiki/Configure-Settings#mdm-configuration-profile) remain in effect.