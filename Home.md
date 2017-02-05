<p align="center">
   <img src="https://github.com/dataJAR/jamJAR/blob/master/images/jamJAR.png" height="100" >
 </p>

# Overview

jamJAR is a project that has two modes:

### Standard Mode

In standard mode, jamJAR combines Jamf Pro & Munki. Leveraging policies from Jamf Pro & the LocalOnlyManifest option from Munki.

In this mode, Jamf Pro updates items in a Mac Clients jamJAR LocalOnlyManifest & then runs Munki. After every Munki run, the jamJAR postflight then processes the ManagedInstallReport.plist found within the Managed Installs directory &, (based on conditions explained later), either:

* Removes the item from the LocalOnlyManifest.
* Sends a notification that the item has been installed.
* Sends a notification that installs are pending & advises a logout.
* Updates the clients inventory on Jamf Pro, & the optional jamJAR extension attribute.

### Munki Mode (experimental, testers needed & PR's wanted!)

In Munki mode, only the jamJAR postflight is needed. The postflight will not modify the clients manifest, but notifications will be sent if the criteria for sending notifications has been met.

# Requirements

To start using jamJAR, the following requirements must be met:

* A working & tested [Munki](https://github.com/munki/munki) setup.
* When used in the [Standard mode](https://github.com/dataJAR/jamJAR/wiki#standard-mode), a working & tested [Jamf Pro](https://www.jamf.com/products/jamf-pro/) instance is also needed.
* When used in [Munki mode](https://github.com/dataJAR/jamJAR/wiki#munki-mode), a notification application like [terminal-notifier](https://github.com/julienXX/terminal-notifier)

# Client Setup

With the above [Requirements](https://github.com/dataJAR/jamJAR/wiki/Introduction#requirements) met, we can now look at setting up things client side.

This is covered in the following:
* [[Munki Preferences]]
* [[jamJAR Preferences]]

# Jamf Pro Setup
* [[Script]]
* [[Policy]]
* [[Extension Attribute]]