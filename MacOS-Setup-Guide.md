## System Preferences

1. First Time Setup:
    1. Apple menu () > About This Mac > Software Update.
2. Accounts and Login Options:
    1. Setup Apple ID, Profile picture (stored in iCloud `Images/avatars` folder);
    2. Add an iCloud account and sync Calendar, Find my Mac, Contacts etc;
    3. Login Options, set up password, administrator.
3. Finder:
    1. General: Change *New finder window show* to open in your ==Home Directory==;
    2. Sidebar: Add ==Home Directory==.
4. Display: 
    1. check ==Scaled== and More Space.
5. Spotlight:
    1. Uncheck *fonts*, *images*.
    2. Uncheck the ==keyboard shortcuts== as we'll be replacing them with [Raycast](https://www.raycast.com/).

## Proxy

Install ClashX Pro first.

## Xcode

[XCode](https://developer.apple.com/xcode/) is an integrated development environment for macOS containing a suite of software development tools developed by Apple for developing software for macOS, iOS, watchOS and tvOS.

Download full XCode IDE If you're developing apple-related products or installing XCode command line tools by running below command:

```shell
xcode-select --install
```

## Formula and Casks

```bash
S_ALL=1 S_SET_COMPUTER_NAME=1 S_CASKS=1 /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/rayyh/setup/master/bootstrap.sh)"
```
