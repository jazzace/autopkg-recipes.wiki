When AutoPkg is installed, the following items are added to the system:
* The code for AutoPkg is installed in `/Library/AutoPkg`;
* Two launchdaemons are installed in `/Library/LaunchDaemons`: `autopkgserver` and `autopkginstalld`;
* A symbolic link to the `autopkg` command is created at `/usr/local/bin/autopkg`;
* A symbolic link to the version of Python that AutoPkg installs is created at `/usr/local/authopkg/python` (which matches the shebang the AutoPkg code uses).

AutoPkg is run from the user context (any admin-level tasks that are needed are accomplished using the two daemons noted above). AutoPkg populates the user Library folder with the following additional items once you issue an AutoPkg command that requires them:
* `~/Library/Preferences/com.github.autopkg.plist` — contains the AutoPkg settings to be loaded (unless you specify otherwise);
* `~/Library/AutoPkg/RecipeRepos` — the folder where repos installed via the `repo-add` verb are stored;
* `~/Library/AutoPkg/RecipeOverrides` — the folder where recipe overrides are stored by default (it is possible to have multiple folders of overrides);
* `~/Library/AutoPkg/Cache` — the folder where the cache folders from each recipe run by AutoPkg are stored.

These locations are the default locations. You may change the locations of one or more of the folders mentioned by changing the appropriate value in the `com.github.autopkg` domain (see the [Preferences page](https://github.com/autopkg/autopkg/wiki/Preferences) for details). As well, you may want to create a folder at `~/Library/AutoPkg/Recipes` to locally store recipes you wish to run that are not available from a Git repository. (This folder is automatically included in the list of locations where AutoPkg searches for recipes.)