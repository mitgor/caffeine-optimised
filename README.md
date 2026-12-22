![Icon](https://www.intelliscapesolutions.com/img/apps/caffeine/Icon.png)
# Caffeine
###### Don't let your Mac fall asleep.

Caffeine is a tiny program that keeps your Mac awake, useful for ensuring that long running tasks aren't interrupted by your computer going to sleep.

> **This is an optimised fork of [IntelliScape/caffeine](https://github.com/IntelliScape/caffeine)**, the original project by Tomas Franzén and Michael Jones. It is not affiliated with or supported by IntelliScape. All credit for Caffeine goes to its original authors.

### What's different in 1.1.5

The features are the same, but it uses much less CPU and memory in the background:

| | 1.1.4 source | 1.1.5 |
|---|---|---|
| CPU, idle | 0.63% | 0.01% |
| CPU, active | 0.62% | 0.02% |
| Wakeups per second, idle | 35 | 0.3 |
| Memory, idle | 24.5 MB | 13.4 MB |

Measured over 20 seconds with Release builds on an Apple silicon Mac running macOS 27.2. Memory rises to about 30 MB once a window has been opened, until Caffeine is relaunched.

- The animated GIF in the permission window no longer plays while the window is closed.
- Windows are loaded the first time they are opened, rather than at launch.
- The 10 second timer only runs while Caffeine is active.

### Building

```
xcodebuild -project Caffeine.xcodeproj -target Caffeine -configuration Release MACOSX_DEPLOYMENT_TARGET=12.0 CODE_SIGN_STYLE=Manual CODE_SIGN_IDENTITY=- DEVELOPMENT_TEAM=
```

The app is written to `build/Release/Caffeine.app`. The project targets macOS 11.5, which recent versions of Xcode no longer accept, hence the override. This signs the app for use on your own Mac only.

### Installation

**[Download the latest version](https://github.com/mitgor/caffeine-optimised/releases/latest)** (macOS 12 or later, signed and notarised).

Unzip it, drag Caffeine into your Applications folder, then double-click the icon to launch it.

### Usage

Caffeine puts a coffee cup icon in the right side of your menu bar. Click the cup to toggle whether Caffeine is active or not -- a full cup means Caffeine will prevent your Mac from automatically going to sleep, dimming the screen or starting screen savers. An empty cup means your Mac will sleep normally.

![Menubar](https://www.intelliscapesolutions.com/img/apps/caffeine/Menubar.png)

For more control, right-click (or ⌘-click) the icon to show the menu. From here, you can access the preferences window or set a timeout if you only need Caffeine to prevent sleep for a little while.

![Menu](https://www.intelliscapesolutions.com/img/apps/caffeine/Menu.png)

Caffeine is intended to be simple, yet powerful. Options you can configure include whether to start Caffeine automatically every time you start up your Mac, whether Caffeine should activate every time it starts, and a default duration if you always want Caffeine to turn itself off after a set time.

![Preferences](https://www.intelliscapesolutions.com/img/apps/caffeine/Preferences.png)

### FAQ

##### Is this the same Caffeine that I've used before?

Yes! Tomas Franzén of Lighthead Software originally developed Caffeine in 2006, and it has been a well known and loved utility for Mac users for many years. Its simplicity has allowed it to continue working perfectly long after active development had ceased.

In 2018, we reached out to Tomas to inquire if we could continue development of Caffeine, as we believe it fits nicely with our vision of software that is simple, flexible and powerful.

Tomas has graciously provided the source code under an open source license, allowing us to continue developing Caffeine where he left off.

##### Does this work with Mojave (or Catalina)?

Yes, this version has been updated to work with the improved security and privacy controls that Apple released starting with macOS Mojave.

##### How is Caffeine different or better than alternatives (such as Amphetamine, KeepingYouAwake, etc)?

Due to the long period of inactivity for Caffeine, a lot of different and great options have been developed. While the alternatives are great apps and definitely worth your consideration, we believe that Caffeine's power lies in its simplicity and ease of use.

### Support

For problems specific to this fork, please open a pull request here. For Caffeine in general, common issues, troubleshooting tips and more can be found at https://www.intelliscapesolutions.com/apps/caffeine/support
