## Requirements
AutoPkg requires that the following items be installed in order to run:
* the AutoPkg code itself,
* Python3, and
* Git.

Every AutoPkg release (pkg installer) as of version 2.0 includes a version of Python3, so that does not need to be installed separately. The AutoPkg installer installs and loads a LaunchDaemon used by AutoPkg’s packaging component. This allows AutoPkg to build packages without requiring root privileges. Git is used by AutoPkg to add new community recipe repos and to keep them up to date.

## Installing Manually
First, download and install the [latest pkg release of **AutoPkg**](https://github.com/autopkg/autopkg/releases/latest). Note that the pkg installer for AutoPkg is unsigned, so if you install via double-clicking the pkg in the Finder, you will get a message stating that it cannot be opened.

<img width="260" alt="AutoPkg Gatekeeper message" src="https://github.com/autopkg/autopkg/assets/4193278/ba05da45-8563-45c8-9540-a32a19f16575">

In order to install the pkg from the Finder, you must Open the pkg from the contextual menu (i.e., control-click or right-click on the AutoPkg pkg installer and select Open from the menu that appears).
 
<img width="317" alt="Contextual menu with Open selected" src="https://github.com/autopkg/autopkg/assets/4193278/db29ea85-77ac-4403-bbaf-b1723d0bac8e">

If successful, you will be asked to confirm you want to open the pkg by clicking the Open button. This will allow the installation of AutoPkg to proceed.

<img width="260" alt="Message when installing AutoPkg using the contextual Open menu" src="https://github.com/autopkg/autopkg/assets/4193278/6ac5d821-8681-486e-a62e-ee148add197e">

There are a number of ways to install **Git**. If you have Xcode installed, you already have Git installed. You can also install Git by triggering an installation of the Command Line Tools for Xcode in one of these ways:
* In the Terminal, type the command `xcode-select --install` or just `git` (OS X Mavericks 10.9 or later); you will then be prompted in the GUI asking if you want to install the Command Line Tools for Xcode if they are not already installed;
* Download the latest Command Line Tools for Xcode from [developer.apple.com/download/all/](https://developer.apple.com/download/all/) (free Developer account required) and install the pkg.

Finally, the [the Git project download page for macOS](https://git-scm.com/download/mac) describes various ways to get Git.

## Automated Installation
Currently, there is one known automation that installs everything needed to run AutoPkg:
* AutoPkgSetup by Graham Pugh: [github.com/grahampugh/AutoPkgSetup](https://github.com/grahampugh/AutoPkgSetup) — this script also supports some configuration options, particularly those needed to support the JamfUploader suite of shared processors.

Previously, [AutoPkgr](https://github.com/lindegroup/autopkgr) supported installing AutoPkg and Git via clicking buttons within the interface. Since this relied on Python 2.7 being available on the system, it can no longer install AutoPkg (it can only _update_ the version already installed on the system). You can still install Git by clicking on the Install Git button in the Install tab of the interface.