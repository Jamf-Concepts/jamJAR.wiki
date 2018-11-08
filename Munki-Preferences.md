### Introduction

A full list of Munki's preference keys can be found at: [https://github.com/munki/munki/wiki/Preferences](https://github.com/munki/munki/wiki/Preferences)

When using Munki in the context of jamJAR, the following preferences for Munki should be set.

### Example

```
<key>AppleSoftwareUpdatesOnly</key>
<false/>
<key>ClientIdentifier</key>
<string>arbitrary_name</string>
<key>InstallAppleSoftwareUpdates</key>
<false/>
<key>LocalOnlyManifest</key>
<string>Manifest.plist</string>
<key>SuppressUserNotification</key>
<true/>
```

### AppleSoftwareUpdatesOnly

This key when set to True, only installs updates from an Apple Software Update server. No munki repository is needed or used. 

_Not typically used with jamJAR._

### ClientIdentifier

Set this to either a manifest name that is within the Munki Repo & just contains the catalogs that hold items you wish to deploy via jamJAR, or leave blank to use the defaults of: fully-qualified hostname, "short" hostname, serial number and finally, "site_default". 

_Should be set to either a value of the manifest in your jamJAR Munki repo, or `site_default` (with `site_default` being a valid Manifest as above)_

**NOTE:** jamJAR does not set catalogs in the clients manifest, so create a manifest or edit the site_default to contain the catalogs you wish jamJAR to grab items from.

### InstallAppleSoftwareUpdates

Currently, jamJAR has not been tested with Apple Software Updates. Therefore this key should be set to false for now. 

_Not used with jamJAR._

### LocalOnlyManifest

When a LocalOnlyManifest is defined, Munki will use this over a manifest found within the Munki repo. The manifest that matches the [ClientIdentifier](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#clientidentifier) is then only used for retrieving the Catalogs to search for items within.

_Required for jamJAR. `Manifest.plist` is fine to use in most situations_

### ManagedInstallDir

By default, Munki sets this to `/Library/Managed Installs/`, this can be changed by the admin & if changed. jamJAR will pick up the path that the admin defines. 

_Not typically used with jamJAR._

### SuppressUserNotification

Set this to `True` to stop Munki from launching Managed Software Centre when updates are available or pending. 

_Optional in jamJAR, depending on your requirements_