In addition to installing [macOS updates and upgrades](https://support.apple.com/guide/deployment/about-software-updates-depc4c80847a), `super` can also install non-system items. In fact, `super` automatically installs available non-system Apple software updates during a restart validation workflow that runs immediately after the system restarts from a macOS update or upgrade.

Alternatively, `super` can be configured to install non-system items without restarting or to run Jamf Pro Policies as either part of a macOS update workflow or as a standalone workflow. Also keep in mind, there are additional [alternate workflow options](https://github.com/Macjutsu/super/wiki/Alternate-Workflows) that can further adjust the `super` workflow behavior.

## Install Non-System Apple Software Updates Without Restarting

If there is no pending restart-required macOS update or upgrade, have `super` attempt to install non-system Apple software updates as soon as they become available.

__Command option example:__  
`--install-non-system-updates-without-restarting`

__Command option disable example:__  
`--install-non-system-updates-without-restarting-off`

__Configuration profile example:__  
`<key>InstallNonSystemUpdatesWithoutRestarting</key>`  
`<true/>`

Due to limitations in the macOS `softwareupdate` command, attempting to simultaneously install non-system Apple software updates (like Safari or Xcode Command Line Tools) at the same time as a macOS update or upgrade is unreliable. As such, the default `super` workflow prioritizes macOS updates and upgrades by installing them first. Then immediately after restarting from a macOS update or upgrade, the `super` restart validation workflow installs any available non-system Apple software updates.

Enabling the `--install-non-system-updates-without-restarting` option allows `super` to install any non-system Apple software updates that become available between macOS releases. If there is no active user when this workflow runs then non-system Apple software updates are immediately downloaded and installed. However, if there is an active user, then an update dialog is presented to the user. The non-system Apple software update dialog is similar to the the standard macOS update or upgrade dialog except that the user is prompted to simply "Install" rather than "Restart".

__The non-system Apple software updates dialog__

![The non-system Apple software updates dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/Non-System-Updates-Dialog.png)

__The non-system Apple software updates notification__

![The non-system Apple software updates notification](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/Non-System-Updates-Notification.png)

## Install Safari Update Without Restarting

If there is no pending restart-required macOS update or upgrade, have `super` attempt to install Safari updates (but not other non-system Apple updates) as soon as they become available.

__Command option example:__  
`--install-safari-update-without-restarting`

__Command option disable example:__  
`--install-safari-update-without-restarting-off`

__Configuration profile example:__  
`<key>InstallSafariUpdateWithoutRestarting</key>`  
`<true/>`

Due to limitations in the macOS `softwareupdate` command, attempting to simultaneously install non-system Apple software updates (like Safari or Xcode Command Line Tools) at the same time as a macOS update or upgrade is unreliable. As such, the default `super` workflow prioritizes macOS updates and upgrades by installing them first. Then immediately after restarting from a macOS update or upgrade, the `super` restart validation workflow installs any available non-system Apple software updates.

Enabling the `--install-safari-update-without-restarting` option allows `super` to install any Safari updates that become available between macOS releases. If Safari is not actively running then Safari updates are immediately downloaded and installed. However, if Safari is active, then an update dialog is presented to the user. The Safari update dialog is similar to the the standard macOS update or upgrade dialog except that the user is prompted to simply "Install" rather than "Restart".

## Install Prioritize Non-Restart Updates

This option works with either the `--install-safari-update-without-restarting` or the `--install-non-system-updates-without-restarting` option to prioritize non-system updates before any other potential workflows.

__Command option example:__  
`--install-prioritize-non-restart-updates`

__Command option disable example:__  
`--install-prioritize-non-restart-updates-off`

__Configuration profile example:__  
`<key>InstallPrioritizeNonRestartUpdates</key>`  
`<true/>`

With this option enabled, even if a macOS update or upgrade is possible, this option forces the `super` workflow to target non-system updates for installation first. After the appropriate non-system items are installed, then the next time (based on the relaunch deferral timer) the `super` workflow runs, it reverts to the default targeting behavior (likely a pending macOS update/upgrade).

## Run/Install Jamf Pro Policies

Have `super` run one or more [Jamf Pro Policy Triggers](https://learn.jamf.com/bundle/jamf-pro-documentation-current/page/Policy_Management.html) that are comma separated with no spaces.

__Command option example:__  
`--install-jamf-policy-triggers=Trigger1,Trigger2,Trigger3`

__Command option disable example:__  
`--install-jamf-policy-triggers=X`

__Configuration profile example:__  
`<key>InstallJamfPolicyTriggers</key>`  
`<string>Trigger1,Trigger2,Trigger3</string>`

With this option enabled the `super` workflow runs the Jamf Pro Policy Triggers immediately before the restart for a macOS update or upgrade. As a default `super` workflow behavior, Jamf Pro Policies only run if the system also needs to restart for Apple software updates.

Alternately, this option can be used along with the `--install-jamf-policy-triggers-without-restarting` option so even when there are no macOS updates available you can still take advantage of dialogs, notifications, schedules, deferrals, and deadlines provided by `super`.

When deploying `super` using the command line, if any Policy Trigger names contains any special characters or spaces then you should surround the text with single `'` quotes. However, when deploying `super` using a [Jamf Pro Policy with Script Parameters](https://github.com/Macjutsu/super/wiki/Jamf-Pro-Deployment#jamf-pro-policy) do not use single quotes.

__The Jamf Pro policy notification__

![The Jamf Pro policy notification](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/Jamf-Pro-Policy-Notification.png)

## Run/Install Jamf Pro Policies Without Restarting

If there is no pending restart-required macOS update or upgrade, make sure `super` still runs [Jamf Pro Policy Triggers](https://learn.jamf.com/bundle/jamf-pro-documentation-current/page/Policy_Management.html).

__Command option example:__  
`--install-jamf-policy-triggers-without-restarting`

__Command option disable example:__  
`--install-jamf-policy-triggers-without-restarting-off`

__Configuration profile example:__  
`<key>InstallJamfPolicyTriggersWithoutRestarting</key>`  
`<true/>`

Obviously, this option requires that you also specify the Jamf Pro Policies to run via the `--install-jamf-policy-triggers` option. In addition, this option can be combined with the `--workflow-disable-update-check` to prevent the `super` workflow from checking for Apple software updates, and thus only run the specified Jamf Pro Policies.

The `super` workflow does not automatically restart the computer when this option is enabled. This is by design as it's assumed that, if required, one of the specified Jamf Pro Policies is going to restart the computer.

Therefore, if you want `super` to only run your Jamf Pro Policies and to also force a restart then you must specify both the `--install-jamf-policy-triggers-without-restarting` and `--workflow-restart-without-updates` options along with your Jamf Pro Policy Triggers.

__The Jamf Pro policy dialog__

![The Jamf Pro policy dialog](https://github.com/Macjutsu/super/blob/main/Example-Screenshots/Jamf-Pro-Policy-Dialog.png)
