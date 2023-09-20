The default `super` workflow only attempts to install [macOS __upDATES__](https://support.apple.com/guide/deployment/about-software-updates-depc4c80847a) if they are available. Also, because the `super` workflow uses the Apple `softwareupdate` mechanism, it respects [macOS update enforced deferrals via a MDM configuration profile](https://support.apple.com/guide/deployment/test-and-defer-software-updates-depd30715cbb). In other words, the `super` workflow won't even "see" macOS updates that have been deferred via a MDM configuration profile until that deferral expires.

By enabling additional options the `super` workflow is also capable of installing [macOS __upGRADES__](https://support.apple.com/guide/deployment/about-software-updates-depc4c80847a), [macOS Rapid Security Response (RSR) updates](https://support.apple.com/en-us/HT201224), and even [Jamf Pro Policies](https://www.jamf.com/products/jamf-pro/).

## Allow macOS Upgrades

Allow the `super` workflow to install macOS upgrades.

__Command option examples:__  
`--allow-upgrade` or `-M`

__Command option disable examples:__  
`--allow-upgrade-off` or `-m`

__Configuration profile example:__  
`<key>AllowUpgrade</key>`  
`<true/>`

With this option enabled `super` leverages `erase-install.sh` to find compatible macOS upgrade versions. If a newer macOS upgrade is available then the `super` workflow attempts to download and install the upgrade. The `super` workflow always selects the newest compatible macOS upgrade version unless otherwise specified by the `--upgrade-target` option.

Even if there is no macOS upgrade available, and you leave this option enabled, the `super` workflow continues to install any available macOS updates. In other words, if you enable the `--allow-upgrade` option then the `super` workflow attempts all macOS updates and upgrades throughout time.

__Default macOS Upgrade Dialog__
![Default macOS Upgrade Dialog](https://github.com/Macjutsu/super/blob/main/Images/UpgradeDialog.png)

## Target macOS Upgrade Version

Limit the installation of macOS upgrade versions to the major (whole number) version specified in this option. This option requires that you have also specified the `--allow-upgrade` option.

__Command option example:__  
`--target-upgrade=12`

__Configuration profile example:__  
`<key>TargetUpgrade</key>`  
`<string>12</string>`

With this option enabled `super` does not select any major macOS upgrades newer than the targeted version. For example, if you specified `--target-upgrade=12` then the `super` workflow never attempts to install upgrades to macOS 13 or newer.

Because macOS installers can not downgrade a system, the `super` workflow likewise does not downgrade macOS systems to older versions even if this option is specified.

However, even with the option limit macOS upgrades enabled, the `super` workflow continues to install any available macOS updates. In other words, if you enable the `--target-upgrade=12` option then the `super` workflow attempts to keep the system up to date with the newest version of macOS 12.

## Allow macOS Rapid Security Response Updates

Allow the `super` workflow to install [macOS Rapid Security Response (RSR) updates](https://support.apple.com/en-us/HT201224).

__Command option examples:__  
`--allow-rsr-updates` or `-R`

__Command option disable examples:__  
`--allow-rsr-updates-off` or `-r`

__Configuration profile example:__  
`<key>AllowRSRUpdates</key>`  
`<true/>`

Apple introduced RSR updates with macOS 13, so this setting is ignored on previous versions of macOS.

Even though RSR updates are significantly smaller downloads and install much faster than normal macOS updates they still require a restart to be fully enabled. As such, if this option is enable then the `super` workflow appears to the user as a normal macOS update.

When Apple releases a normal macOS update that is newer than the previous RSR update, `softwareupdate` no longer allows for installation of the previous RSR update. In this case, the `super` workflow also returns to attempting the newer normal macOS update.

## Enforce Non-System Apple Software Updates

Due to limitations in `softwareupdate` attempting to simultaneously install non-system Apple software updates (like Safari and Xcode Command Line Tools) at the same time as a macOS update is unreliable. As such, the `super` workflow prioritizes macOS updates by installing them first. Then immediately after restarting from a macOS update, the `super` workflow installs any available non-system Apple software updates.

If you don't want the `super` workflow to wait for a macOS update to also install non-system Apple software updates, then you can enforce those non-system updates as soon as they become available.

__Command option examples:__  
`--enforce-non-system-updates` or `-N`

__Command option disable examples:__  
`--enforce-non-system-updates-off` or `-n`

__Configuration profile example:__  
`<key>EnforceNonSystemUpdates</key>`  
`<true/>`

With this option enabled, if non-system Apple software updates are found, they are immediately downloaded and installed. In addition, if there is an active logged in user at the time of installation, a notification is temporarily shown in case any open applications that are being updated are automatically restarted.

__Non-System Software Update Notification__
![Non-System Software Update Notification](https://github.com/Macjutsu/super/blob/main/Images/EnforceNonSystemUpdates.png)

## Skip All Updates

Skip checking for, downloading, or installing any Apple software updates or upgrades, even if they are available.

__Command option examples:__  
`--skip-updates` or `-S`

__Command option disable examples:__  
`--skip-updates-off` or `-s`

__Configuration profile example:__  
`<key>SkipUpdates</key>`  
`<true/>`

__DO NOT USE this option if you want to perform macOS updates. This option is literally designed for the case when you do not want to perform any Apple software updates.__

This option is most commonly used for a workflow where you only want to install the `super` items without actually starting a macOS update workflow.

This option can also be used along with the `--policy-triggers` and/or `--restart-without-updates` options to take advantage of dialogs, notifications, deferrals, and deadline workflows provided by `super`. However, the `--skip-updates` option option can not be used along with the `--recheck-defer`, `--install-now`, or `--only-download` options.

Lastly, you can use the `--skip-updates` option along with the `--reset-super` and `--delete-accounts` options to fully disable any active or deferred `super` update workflows. With this combination of options, the `super` workflow deletes any local `super` settings, kills any existing `super` processes, deletes any saved credentials, and deletes the `super` LaunchDaemon.

## Restart Without Updates

The `super` workflow performs a system restart even if there are no restart-required macOS updates available.

__Command option examples:__  
`--restart-without-updates` or `-W`

__Command option disable examples:__  
`--restart-without-updates-off` or `-w`

__Configuration profile example:__  
`<key>RestartWithoutUpdates</key>`  
`<true/>`

__DO NOT USE this option if you want to perform macOS updates. This option is literally designed for the case when you do not want to perform a macOS update but you still want to enforce a system restart.__

This option can also be used along with the `--skip-updates` and `--policy-triggers` options to take advantage of dialogs, notifications, deferrals, and deadline workflows provided by `super`.

## Run Jamf Pro Policies

The `super` workflow can run one or more Jamf Pro Policy Triggers that are comma separated with no spaces.

__Command option example:__  
`--policy-triggers=Trigger1,Trigger2,Trigger3`

__Command option disable examples:__  
`--policy-triggers=X`

__Configuration profile example:__  
`<key>PolicyTriggers</key>`  
`<string>Trigger1,Trigger2,Trigger3</string>`

With this option enabled the `super` workflow runs the Jamf Pro Policy Triggers first, immediately followed by the macOS update or upgrade. As a default behavior, Jamf Pro Policies only run if the system also needs to restart for Apple software updates.

Alternately, this option can be used along with the `--skip-updates` option so even when there are no macOS updates available you can still take advantage of dialogs, notifications, deferrals, and deadlines provided by `super`. However, the `super` workflow does not automatically restart the computer when the `--skip-updates` option is enabled. This is by design as it's assumed that one of the specified Jamf Pro Policies is going to restart the computer.

Therefore, if you want `super` to only run your Jamf Pro Policies and to also force a restart then you must specify both the `--skip-updates` and `--restart-without-updates` options along with your Jamf Pro Policy Triggers.

When deploying `super` using the command line, if any Policy Trigger names contains any special characters or spaces then you should surround the text with single `'` quotes. However, when deploying `super` using a [Jamf Pro Policy with Script Parameters](https://github.com/Macjutsu/super/wiki/Jamf-Pro-Deployment#jamf-pro-policy) do not use single quotes.
