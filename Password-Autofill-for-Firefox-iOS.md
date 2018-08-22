Background:
With password autofill in iOS 12, users can save passwords either on iCloud or any third party password managers. In our case, users with a Firefox account have all their passwords stored on their account. When a user needs to enter account info on an app, password autofill will automatically suggest passwords from Firefox and show a Firefox app extension. 

Apple Beta Documentation: https://developer.apple.com/documentation/security/password_autofill/

Overview:
1. Password Autofill settings in iPhone Settings Settings/Passwords & Accounts/Autofill Passwords

     a. add Firefox as an option
2. QuickType Bar:

     a. User can select to view all saved passwords on an extension UI provided by the Firefox iOS app

     b. When a credential is selected, the extension hands it back to AutoFill to fill in the info

     c. QuickType Bar can give suggestions that automatically fill in the info too
3. Firefox can optionally add an authentication like Face/Fingerprint ID

Steps to Configure:
1. Configure Firefox iOS app
- this includes creating the extension view controller
2. Implement a Credential List
- build out extension so it can list most relevant credentials for the associated domain that Autofill provides the extension
- The extension should prioritize credentials when displayed using the rank parameter
- Things to include in extension UI: cancel button, display ALL credentials in case user wants to choose a credential from a different domain, add user authentication when credential list is presented
3. Show Credentials in QuickType Bar
- If a suggested username shows up on the bar and the user selects it, AutoFill launches the Firefox extension to ask for the full credentials
- The Firefox extension needs to look through its database for the full credentials 
- At this point, the extension should have another UI asking for authentication (Face/Touch ID) **This can be saved for part 2, as AutoFill will perform authentication if our extension doesn't provide any**
- The extension needs to constantly update its Credential Identity Store (AS Credential Identity Store), and there are many cases that the Credential Identity Store may be deleted
4. Allow Users to Configure your Extension in Settings
- When user enables Firefox extension in settings, we should prompt them to sign in to their Firefox account

Refer to:
- session on implementing AutoFill Credential Provider Extensions (goes in depth on how to implement from a programming perspective): https://developer.apple.com/videos/play/wwdc2018/721/?time=1339
- Creating Extensions for iOS and OS X, Part 2 WWDC14


Other notes to implement:
- Autofill can only retrieve passwords from Firefox if the user is logged in on the Firefox iOS app. If the user selects Firefox in Settings/AutoFill Passwords, the user will be prompted to log in to Firefox the next time they open the Firefox app




