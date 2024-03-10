## Requirements
AutoPkg requires that the following items be installed in order to run:
* AutoPkg itself,
* Python3, and
* Git.

Every AutoPkg release (pkg installer) as of version 2.0 includes a version of Python3, so that does not need to be installed separately. The AutoPkg installer installs and loads a LaunchDaemon used by AutoPkg’s packaging component. This allows AutoPkg to build packages without requiring root privileges. Git is used by AutoPkg to add new community recipe repos, and to keep them up to date.

## Installing Manually
First, download and install the [latest pkg release of **AutoPkg**](https://github.com/autopkg/autopkg/releases/latest). Note that the pkg installer for AutoPkg is unsigned, so if you install via double-clicking the pkg in the Finder, you will get a message stating that it cannot be opened.

<img width="260" alt="AutoPkg Gatekeeper message" src="https://github.com/autopkg/autopkg/assets/4193278/ba05da45-8563-45c8-9540-a32a19f16575">

In order to install the pkg, you must Open the pkg from the contextual menu in the Finder (i.e., control-click or right-click on the AutoPkg pkg installer and select Open from the menu that appears).
 
<img width="317" alt="Contextual menu with Open selected" src="https://github.com/autopkg/autopkg/assets/4193278/db29ea85-77ac-4403-bbaf-b1723d0bac8e">

If successful, you will be asked to confirm you want to open the pkg by clicking the Open button. This will allow the installation of AutoPkg to proceed.

<img width="260" alt="Message when installing AutoPkg using the contextual Open menu" src="https://github.com/autopkg/autopkg/assets/4193278/6ac5d821-8681-486e-a62e-ee148add197e">

There are a number of ways to install **Git**. If you have Xcode installed, you already have Git installed. You can also install Git by triggering an installation of the Command Line Tools for Xcode in one of these two ways:
* In the Terminal, type the command `xcode-select --install` or just `git` (OS X Mavericks 10.9 or later); you will then be prompted in the GUI asking if you want to install the Command Line Tools for Xcode if they are not already installed;
* Download the latest Command Line Tools for Xcode from [developer.apple.com/download/all/](https://developer.apple.com/download/all/) (free Developer account required) and install the pkg.

Finally, the [the Git project download page for macOS](https://git-scm.com/download/mac) also describes other ways to get Git.
