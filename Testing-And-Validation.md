The quickest and easiest way to become familiar with `super` is to try different options while in test mode. In this mode `super` does not perform any Apple software updates, Jamf Pro Policy Triggers, or system restarts. Thus allowing you to test the other features and options of `super`.

## Test Mode

Mode to validate `super` workflow options including; credentials, deferrals, deadlines, dialogs, and notifications.

__Command option examples:__  
`--test-mode` or `-T`

__Command option disable examples:__  
`--test-mode-off` or `-t`

__Configuration profile example:__  
`<key>TestMode</key>`  
`<true/>`

When `super` is in test mode, it does not check for software updates or upgrades. Notifications in test mode only remain open for 10 seconds before `super` moves on with the workflow. However, you can change this duration via the `--test-mode-timeout` option as documented later on this page.

Note that because the test mode workflow does not actually check for available updates or upgrades, all macOS version numbers displayed in test mode are based on the current macOS version of the system.

__Test mode via Terminal__
![Test mode via Terminal](https://github.com/Macjutsu/super/blob/main/Images/TestModeTerminal.png)

### Changing Test Mode Behavior

As a default, test mode only simulates the macOS update workflow dialogs and notifications. Alternately, while in test mode, you can enable the following options individually to simulate other workflow variations including;

- Simulate macOS upgrade workflows:  
`--test-mode --allow-upgrade`

- Simulate macOS Rapid Security Response update workflows:  
`--test-mode --allow-rsr-updates`

- Simulate enforcing non-macOS software update workflows:  
`--test-mode --enforce-non-system-updates`

- Simulate "self servicing" install now workflows:  
`--test-mode --install-now`

### Custom Test Mode Timeout

The amount of time in seconds to leave notifications open while in test mode. Using this option overrides the default test mode timeout of 10 seconds.

__Command option example:__  
`--test-mode-timeout=30`

__Command option disable example:__  
`--test-mode-timeout=X`

__Configuration profile example:__  
`<key>TestModeTimeout</key>`  
`<string>30</string>`

## Free Storage Space Validation

Prior to downloading and installing macOS updates or upgrades `super` validates that there is enough free storage space to perform the workflow. The free storage space requirements are automatically calculated by `super` based on the macOS update or upgrade download size plus an additional overhead of 15 GB for macOS updates and 35 GB for macOS upgrades. You can override the free storage space requirements as documented later on this page.

If there is not adequate free storage space, and a user is currently logged in, the workflow is paused `super` displays an insufficient storage notification encouraging the user to remove unnecessary items. This also opens the built-in macOS Storage Settings (or Storage Manager on older macOS systems) to assist the user in removing unnecessary items.

The macOS update workflow remains paused and the notification remains open until there is enough free storage space to continue with the workflow. No countdown is displayed in the notification but this pause in the workflow times out after 3600 seconds (1 hour). You can adjust this timeout as documented later on this page.

If this workflow pause times out or there is no currently logged in user when `super` initially detects that there is insufficient free storage space then the workflow exits and automatically tries again later based on the [error deferral timer](https://github.com/Macjutsu/super/wiki/Deferral-Behavior#error-deferral-timer).

__Insufficient storage notification__
![Insufficient storage notification](https://github.com/Macjutsu/super/blob/main/Images/InsufficientStorageNotification.png)

### Free Storage Space Testing Overrides

Override the default automatically calculated free storage space requirements in gigabytes.

__Command option example for macOS updates:__  
`--free-space-update=100`

__Command option example for macOS upgrades:__  
`--free-space-upgrade=100`

__Command option disable example for macOS updates:__  
`--free-space-update=X`

__Command option disable example for macOS upgrades:__  
`--free-space-upgrade=X`

__Configuration profile example for macOS updates:__  
`<key>FreeSpaceUpdate</key>  
<string>100</string>`

__Configuration profile example for macOS upgrades:__  
`<key>FreeSpaceUpgrade</key>`  
`<string>100</string>`

You can set the free storage space overrides to any whole number (representing gigabytes required) including very large numbers to easily test the insufficient storage notification. While changing the default free space storage size is useful for testing workflows it is not recommend for production.

### Free Storage Space Notification Timeout

Override the default free storage space timeout which is set to 3600 seconds (1 hour) via the `$freeSpaceTimeoutSECONDS` script parameter. Times less than 60 seconds or more than 86400 seconds (1 day) are rounded accordingly.

__Command option example:__  
`--free-space-timeout=1800`

__Command option disable example:__  
`--free-space-timeout=X`

__Configuration profile example:__  
`<key>FreeSpaceTimeout</key>`  
`<string>1800</string>`

## Battery Level Validation

For portable Mac computers `super` validates that the system is either connected to a power adapter or that the battery is more than 50% charged before attempting to install macOS updates. If the battery is below 50%, and a user is currently logged in, the workflow is paused and `super` displays an insufficient power notification encouraging the user to attach the computer to a power adapter.

The macOS update workflow remains paused and the notification remains open until the user connects a power adapter. No countdown is displayed in the notification but this pause in the workflow times out after 3600 seconds (1 hour). You can adjust this timeout as documented later on this page.

If this workflow pause times out or there is no currently logged in user when `super` initially detects that there is insufficient battery power then the workflow exits and automatically tries again later based on the [error deferral timer](https://github.com/Macjutsu/super/wiki/Deferral-Behavior#error-deferral-timer).

__Insufficient power notification__
![Insufficient power notification](https://github.com/Macjutsu/super/blob/main/Images/InsufficientPowerNotification.png)

### Battery Level Testing Override

Override the default battery level percentage which is set to 50 percent via the `$batteryLevelPERCENT` script parameter.

__Command option example:__  
`--battery-level=90`

__Command option disable example:__  
`--battery-level=X`

__Configuration profile example:__  
`<key>BatteryLevel</key>`  
`<string>90</string>`

You can set the battery level override to any whole number including a number over 100 percent to easily test the insufficient power notification. While changing the default battery level percentage is useful for testing workflows it is not recommend for production.

### Battery Level Notification Timeout

Override the default battery level timeout which is set to 3600 seconds (1 hour) via the `$batteryTimeoutSECONDS` script parameter. Times less than 60 seconds or more than 86400 seconds (1 day) are rounded accordingly.

__Command option example:__  
`--battery-timeout=1800`

__Command option disable example:__  
`--battery-timeout=X`

__Configuration profile example:__  
`<key>BatteryTimeout</key>  
<string>1800</string>`

## Reset Local `super` Settings

Delete all locally saved non-credential options, thus returning `super` to its defaults.

__Command option examples:__  
`--reset-super` or `-x` or `-X`

Sometimes the `super` preferences file may contain settings that are causing unexpected results, so resetting these settings can help resolve issues. For example, if you make changes to `super` settings via a MDM configuration profile, consider also using the `--reset-super` option to clear any locally cached `super` options that may cause conflicts.

You can also use this option along with [the `--delete-accounts` option to delete any saved update credentials](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Local-Credentials#delete-all-update-credentials). In addition, you can use the `--reset-super` option along with [the `--skip-updates` option to fully disable any active or deferred `super` update workflows](https://github.com/Macjutsu/super/wiki/Update-Upgrade-Restart#skip-all-updates). With this combination of options, the `super` workflow deletes any local `super` settings, kills any existing `super` processes, and deletes the `super` LaunchDaemon.

This option can not be set via a MDM configuration profile. However, any other deferral options that are specified via [a `super` MDM configuration profile](https://github.com/Macjutsu/super/wiki/Configure-Settings#mdm-configuration-profile) remain in effect.