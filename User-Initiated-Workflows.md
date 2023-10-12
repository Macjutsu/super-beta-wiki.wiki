First, it's important to understand that when there is no actively logged in user, the `super` workflow automatically continues (to install and/or restart) without any user interaction. However, [the default `super` workflow when there is an actively logged in user](https://github.com/Macjutsu/super-beta-wiki/wiki/Deferral-Behavior)is not ideal if you want to immediately start installing and/or restart. For example, if you prefer to have your `super` workflow initiated by the user using a management tool like [Jamf Pro's Self Service](https://learn.jamf.com/bundle/jamf-pro-documentation-current/page/Jamf_Self_Service_for_macOS.html) then you need to enable additional `super` options for the best user experience.

## Install Now

Start the `super` (install and/or restart) workflow immediately.

__Command option example:__  
`--workflow-install-now`

__Command option disable example:__  
`--workflow-install-now-off`

Because the `super` install now workflow may have several things to do (like download a macOS update or upgrade) before the system can be restarted, additional notifications are shown to keep the user apprised of the workflow progress.

__The `super` workflow has no control over the amount of time the macOS update or upgrade takes__ but the notifications automatically update with more accurate estimates once certain milestones are reached. You can significantly reduce the user wait time by pre-downloading macOS updates or upgrades via the `--workflow-only-download` option.

It is not possible to enable the install now workflow via configuration profile. This is because when you specify the `--workflow-install-now` option via command line or script parameters, after successfully completing the install now workflow, the `super` workflow returns to normal (ask the user to restart) operation for future runs.

__Install Now Starting Notification__
![Install Now Starting Notification](https://github.com/Macjutsu/super/blob/main/Images/InstallNowStartNotification.png)

## Only Download

Download and prepare macOS updates or upgrades but do not start any installation workflow.

__Command option example:__  
`--workflow-only-download`

__Command option disable example:__  
`--workflow-only-download`

__Configuration profile example:__  
`<key>WorkflowOnlyDownload</key>`  
`<true/>`

This `super` option is designed to work along with the `--workflow-install-now` option to significantly reduce the user experience wait time for user-initiated macOS update or upgrade workflows. However, it's important to note that this workflow does not set the automatic zero day date.

For computers managed by [Jamf Pro](https://www.jamf.com/products/jamf-pro/), the `super` workflow also automatically collects inventory after the macOS update or upgrade has been successfully downloaded. This feature can be used along with [a `super` downloaded status Jamf Pro inventory Extension Attribute script](https://github.com/Macjutsu/super/blob/main/Super-Friends/super-Downloaded-macOS-Jamf-Pro-EA.sh) to enable further automation.

For example, you can create a Jamf Pro Smart Group based on the `super` downloaded status. Use this group as the Scope for a Jamf Pro Self Service Policy that allows the user to start the `super --workflow-install-now` workflow. This results in a Self Service Policy that allows the user to install macOS updates or upgrades but only when they are fully prepared and ready for immediate restart.
