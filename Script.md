### Introduction

This page details jamJAR's script, which can found [here.](https://github.com/dataJAR/jamJAR/tree/master/script).

### Parameters

jamJAR's script has several parameters, for assignment when called via a Jamf Pro policy, these are detailed below.

This script should only be used if in [standard mode](https://github.com/dataJAR/jamJAR/wiki#standard-mode) & a [LocalOnlyManifest](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) is in use.

Parameters $4, $5, $6 & $7 need to have the ItemName from within the Munki repo (i.e. GoogleChrome).

### $4 (Add to installs)

If the $4 parameter is defined, this item is added to the [LocalOnlyManifest's](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_installs array.


### $5 (Remove from installs)

If the $5 parameter is defined, this item is removed to the [LocalOnlyManifest's](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_installs array.

### $6 (Add to uninstalls)

If the $6 parameter is defined, this item is added to the [LocalOnlyManifest's](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_uninstalls array.


### $7 (Remove from uninstalls)

If the $7 parameter is defined, this item is removed to the [LocalOnlyManifest's](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_uninstalls array.

### $8 (Yolo Mode)

$8 if set to `ENGAGE`, the jamJAR script runs Munki using 1st the `managedsoftwareupdate --checkonly` then `managedsoftwareupdate --installonly` options.

Affectively forcing the installation/uninstallation of the defined items & any pending items.