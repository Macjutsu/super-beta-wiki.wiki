S.U.P.E.R.M.A.N. (or just `super`) enforces macOS updates and upgrades via multiple workflows that vary based on the system's current macOS version and CPU architecture. At this time `super` does not support [Mac App Store updates](https://support.apple.com/guide/app-store/update-apps-fir9b01adda3) or [Studio Display Firmware Updates](https://support.apple.com/en-us/HT213110).

## Mac Computers With Intel

- macOS update and upgrade workflows validated on macOS 10.14 and later. Earlier versions of macOS may work, but have not been validated.
- The `super` script must run with system (root) privileges, but otherwise no additional credentials or MDM service is required.

## Mac Computers With Apple Silicon

- The `super` script must run with system (root) privileges.
- To enforce automatic macOS updates or upgrades __without using an MDM requires__ providing `super` with the [local credentials of an existing account](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Local-Credentials).
- To enforce automatic macOS updates or upgrades __via Jamf Pro MDM requires__ macOS 11.5 or later, [Jamf Pro](https://www.jamf.com/products/jamf-pro/) 10.35 or later, and providing `super` with [Jamf Pro API credentials](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Jamf-Pro-API-Credentials). __While the existing `super` workflow does work with the latest versions of Jamf Pro, at this time `super` does not support some new Jamf Pro features. Specifically, `super` does not support ["new software updates experience BETA" in Jamf Pro 10.48+ or the new "API Roles and Clients" in Jamf Pro 10.49+](https://learn.jamf.com/bundle/jamf-pro-release-notes-current/page/New_Features_and_Enhancements.html). Stay tuned for future versions of `super`!__
- At this time the only MDM enforcement workflow supported by `super` is Jamf Pro.

### If no credentials are provided to`super` then macOS updates and upgrades can not be enforced on Mac computers with Apple silicon. In this case `super` prompts the user to provide their local account password.

__Apple silicon user authentication dialog__

![User authentication dialog](https://github.com/Macjutsu/super/blob/main/Images/UserAuthExample.png)