### Introduction

This page details the client side installation of jamJAR.

### LocalOnlyManifest

If we're in [https://github.com/dataJAR/jamJAR/wiki#standard-mode](standard mode) & a [https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest](LocalOnlyManifest) is defined within the ManagedInstalls.plist, then this will either be amended or created when jamJAR's postflight is run.

This only needs defining in advance, not creating.

### jamJAR Postflight Installation

The jamJAR's [https://github.com/dataJAR/jamJAR/tree/master/postflight](postflight) should be installed within `/usr/local/munki/` with ownership of root:wheel & a mode 755.

### Notification App

If the default Management Action.app is not wanted for notifications, then the wanted application needs to be deployed.

If this is defined within [https://github.com/dataJAR/jamJAR/wiki/jamJAR-Preferences#notifier_path](jamJAR preferences) but is missing, then no notifications are sent when a user is logged in. The only notifications will be from Munki status over the loginwindow.