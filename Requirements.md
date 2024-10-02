S.U.P.E.R.M.A.N. (or just `super`) enforces [macOS minor updates and macOS major upgrades](https://support.apple.com/guide/deployment/about-software-updates-depc4c80847a) via multiple workflows that vary based on the system's current macOS version and CPU architecture. At this time there is no method in any version of macOS to programmatically install [Mac App Store updates](https://support.apple.com/guide/app-store/update-apps-fir9b01adda3) or [Studio Display Firmware Updates](https://support.apple.com/en-us/HT213110).

## Mac Computers With Intel

- macOS 11 or newer.
- The `super` script must run with system (root) privileges, but no additional credentials or MDM service is required.

## Mac Computers With Apple Silicon

- The `super` script must run with system (root) privileges.
- To enforce automatic macOS updates or upgrades __via local authentication requires__ providing `super` with the [local credentials of an existing account](https://github.com/Macjutsu/super-beta-wiki/wiki/Apple-Silicon-Local-Credentials).
- To enforce automatic macOS updates or upgrades __via Jamf Pro MDM requires__ macOS 11.5 or newer, [Jamf Pro 10.35 or newer](https://learn.jamf.com/en-US/bundle/jamf-pro-release-notes-current/page/New_Features_and_Enhancements.html), and providing `super` with [Jamf Pro API credentials](https://github.com/Macjutsu/super-beta-wiki/wiki/Apple-Silicon-Jamf-Pro-API-Credentials).

### If no credentials are provided to`super` then macOS updates or upgrades can not be enforced on Mac computers with Apple silicon. In this case `super` prompts the user to provide their local account password.

__User authentication dialog__

![User authentication dialog](https://github.com/Macjutsu/super/blob/5.0.0-rc1/Example-Screenshots/Example-User-Authentication-Dialog.png)

## Updating or Upgrading`super` Itself

New versions of `super` can always be installed on top of older versions. However, a major version upgrade (like 4.x to 5.x) of `super` indicates significant configuration changes such that settings for an older version of `super` are not compatible. If you have a working configuration for `super` version 3.0 you can upgrade your settings to support `super` version 5.x. There is no upgrade path for versions of `super` prior to version 3.0.

- __Several `super` 4.x command line options and managed preferences are not compatible with `super` 5.x__
- __Most `super` 3.0 command line options and managed preferences are not compatible with `super` 5.x__
- __Previously saved `super` 3.0 and 4.x Apple silicon authentication credentials are automatically migrated the first time `super` 5.x runs.__
- Refer to this [spreadsheet (tab separated values) for migrating `super` command line options to version 5.x](https://github.com/Macjutsu/super/tree/5.0.0-rc1/Super-Friends/super-migration-options-v5.0.0.tsv).
- Refer to this [spreadsheet (tab separated values) for migrating `super` managed preferences to version 5.x](https://github.com/Macjutsu/super/tree/5.0.0-rc1/Super-Friends/super-migration-managed-preferences-v5.0.0.tsv).
- Updated [Jamf Pro Extension Attribute scripts](https://github.com/Macjutsu/super/tree/5.0.0-rc1/Super-Friends/) now supports `super` versions 3.0, 4.x, and 5.x.
- Updated [example MDM configuration profiles for `super` v5.x](https://github.com/Macjutsu/super/tree/5.0.0-rc1/Example-MDM).
- Updated [Jamf Pro External Application Custom Schema for `super` v5.0.0](https://github.com/Macjutsu/super/blob/5.0.0-rc1/Example-MDM/Jamf-Pro-External-Application-Custom-Schema-com.macjutsu.super-v5.0.0.json).  (Huge thanks to @tonyyo11 for taking this on!)
