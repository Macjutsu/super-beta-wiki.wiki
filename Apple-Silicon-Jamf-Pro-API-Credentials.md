__Even with root privileges 'super' can not enforce software updates on Mac computers with Apple silicon without additional update credentials. Mac computers with Intel do not require additional software update credentials.__

For Mac computers with Apple silicon on macOS 11.5 or later, `super` supports a MDM push software update enforcement workflow via [Jamf Pro API](https://developer.jamf.com/jamf-pro/docs/jamf-pro-api-overview) credentials. On older systems the Jamf Pro API credentials are still validated and saved but the MDM push software update workflow is not attempted until the system is at least macOS 11.5.

Alternately, for Mac computers with Apple silicon, `super` also supports workflows that update via [local update credentials](https://github.com/Macjutsu/super/wiki/Apple-Silicon-Local-Credentials).

__If multiple valid update credential methods are provided then the priority order is as follows; an existing local account, then the local 'super' service account, and finally the MDM push via Jamf Pro API credentials.__

__If you are aware of another MDM service that can push macOS software update commands via a public API, then please [submit an Issue](https://github.com/Macjutsu/super/issues) for consideration in a future version of `super`.__

## Authenticate MDM Push via Jamf Pro API

A Jamf Pro user account name and password with appropriate privileges to create macOS software update MDM push commands.

__Command option example:__  
`--jamf-account='superapi' --jamf-password='ThisIs@Test'`

These credentials can not be set via a MDM configuration profile as doing so would make them visible to any macOS user in System Settings (or System Preferences). These credentials are stored in the System keychain which can be viewed by any local admin user.

When deploying `super` using the command line, if either the account name or password contains any special characters or spaces then you should surround the text with single `'` quotes. However, when deploying `super` using a [Jamf Pro Policy with Script Parameters](https://github.com/Macjutsu/super/wiki/Jamf-Pro-Deployment#jamf-pro-policy) do not use single quotes.

__Jamf Pro Policy Script Parameters example:__  
`--jamf-account=superapi --jamf-password=ThisIs@Test`

### Jamf Pro API Account Privileges

The default Jamf Pro privileges required for the Jamf Pro API account are as follows:

* Jamf Pro Server Objects > Computers > Create
* Jamf Pro Server Objects > Computers > Read (can be avoided via [MDM configuration profile](https://github.com/Macjutsu/super/blob/main/Example-MDM/Jamf-Pro-ID-Only-Example-com.macjutsu.super.plist))
* __Jamf Pro 10.47 and newer:__ Jamf Pro Server Objects > Managed Software Update Plans > Create, Read, Update
* Jamf Pro Server Actions > Send Computer Remote Command to Download and Install macOS Update

__While the existing `super` workflow does work with the latest versions of Jamf Pro, at this time `super` does not support some new Jamf Pro features. Specifically, `super` does not support ["new software updates experience BETA" in Jamf Pro 10.48+ or the new "API Roles and Clients" in Jamf Pro 10.49+](https://learn.jamf.com/bundle/jamf-pro-release-notes-current/page/New_Features_and_Enhancements.html). Stay tuned for future versions of `super`!__

__Jamf Pro API privileges__

![Jamf Pro API privileges](https://github.com/Macjutsu/super/blob/main/Images/JamfProUserPrivileges.png)

You can significantly reduce the security risk of the Jamf Pro API account by avoiding the Computers Read requirement via the deployment of a MDM configuration profile that contains the computer's Jamf Pro ID.

### Jamf Pro ID via MDM Configuration Profile

The "Computers Read" Jamf Pro privilege is only required by `super` to collect the computer's Jamf Pro ID. However, this requirement can also be fulfilled with a MDM configuration profile. In other words, you don't have to grant the "Computers Read" privileges to the Jamf Pro API account used by `super` if you also deploy a `super` MDM configuration profile that contains the following XML keys:

__Configuration profile example:__  
`<key>JamfProID</key>`  
`<string>$JSSID</string>`

Detailed documentation regarding the deployment of `super` settings via Jamf Pro can be [found here](https://github.com/Macjutsu/super/wiki/Jamf-Pro-Deployment).

## User Authentication MDM Failover

The unfortunate truth is that the MDM update workflow is too complicated to be reliable. If the MDM workflow fails, the default behavior of `super` is to automatically try again later based on the [error deferral timer](https://github.com/Macjutsu/super/wiki/Deferral-Behavior#error-deferral-timer).

Alternately, the user authentication MDM failover option allows the currently logged in user to provide local authentication so the update workflow can continue even if the MDM workflow fails. This option accepts one or more MDM failover types that are comma separated with no spaces.

__Command option example:__  
`--user-auth-mdm-failover=NOSERVICE,INSTALLNOW,BOOTSTRAP`

__Command option disable example:__  
`--user-auth-mdm-failover=X`

__Configuration profile example:__  
`<key>UserAuthMDMFailover</key>`  
`<string>NOSERVICE,INSTALLNOW,BOOTSTRAP</string>`

__User authentication dialog__
![User authentication dialog](https://github.com/Macjutsu/super/blob/main/Images/UserAuthDefaultDialog.png)

You can use any combination of the following user authentication MDM failover types:

- Fail over any time the MDM workflow fails (this encompasses all of the other failover types):  
`--user-auth-mdm-failover=ALWAYS`

- Fail over if the MDM service is unavailable or the API account fails to authenticate:  
`--user-auth-mdm-failover=NOSERVICE`

- Fail over if the MDM workflow fails and a hard deadline has passed:  
`--user-auth-mdm-failover=HARD`

- Fail over if the MDM workflow fails and a soft deadline has passed:  
`--user-auth-mdm-failover=SOFT`

- Fail over if the MDM workflow fails during an install now workflow:  
`--user-auth-mdm-failover=INSTALLNOW`

- Fail over if `super` has detected a problem with the computer's bootstrap token escrow:  
`--user-auth-mdm-failover=BOOTSTRAP`

### Bootstrap Token Validation and Re-Escrow

In order to enforce macOS updates via MDM the [computer's bootstrap token must be escrowed with your MDM service](https://support.apple.com/guide/deployment/use-secure-and-bootstrap-tokens-dep24dbdcf9e). Even if you don't enable the user authentication MDM failover option, `super` always checks if the computer's bootstrap token was previously escrowed with the MDM service. However, just because the computer's bootstrap token was previously escrowed does not guarantee it's still valid. As such, on systems with macOS 13.3 or newer, `super` can also check the validity of the previously escrowed bootstrap token with the MDM service (assuming it can be reached).

If `super` detects an issue with the computer's booststrap token escrow, and you have specified either the `ALWAYS` or `BOOTSTRAP` user authentication MDM failover types, then `super` attempts to re-escrow the computer's bootstrap token with the MDM service. However, the re-escrow attempt is only possible if the following criteria is met; the user successfully authenticates, the user account is a local admin, the user account has a [secure token](https://support.apple.com/guide/deployment/use-secure-and-bootstrap-tokens-dep24dbdcf9e), and the MDM service is available.

## Delete All Update Credentials

Delete all previously saved Apple silicon update credentials.

__Command option examples:__  
`--delete-accounts` or `-d` or `-D`

This includes deleting any saved account credentials and any automatically generated local `super` service account. This option can not be set via a MDM configuration profile.
