Background:
With password autofill in iOS 12, users can save passwords either on iCloud or any third party password managers. In our case, users with a Firefox account have all their passwords stored on their account. When a user needs to enter account info on an app, password autofill will automatically suggest passwords from Firefox and show a Firefox app extension. 
Apple Beta Documentation: https://developer.apple.com/documentation/security/password_autofill/

Overview:
1. Password Autofill settings in iPhone Settings Settings/Passwords & Accounts/Autofill Passwords
     a. add Firefox as an option
2. QuickType Bar:
     a. User can select to view all saved passwords on an extension UI provided by the Firefox iOS app
          i. When a credential is selected, the extension hands it back to AutoFill to fill in the info
     b. QuickType Bar can give suggestions that automatically fill in the info too
3. Firefox can optionally add an authentication like Face/Fingerprint ID

Steps to Configure:
1. Configure Firefox iOS app
- this includes creating the extension view controller
2. Implement a Credential List
- build out extension so it can list most relevant credentials for the associated domain that Autofill provides the extension
- The extension should prioritize credentials when displayed
- Things to include in extension UI: cancel button, display ALL credentials in case user wants to choose a credential from a different domain, add user authentication when credential list is presented
3. Show Credentials in QuickType Bar
- 

Other notes to implement:
- Autofill can only retrieve passwords from Firefox if the user is logged in on the Firefox iOS app, so we may need to implement a prompt for the user to log in




