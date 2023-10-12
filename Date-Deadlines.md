If there is no actively logged in user (the system is at the login window) then the `super` workflow automatically downloads and installs any macOS updates requiring a restart. Conversely, if a user is actively logged in and the `super` workflow has successfully downloaded an update that requires a restart, then the default behavior is to ask the user if they want to restart now or defer until later.

Date deadlines allow you to specify the final date and time when deferrals are allowed. You can set multiple date deadlines with one of each type; focus, soft, and hard.

__Date deadline dialog__
![Date deadline dialog](https://github.com/Macjutsu/super/blob/main/Images/DaysDateDialog.png)

## Focus Date Deadline

The last date and time when automatic deferrals are allowed if the system is in user-enabled Focus/Do Not Disturb or when a process has requested that the display not go to sleep (for example, during an active meeting). After the focus date deadline has passed, the update restart dialogs always appear even if the user is in Focus/Do Not Disturb.

__Command option example:__  
`--deadline-date-focus=2022-09-03:12:00`

__Command option disable example:__  
`--deadline-date-focus=X`

__Configuration profile example:__  
`<key>FocusDate</key>`  
`<string>2022-09-03:12:00</string>`

At a minimum, you must always specify "year-month-day". Hours are represented by a 24-hour clock, and any non-specified hours or minutes are rounded to "00". When used along with the `--deadline-date-soft` or `--deadline-date-hard` options, logically the `--deadline-date-focus` value must always be the earliest in time. Also, other maximum [count deadlines](https://github.com/Macjutsu/super-beta-wiki/wiki/Count-Deadlines) or [days deadlines](https://github.com/Macjutsu/super-beta-wiki/wiki/Days-Deadlines) that have passed can override the focus date deadline.

You should also consider setting [the `--deferral-timer-focus` option](https://github.com/Macjutsu/super-beta-wiki/wiki/Deferral-Behavior), otherwise the focus deferral timer is based on [the default deferral timer](https://github.com/Macjutsu/super-beta-wiki/wiki/Deferral-Behavior).

When using [test mode](https://github.com/Macjutsu/super-beta-wiki/wiki/Testing-And-Validation), you can simulate being past the focus date deadline by using a date and time value in the past:  
`--deadline-date-focus=2020-01-01`

## Soft Date Deadline

The last date and time before showing a soft deadline dialog. A soft deadline displays an interactive update restart dialog indicating that no more deferrals are allowed.

__Command option example:__  
`--deadline-date-soft=2022-09-05:12:00`

__Command option disable example:__  
`--deadline-date-soft=X`

__Configuration profile example:__  
`<key>SoftDate</key>`  
`<string>2022-09-05:12:00</string>`

At a minimum, you must always specify "year-month-day". Hours are represented by a 24-hour clock, and any non-specified hours or minutes are rounded to "00". When used along with the `--deadline-date-focus` or `--deadline-date-hard` options, logically the `--deadline-date-soft` value must always be after the `--deadline-date-focus` in time but before the `--deadline-date-hard` in time. Also, other maximum [count deadlines](https://github.com/Macjutsu/super-beta-wiki/wiki/Count-Deadlines) or [days deadlines](https://github.com/Macjutsu/super-beta-wiki/wiki/Days-Deadlines) that have passed can override the soft date deadline.

The date and time display can also be [customized via script parameters](https://github.com/Macjutsu/super-beta-wiki/wiki/Display-Language).

When using [test mode](https://github.com/Macjutsu/super-beta-wiki/wiki/Testing-And-Validation), you can simulate being past the soft date deadline by using a date and time value in the past:  
`--deadline-date-soft=2020-01-03`

__Soft date deadline dialog__
![Soft date deadline dialog](https://github.com/Macjutsu/super/blob/main/Images/SoftDateDialog.png)

## Hard Date Deadline

If this date and time have passed the computer automatically restarts for updates without asking the user for approval. However, the user is notified that a restart is pending.

__Command option example:__  
`--deadline-date-hard=2022-09-07:12:00`

__Command option disable example:__  
`--deadline-date-hard=X`

__Configuration profile example:__  
`<key>HardDate</key>`  
`<string>2022-09-07:12:00</string>`

At a minimum, you must always specify "year-month-day". Hours are represented by a 24-hour clock, and any non-specified hours or minutes are rounded to "00". When used along with the `--deadline-date-focus` or `--deadline-date-soft` options, the  
`--deadline-date-hard` value must always be the latest in time. Also, other maximum [count deadlines](https://github.com/Macjutsu/super-beta-wiki/wiki/Count-Deadlines) or [days deadlines](https://github.com/Macjutsu/super-beta-wiki/wiki/Days-Deadlines) that have passed can override the hard date deadline.

The date and time display can also be [customized via script parameters](https://github.com/Macjutsu/super-beta-wiki/wiki/Display-Language).

When using [test mode](https://github.com/Macjutsu/super-beta-wiki/wiki/Testing-And-Validation), you can simulate being past the hard date deadline by using a date and time value in the past:  
`--deadline-date-hard=2020-01-07`

__Hard date deadline notification__
![Hard date deadline notification](https://github.com/Macjutsu/super/blob/main/Images/HardDateNotification.png)

## Apple Silicon User Authentication

On Mac computers with Apple silicon, [if user authentication credentials are needed](https://github.com/Macjutsu/super-beta-wiki/wiki/Apple-Silicon-Local-Credentials), then the user is prompted for their local password even if a soft or hard date deadline has passed.

__Date deadline user authentication dialog__
![Date deadline user authentication dialog](https://github.com/Macjutsu/super/blob/main/Images/UserAuthDateDialog.png)

## Delete All Date Deadlines

Delete all locally set date deadlines, thus returning to the default of no date deadline.

__Command option example:__  
`--deadline-date-delete-all`

This option can not be set via a MDM configuration profile. However, any other deadline options that are specified via [a `super` MDM configuration profile](https://github.com/Macjutsu/super-beta-wiki/wiki/Configure-Settings#mdm-configuration-profile) remain in effect.