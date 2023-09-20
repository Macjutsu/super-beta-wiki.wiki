# S.U.P.E.R.M.A.N. 4.0.0-beta1

### Software Update Policy Enforcement (with) Recursive Messaging And Notification

S.U.P.E.R.M.A.N. optimizes the [macOS software updates and upgrades](https://support.apple.com/guide/deployment/about-software-updates-depc4c80847a) experience.

by Kevin M. White

## Introduction

S.U.P.E.R.M.A.N. (or just `super`) is an open source script that provides administrators with a comprehensive workflow to encourage and enforce [macOS software updates and upgrades](https://support.apple.com/guide/deployment/about-software-updates-depc4c80847a) for both Intel and Apple silicon Mac computers. Deployed using a single script and optional configuration profile, `super` creates a background agent (aka LaunchDaemon) that ensures software updates are applied with the least user interference possible. Further, `super` can also enforce software updates with options for customizable deferrals and deadlines. In other words, `super` makes the macOS update or upgrade experience better for both users and administrators.

## Main Features

* Fully automated (when properly configured no user authentication is needed) [macOS software update or upgrade](https://support.apple.com/guide/deployment/about-software-updates-depc4c80847a) workflows for both Intel and Apple silicon Mac computers.
* Customizable user interface dialogs and notifications using [IBM Notifier 3.x](https://github.com/IBM/mac-ibm-notifications).
* Minimizes user downtime by automatically downloading and preparing macOS system updates and upgrades before interrupting the user to restart.
* Full support for the latest workflows including [faster macOS upgrades](https://support.apple.com/en-us/HT213471) and [Rapid Security Release (RSR) updates](https://support.apple.com/guide/deployment/manage-rapid-security-responses-dep93ff7ea78).
* Minimizes user downtime by automatically installing non-macOS Apple software updates (Safari, Xcode, etc.) after a macOS update or upgrade restart.
* Automatic deferral option for user Focus, Do Not Disturb, and screen sleep assertions (presentations, meetings, etc).
* A variety of enforcement options including maximum deferral counts, maximum deferral days, and date deadlines.
* Support for "self service" workflows that allow the end user to initiate a macOS update or upgrade via `super`'s customizable interfaces.
* Background agent (LaunchDaemon) can work independently of a mobile device management (MDM) service.
* Automatic installation of all required items and dependencies.
* Configurable using interactive command line `super` or a configuration profile.
* Substantial validation and logging including both testing and verbose modes.
* Robust failover mechanisms for handling update or upgrade workflow failures.
* For computers managed by [Jamf Pro](https://www.jamf.com/products/jamf-pro/):
  * Automatic inventory and policy check-in as soon as possible after computer restarts.
  * A variety of optional [Extension Attribute scripts](https://github.com/Macjutsu/super/blob/main/Super-Friends/) that can collect `super`'s operating status.
  * Option to run Jamf Pro policies prior to system update or upgrade restart.
  * Option to run Jamf Pro policies without Apple software updates or upgrades and still take advantage of dialogs, notifications, deferrals, and deadline workflows.

## Screenshots

__Update dialog with multiple deadlines and pop-up deferral choice__

![Update dialog example](https://github.com/Macjutsu/super/blob/main/Images/UpdateExample.png)

__A macOS update restart notification__

![A macOS update restart notification](https://github.com/Macjutsu/super/blob/main/Images/RestartExample.png)
