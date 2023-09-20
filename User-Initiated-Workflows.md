[The default `super` workflow](https://github.com/Macjutsu/super/wiki/Deferral-Behavior) is not ideal if you want to immediately start installing macOS updates when a user is actively logged in. For example, if you prefer to have your macOS update workflow initiated by the user using a management tool like [Jamf Pro's Self Service](https://www.jamf.com/products/jamf-pro/) then you need to enable additional `super` options for the best user experience.

## Install macOS Updates Now

Start the macOS update or upgrade download and installation process immediately for an actively logged in user.

__Command option examples:__  
`--install-now` or `-I`

__Command option disable examples:__  
`--install-now-off` or `-i`

__Configuration profile example:__  
`<key>InstallNow</key>`  
`<true/>`

Because the `super` install now workflow may have several things to do (like download the macOS update) before the system can be restarted, additional notifications are shown to keep the user apprised of the macOS update workflow progress.

__The `super` workflow has no control over the amount of time the macOS update takes__ but the notifications automatically update with more accurate estimates once certain milestones are reached. You can significantly reduce the user experience wait time by pre-downloading the macOS update via the `--only-download` workflow option.

If you deploy the `--install-now` option via command line or script parameters, after successfully completing a macOS update, the `super` workflow returns to normal (ask the user to restart) operation for future runs. However, as with most `super` options, you can enforce a setting for every run of `super` via [a MDM configuration profile](https://github.com/Macjutsu/super/wiki/Configure-Settings#mdm-configuration-profile).

__Install Now Starting Notification__
![Install Now Starting Notification](https://github.com/Macjutsu/super/blob/main/Images/InstallNowStartNotification.png)

## Only Download macOS Updates

Download and prepare any available macOS updates but do not start any installation workflow.

__Command option examples:__  
`--only-download` or `-O`

__Command option disable examples:__  
`--only-download-off` or `-o`

__Configuration profile example:__  
`<key>OnlyDownload</key>`  
`<true/>`

This `super` option is designed to work along with the `--install-now` option to significantly reduce the user experience wait time for user-initiated macOS update workflows.

For computers managed by [Jamf Pro](https://www.jamf.com/products/jamf-pro/), the `super` workflow also automatically collects inventory after the macOS update has been successfully downloaded. This feature can be used along with [a `super` downloaded status Jamf Pro inventory Extension Attribute script](https://github.com/Macjutsu/super/blob/main/Super-Friends/super-Downloaded-macOS-Jamf-Pro-EA.sh) to enable further automation.

For example, you could have a repeating Jamf Pro Policy that is regularly running the `super --only-download` workflow to find and download the latest macOS updates. Then create a Jamf Pro Smart Group based on the `super` downloaded status. Use this group as the Scope for a Jamf Pro Self Service Policy that allows the user to start the `super --install-now` workflow. This results in a Self Service Policy that allows the user to install macOS updates but only when the update is fully prepared and ready for immediate restart.
