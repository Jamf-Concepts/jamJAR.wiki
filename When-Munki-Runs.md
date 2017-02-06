### Introduction

This page details what actions jamJAR takes when Munki runs.

**Note:** The below currently only applies to when running under [standard mode](https://github.com/dataJAR/jamJAR/wiki#standard-mode) & is to be updated with [munki mode](https://github.com/dataJAR/jamJAR/wiki#munki-mode) behaviour.

### Postflight

jamJAR's postflight runs after Munki runs. This is after the various methods that can trigger Munki to run.

### ManagedInstallReport.plist

Munki creates ManagedInstallReport.plist within it's Managed Installs directory after every Munki run, but before the jamJAR postflight is ran.

It's this plist that jamJAR groks & then uses that information to perform any actions.

### Pending Items

Before any of the below events, jamJAR's postflight reads in the `PendingUpdateCount` value from Munki's ManagedInstalls.plist & compares against it's own `pending_count` which is written to /Library/Preferences/uk.co.dataJAR.jamJAR.plist.

### Installations

If Munki's ManagedInstallReport.plist contains any items within it's `InstallResults` &/or the `InstalledItems` arrays, which are also present within the clients [LocalOnlyManifest](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest), then the following events happen: 
* If the item is within both the `InstallResults` array & the [LocalOnlyManifests](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_installs array, the jamJAR postflight removes the item from the [LocalOnlyManifests](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_installs array & an [installed](https://github.com/dataJAR/jamJAR/wiki/jamJAR-Preferences#notifier_msg_installed) notification is sent.
* If the item is within both the `InstalledItems` array & the [LocalOnlyManifests](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_installs array, the jamJAR postflight removes the item from the [LocalOnlyManifests](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_installs array & with no [installed](https://github.com/dataJAR/jamJAR/wiki/jamJAR-Preferences#notifier_msg_installed) notification being sent.
* If the `PendingUpdateCount` value from Munki's ManagedInstalls.plist is not 0, & then jamJAR's postflight updates jamJAR's `pending_count` & writes the file `/private/tmp/com.googlecode.munki.installatlogout`. (The file `/private/tmp/com.googlecode.munki.installatlogout` triggers an install at the login window).
* If the `PendingUpdateCount` value from Munki's ManagedInstalls.plist is 0, & we have a greater number for jamJAR's `pending_count`, the [no updates](https://github.com/dataJAR/jamJAR/wiki/jamJAR-Preferences#notifier_msg_nopending) notification is sent & the file `/private/tmp/com.googlecode.munki.installatlogout` is deleted if exists.