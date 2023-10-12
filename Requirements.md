S.U.P.E.R.M.A.N. (or just `super`) enforces macOS updates and upgrades via multiple workflows that vary based on the system's current macOS version and CPU architecture. At this time `super` does not support [Mac App Store updates](https://support.apple.com/guide/app-store/update-apps-fir9b01adda3) or [Studio Display Firmware Updates](https://support.apple.com/en-us/HT213110).

## Mac Computers With Intel

- macOS 11 or newer.
- The `super` script must run with system (root) privileges, but otherwise no additional credentials or MDM service is required.

## Mac Computers With Apple Silicon

- The `super` script must run with system (root) privileges.
- To enforce automatic macOS updates or upgrades __via local authentication__ requires providing `super` with the [local credentials of an existing account](https://github.com/Macjutsu/super-beta-wiki/wiki/Apple-Silicon-Local-Credentials).
- To enforce automatic macOS updates or upgrades __via Jamf Pro MDM requires__ macOS 11.5 or newer, [Jamf Pro](https://www.jamf.com/products/jamf-pro/) 10.35 or newer, and providing `super` with [Jamf Pro API credentials](https://github.com/Macjutsu/super-beta-wiki/wiki/Apple-Silicon-Jamf-Pro-API-Credentials).

### If no credentials are provided to`super` then macOS updates and upgrades can not be enforced on Mac computers with Apple silicon. In this case `super` prompts the user to provide their local account password.

__Apple silicon user authentication dialog__

![User authentication dialog](https://github.com/Macjutsu/super/blob/main/Images/UserAuthExample.png)