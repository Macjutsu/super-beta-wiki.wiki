If there is no actively logged in user (the system is at the login window) then the `super` workflow automatically downloads and installs any macOS updates requiring a restart. Conversely, if a user is actively logged in and the `super` workflow has successfully downloaded an update that requires a restart, then the default behavior is to ask the user if they want to restart now or defer until later.

Days deadlines allow you to specify the maximum number of days after that the user is allowed to defer after the "zero day". As a default, the zero day is automatically set [but it can be overridden via the `--workflow-zero-date-manual` option](https://github.com/Macjutsu/super-beta-wiki/wiki/Alternate-Workflows). You can set multiple days deadlines with one of each type; focus, soft, and hard.

__Days deadline dialog__
![Days deadline dialog](https://github.com/Macjutsu/super/blob/main/Images/DaysDateDialog.png)

## Focus Days Deadline

The maximum number of days that automatic deferrals are allowed if the system is in user-enabled Focus/Do Not Disturb or when a process has requested that the display not go to sleep (for example, during an active meeting). After the focus days deadline has passed, the update restart dialogs always appear even if the user is in Focus/Do Not Disturb.

__Command option example:__  
`--deadline-days-focus=3`

__Command option disable example:__  
`--deadline-days-focus=X`

__Configuration Profile Example:__  
`<key>DeadlineDaysFocus</key>`  
`<string>3</string>`

When used along with the `--deadline-days-soft` or `--deadline-days-hard` options, logically the `--deadline-days-focus` value must always be the least number of days. Also, other maximum [count deadlines](https://github.com/Macjutsu/super-beta-wiki/wiki/Count-Deadlines) or [date deadlines](https://github.com/Macjutsu/super-beta-wiki/wiki/Date-Deadlines) that have passed can override the focus days deadline.

You should also consider setting [the `--deferral-timer-focus` option](https://github.com/Macjutsu/super-beta-wiki/wiki/Deferral-Behavior), otherwise the focus deferral timer is based on [the default deferral timer](https://github.com/Macjutsu/super-beta-wiki/wiki/Deferral-Behavior).

When using [test mode](https://github.com/Macjutsu/super-beta-wiki/wiki/Testing-And-Validation), you can simulate being past the maximum focus days deadline by specifying a value of "0":  
`--deadline-days-focus=0`

## Soft Days Deadline

The maximum number of deferral days allowed before showing a soft deadline dialog. A soft deadline displays an interactive update restart dialog indicating that no more deferrals are allowed.

__Command option example:__  
`--deadline-days-soft=5`

__Command option disable example:__  
`--deadline-days-soft=X`

__Configuration Profile Example:__  
`<key>DeadlineDaysSoft</key>`  
`<string>5</string>`

When used along with the `--deadline-days-focus` or `--deadline-days-hard` options, logically the `--deadline-days-soft` value must always be more than the `--deadline-days-focus` value and less than the `--deadline-days-hard` value. Also, other maximum [count deadlines](https://github.com/Macjutsu/super-beta-wiki/wiki/Count-Deadlines) or [date deadlines](https://github.com/Macjutsu/super-beta-wiki/wiki/Date-Deadlines) that have passed can override the soft days deadline.

When using [test mode](https://github.com/Macjutsu/super-beta-wiki/wiki/Testing-And-Validation), you can simulate being past the maximum soft days deadline by specifying a value of "0":  
`--deadline-days-soft=0`

__Soft days deadline dialog__
![Soft days deadline dialog](https://github.com/Macjutsu/super/blob/main/Images/SoftDaysDialog.png)

## Hard Days Deadline

The maximum number of days allowed before before the computer automatically restarts for updates without asking the user for approval. However, the user is notified that a restart is pending.

__Command option example:__  
`--deadline-days-hard=7`

__Command option disable example:__  
`--deadline-days-hard=X`

__Configuration Profile Example:__  
`<key>DeadlineDaysHard</key>`  
`<string>7</string>`

When used along with the `--deadline-days-focus` or `--deadline-days-soft` options, logically the `--deadline-days-hard` value must always be the most number of days. Also, other maximum [count deadlines](https://github.com/Macjutsu/super-beta-wiki/wiki/Count-Deadlines) or [date deadlines](https://github.com/Macjutsu/super-beta-wiki/wiki/Date-Deadlines) that have passed can override the soft days deadline.

When using [test mode](https://github.com/Macjutsu/super-beta-wiki/wiki/Testing-And-Validation), you can simulate being past the maximum hard days deadline by specifying a value of "0":  
`--deadline-days-hard=0`

__Hard days deadline notification__
![Hard days deadline notification](https://github.com/Macjutsu/super/blob/main/Images/HardDaysNotification.png)

## Apple Silicon User Authentication

On Mac computers with Apple silicon, [if user authentication credentials are needed](https://github.com/Macjutsu/super-beta-wiki/wiki/Apple-Silicon-Local-Credentials), then the user is prompted for their local password even if a soft or hard days deadline has passed.

__Days deadline user authentication dialog__
![Days deadline user authentication dialog](https://github.com/Macjutsu/super/blob/main/Images/UserAuthDaysDialog.png)

## Restart All Days Deadlines

Use this option to restart the automatically selected zero day date and time, thus allowing for the maximum number of days allowed for deferral again.

__Command option example:__  
`--deadline-days-restart-all`

This option can not be set via a MDM configuration profile. However, if you also use [the manual `--workflow-zero-date-manual` option to override the automatically selected zero day](https://github.com/Macjutsu/super-beta-wiki/wiki/Alternate-Workflows), this also overrides the restart days deadlines option.

## Delete All Days Deadlines

Delete all locally set maximum days deadlines, thus returning to the default of an unlimited number of days allowed for deferrals.

__Command option example:__  
`--deadline-days-delete-all`

This option can not be set via a MDM configuration profile. However, any other deadline options that are specified via [a `super` MDM configuration profile](https://github.com/Macjutsu/super-beta-wiki/wiki/Configure-Settings#mdm-configuration-profile) remain in effect.