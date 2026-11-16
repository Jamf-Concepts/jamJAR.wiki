### Introduction

This page details jamJAR's script, which can found [here.](https://github.com/Jamf-Concepts/jamJAR/blob/master/policy%20script/jamJAR.sh)

v3.0 of the policy script will not work with jamJAR < 3.0, due to the way the script interacts with jamJAR.

With 3.0+, Each title in a comma-separated parameter is passed individually to the binary:

```
/usr/local/munki/jamJAR --add-to-installs <title> [--force] [--verbose]
/usr/local/munki/jamJAR --remove-from-installs <title> [--force] [--verbose]
/usr/local/munki/jamJAR --add-to-uninstalls <title> [--force] [--verbose]
/usr/local/munki/jamJAR --remove-from-uninstalls <title> [--force] [--verbose]
```

### Parameters

jamJAR's script has several parameters, for assignment when called via a Jamf Pro policy, these are detailed below.

Parameters $4, $5, $6 & $7 need to have the ItemName for one or more items within the Munki repo (i.e. GoogleChrome).

You can supply one or more ItemNames into the parameters $4 - $7 below separated by commas.

ex. `GoogleChrome,Firefox,Slack`

Parameters $8 and $9 are optional.

| Parameter | Description|
|---|---|
| `$4` | Add to installs (comma-separated) |
| `$5` | Remove from installs (comma-separated) |
| `$6` | Add to uninstalls (comma-separated) |
| `$7` | Remove from uninstalls (comma-separated) |
| `$8` | **Force mode** — set any value to force immediate install/uninstall. The "ENGAGE" keyword is no longer required; any non-empty string enables force mode. |
| `$9` | **Verbose mode** — set any value to enable verbose logging to `/var/log/jamJAR.log`. |

#### Parameter Length

The character length of parameters supplied in Jamf scripts is currently limited to 255.  Anything beyond this length is cutoff.  There are several [feature requests](https://www.jamf.com/jamf-nation/search?query=parameter+limit&tag=&previousSearchableType=FEATURE_REQUEST&searchableType=FEATURE_REQUEST&searchableRange=ANY_TIME&searchableSort=MOST_RELEVANT&featureRequestStatusFilter=ALL_STATUSES&tagChoice=allTags) on Jamfnation to expand this, so if this is something you want to see definitely give them an upvote.

### $4 (Add to installs)

If the $4 parameter is defined, this item is added to the [LocalOnlyManifest's](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_installs array.

This will result in jamJAR instructing Munki to install the App (if not already installed), and to continuing patching it using updates in the Munki repo (if already installed).

### $5 (Remove from installs)

If the $5 parameter is defined, this item is removed from the [LocalOnlyManifest's](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_installs array.

### $6 (Add to uninstalls)

If the $6 parameter is defined, this item is added to the [LocalOnlyManifest's](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_uninstalls array.

This will result in jamJAR instructing Munki to uninstall the App using the method specified in the [pkginfo](https://github.com/munki/munki/wiki/Supported-Pkginfo-Keys) file (if already installed), or to will do nothing (if not installed).

### $7 (Remove from uninstalls)

If the $7 parameter is defined, this item is removed from the [LocalOnlyManifest's](https://github.com/dataJAR/jamJAR/wiki/Munki-Preferences#localonlymanifest) managed_uninstalls array.

### $8 (Force Mode)

If any value is passed to $8, then force the immediate install/uninstall of the action passed to $4 or $6. 

### $9 (Verbose Mode)

If any value is passed to $9 then enable verbose logging to `/var/log/jamJAR.log` is enabled.

### Log streaming

The script uses `tail -f /var/log/jamJAR.log` during each call so binary output is surfaced
in the Jamf Pro policy log in real time.