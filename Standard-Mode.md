### Introduction

This page details what actions jamJAR takes when Munki runs, when run under [standard mode](https://github.com/dataJAR/jamJAR/wiki#standard-mode).

### Postflight

jamJAR's postflight runs after Munki runs. This is after the various methods that can trigger Munki to run.

### ManagedInstallReport.plist

Munki creates ManagedInstallReport.plist within it's Managed Installs directory after every Munki run, but before the jamJAR postflight is ran.

It's this plist that jamJAR groks & then uses that information to perform any actions.

### Pending Items

Before any of the below events, jamJAR's postflight reads in the `PendingUpdateCount` value from Munki's ManagedInstalls.plist & compares against it's own `pending_count` which is written to /Library/Preferences/uk.co.dataJAR.jamJAR.plist.

### Installs

If Munki's ManagedInstallReport.plist contains any items within it's `InstallResults` &/or the `InstalledItems` arrays, which are also present within the clients [LocalOnlyManifest](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest), then the following events happen: 
* jamJAR's postflight removes the item from the [LocalOnlyManifests](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_installs array & an [installed](https://github.com/dataJAR/jamJAR/wiki/jamJAR-Preferences#notifier_msg_installed) notification is sent.
* jamJAR's postflight removes the item from the [LocalOnlyManifests](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_installs array with no [installed](https://github.com/dataJAR/jamJAR/wiki/jamJAR-Preferences#notifier_msg_installed) notification being sent.
* If the `PendingUpdateCount` value from Munki's ManagedInstalls.plist is not 0, & then jamJAR's postflight updates jamJAR's `pending_count` & writes the file `/private/tmp/com.googlecode.munki.installatlogout`. (The file `/private/tmp/com.googlecode.munki.installatlogout` triggers an install at the login window).
* The number of items within the `InstallResults` array for this Munki run is noted for later logging.

### Uninstalls

If Munki's ManagedInstallReport.plist contains any items within it's `RemovalResults` &/or the `RemovedItems` arrays, which are also present within the clients [LocalOnlyManifest](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest), then the following events happen: 
* jamJAR's postflight removes the item from the [LocalOnlyManifests](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_uninstalls array & no notification is sent.
* jamJAR's postflight removes the item from the [LocalOnlyManifests](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_uninstalls array with no notification being sent.
* The number of items within the `RemovalResults` array for this Munki run is noted for later logging.

### Pending Items

For pending items, the process differs:

* If the `PendingUpdateCount` value from Munki's ManagedInstalls.plist is not 0, & then jamJAR's postflight updates jamJAR's `pending_count` & writes the file `/private/tmp/com.googlecode.munki.installatlogout`. (The file `/private/tmp/com.googlecode.munki.installatlogout` triggers an install at the login window).
* If the `PendingUpdateCount` value from Munki's ManagedInstalls.plist is 0, & we have a greater number for jamJAR's `pending_count`, the [no updates](https://github.com/dataJAR/jamJAR/wiki/jamJAR-Preferences#notifier_msg_nopending) notification is sent & the file `/private/tmp/com.googlecode.munki.installatlogout` is deleted if exists. It's important to note that this includes pending installs & uninstalls.
* jamJAR's `pending_count` is noted for later logging.

### Warning Items

If Munki's ManagedInstallReport.plist contains any items within it's `Warnings` array, these warnings are printed out during policy execution.

If Munki has ran via one of it's usual scheduled runs, then the number of items in this array is noted.

### Updating Inventory

If any items were found in either the `InstallResults`, `InstallResults`, `RemovalResults` or `RemovedItems` arrays, then a recon is ran. This updates the client record within Jamf Pro.

### Removing Items

If an item was passed to either [$5](https://github.com/dataJAR/jamJAR/wiki/Script#5-remove-from-installs) or [$7](https://github.com/dataJAR/jamJAR/wiki/Script#7-remove-from-uninstalls), the item is removed from the [LocalOnlyManifests](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) & no notification is sent.