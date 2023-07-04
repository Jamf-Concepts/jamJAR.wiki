### Introduction

The jamJAR postflight stores it's configuration in the uk.co.dataJAR.jamJAR preference domain.

This can be set via defaults, a plist or (strongly recommended) a profile.

This profile should be installed at the Computer level.

If any keys are not set, then the below defaults are used.

### Defaults

```
<key>log_file_dir</key>
<string>/var/log/</string>
<key>log_file_name</key>
<string>jamJAR.log</string>
<key>no_msg_category</string>
<string>secret category</string>
<key>notifier_msg_installed</key>
<string>%s %s has been installed</string>
<key>notifier_msg_osupdatespending</key>
<string>macOS Updates available. Click here for more details</string>
<key>notifier_msg_nopending</key>
<string>No updates pending</string>
<key>notifier_msg_pending</key>
<string>Logout to complete pending updates</string>
<key>notifier_msg_title</key>
<string>jamJAR</string>
<key>notifier_msg_uptodate</key>
<string>Latest version of %s is installed.</string>
<key>notifier_path</key>
<string>/Library/Application Support/JAMF/bin/Management Action.app/Contents/MacOS/Management Action</string>
<key>notifier_sender_id</key>
<string>com.jamfsoftware.selfservice.mac</string>
<key>datajar_notifier</key>
<false/>
<key>datajar_notifier_always_pending_notify</key>
<true/>
<key>datajar_notifier_logout_button</key>
<string>Logout</string>
<key>delete_secure_auth</key>
<false/>
```

### log_file_dir

This is the directory in which the log file is created, this is created via the jamJAR postflight after every run. 

Prior to jamJAR 2.0:
The log rotates at midnight & appends the date to the old file.

As of jamJAR 2.0+:
The log rotates every 10MB, not archiving older versions.

Defaults to - string: `/var/log`

### log_file_name
Requires jamJAR 2.0+

Name for the log file created in the dir specified in log_file_dir, .log is appended to the name. 

Defaults to - string: `jamJAR`

### notifier_msg_installed

![](https://github.com/dataJAR/jamJAR/blob/master/images/jamJAR-installed.png)

The notification text to display when an item is installed, this requires 2 string placeholders (`%s`). 

These are then passed the following:
1. Item Name (i.e. Google Chrome).
2. Item Version (i.e. 56.0.2924.87).

Defaults to - string: `%s %s has been installed`, where the first `%s` it the item name and the second `%s` the version.

### notifier_msg_nopending

![](https://github.com/dataJAR/jamJAR/blob/master/images/jamJAR-noupdates.png)

The notification text to display when all pending updates have been installed.

Defaults to - string: `No updates pending`

### notifier_msg_osupdatespending
Requires jamJAR 2.0+

The notification text to display when macOS updates are pending.

This leverages [Manual Apple Updates in Munki 5](https://github.com/munki/munki/wiki/manual-apple-updates-in-Munki-5)

Also requires that the `datajar_notifier` is set to `True` and is deployed to macOS clients and that Munki has `InstallAppleSoftwareUpdates` set to `True`

Example below shows this workflow with a re-branded [Notifier](https://github.com/dataJAR/Notifier) and [Munki](https://github.com/munki/munki) via [munki_rebrand](https://github.com/ox-it/munki-rebrand)

![](https://github.com/dataJAR/jamJAR/blob/master/images/jamJAR-macosupdates.gif)

Defaults to - string: `macOS Updates available. Click here for more details`

### notifier_msg_pending

![](https://github.com/dataJAR/jamJAR/blob/master/images/jamJAR-pending.png)

The notification text to display when there are updates pending.

Currently blocking apps or apps requiring a restart action will all trigger this notification.

Defaults to - string: `Logout to complete pending updates`

### notifier_msg_title

The notification text title. 

Defaults to - string: `jamJAR`

### notifier_msg_uptodate

![](https://github.com/dataJAR/jamJAR/blob/master/images/jamJAR-latest.png)

The notification text to display when a jamJAR policy is initiated via Self Service & the title attempted to install is up-to-date.

This requires 1 string placeholders (`%s`), which defaults to Item Name (i.e. Google Chrome).

Defaults to - string: `Latest version of %s is installed.`, where `%s` is the items name.

### notifier_path

The path of the application sending the notifications.

If this is defined within jamJAR preferences but is missing, then no notifications are sent when a user is logged in. The only notifications will be from Munki status over the loginwindow.

Defaults to - string: `/Library/Application Support/JAMF/bin/Management  Action.app/Contents/MacOS/Management Action`

### notifier_sender_id

The bundle ID of the application that sent the notification, if using only [terminal-notifier](https://github.com/julienXX/terminal-notifier) or [Notifier](https://github.com/dataJAR/Notifier), this should be `/Applications/Managed Software Center.app` (or whatever the path to MSC is, if using MSC).

Note, Jamf's Management Action doesn't use this.

Defaults to - string: `com.jamfsoftware.selfservice`

### datajar_notifier

Boolean that determines if jamjar should use the datajar notifier for notifications.

With jamJAR 2.0+ this changes the notifications sent.

* If any pending notification is to be sent for either [macOS updates](https://github.com/dataJAR/jamJAR/wiki/jamJAR-Preferences/_edit#notifier_msg_osupdatespending) or [other updates](https://github.com/dataJAR/jamJAR/wiki/jamJAR-Preferences/_edit#notifier_msg_nopending) , a persistent Alert notification is sent.
* Other notifications will be the banner, non-persistent notification.

(NOTE: If using [Notifier](https://github.com/dataJAR/Notifier) you can set all notifications to Alert or Banner via a notifications configuration profile)

Defaults to - boolean: `False`

### datajar_notifier_always_pending_notify
Requires jamJAR 2.1+ and `datajar_notifier` to be set to `True`

Set to `False` to have jamJAR only notify when more pending apple updates and installs are found than the prior run, where the default (`True`) notifies of pending apple updates and installs for every run.

Defaults to - boolean: `True`

### datajar_notifier_logout_button
Requires jamJAR 2.0+ and `datajar_notifier` to be set to `True`

Sets the title for the logout button shown in the Alert notifications.

Defaults to - string: `Logout`

### delete_secure_auth
Requires jamJAR 2.0+

If set to `True`, deletes the `AdditionalHttpHeaders key` in `/private/var/root/Library/Preferences/ManagedInstalls.plist`

Defaults to - boolean: `False`

