### Introduction

This page details the client side installation of jamJAR.

### LocalOnlyManifest

As the jamJAR process is modifying a [LocalOnlyManifest](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest), this needs to be defined is defined within the ManagedInstalls.plist.

This only needs defining in advance, not creating.

### jamJAR Postflight Installation

The jamJAR's [postflight](https://github.com/dataJAR/jamJAR/tree/master/postflight) should be installed within `/usr/local/munki/` with ownership of root:wheel & a mode 755.

### Notification App

If the default Management Action.app is not wanted for notifications, then the wanted application needs to be deployed.

If this is defined within [jamJAR preferences](https://github.com/dataJAR/jamJAR/wiki/jamJAR-Preferences#notifier_path) but is missing, then no notifications are sent when a user is logged in. The only notifications will be from Munki status over the loginwindow.