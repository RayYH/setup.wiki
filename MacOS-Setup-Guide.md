## System Preferences

1. First Time Setup:
    1. Apple menu () > About This Mac > Software Update
2. Accounts and Login Options:
    1. Setup Apple ID, Profile picture
    2. Add an iCloud account and sync Calendar, Find my Mac, Contacts etc
3. Finder:
    1. General: Change *New finder window show* to open in your **Home Directory**
    2. Sidebar: Add Home Directory
4. Displays: 
    1. Display Settings: check **Scaled** and More Space.
5. Spotlight:
    1. Uncheck *fonts*, *images*.
    2. Uncheck the **keyboard shortcuts** as we'll be replacing them with [Raycast](https://www.raycast.com/).

## Proxy

Installing ClashX Pro and configure your proxy settings.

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

## App Store

Open App Store, Click profile image, then install all essential software, below lists some useful software:

+ WPS Office (for `.xlsx`, `docx`, `ppt` files)
+ Foxmail (for businesses email,  e.g. 腾讯企业邮箱)
+ Magnet
+ GIPHY

## Fonts

Install some fonts.

+ Cascadia Code
+ Lato
+ MonoLisa
+ operator-mono
+ operator-ssm
+ qd-better-comic-sans-font
+ Source Code Pro

## Software Preferences

All preferences files are located at:

```
~/Library/Mobile Documents/com~apple~CloudDocs/Preferences/
```

### Terminal

`Command` + `,`, at the bottom of `Profiles` panel, click the down-cursor and then click import button, choose `[preferences-folder]/Terminal/Basic.terminal`.

### iTerm2

[iTerm2](http://www.iterm2.com/) is an open source replacement for Apple's Terminal. It's highly customizable and comes with a lot of useful features.

#### Installation

```sh
brew install --cask iterm2
```

#### General Preferences

Before you import preferences, you should logged into your iCloud first.

1. `Command` + `,` $\rightarrow$ `General` $\rightarrow$ `Preferences`
2. Check `Load preferences from a custom folder or URL`
3. Input `~/Library/Mobile Documents/com~apple~CloudDocs/Preferences/iTerm2` or click `Browse` to choose the folder
4. Check `Save changes Automatically`

> Once you've chosen preferences folder, you can click `Save Current Settings to Folder` to update your settings.

#### Profiles

1. `Profiles` $\rightarrow$ `General` $\rightarrow$ `Other Actions`
2. Import JSON Profiles
3. choose `~/Library/Mobile\ Documents/com~apple~CloudDocs/Preferences/iTerm2/Profiles.json`

#### Theme

Before you import the `one dark theme`, you should update it first.

```shell
cd ~/Library/Mobile\ Documents/com~apple~CloudDocs/Preferences/iTerm2/themes
./update.sh
```

When your color theme is updated, set your color presets by doing below steps:

1. `Profiles` $\rightarrow$ `Colors` $\rightarrow$ `Color Presets`
2. If it contains One Dark already, then we should click `Delete Preset` to remove it first
3. click `Import`, choose `~/Library/Mobile\ Documents/com~apple~CloudDocs/Preferences/iTerm2/themes/One Dark.itermcolors`