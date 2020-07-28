### Introduction

The jamJAR postflight stores it's configuration in the uk.co.dataJAR.jamJAR preference domain.

This can be set via defaults, a plist or (strongly recommended) a profile.

This profile should be installed at the Computer level.

If any keys are not set, then the below defaults are used.

### Defaults

```
<key>log_file_dir</key>
<string>/var/log/</string>
<key>no_msg_category</string>
<string>secret category</string>
<key>notifier_msg_installed</key>
<string>%s %s has been installed</string>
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
```

### log_file_dir

This is the directory in which the jamJAR.log is created, this is created via the jamJAR postflight after every run. The log rotates at midnight & appends the date to the old file.

### no_msg_category

Titles installed by jamJAR with the category defined within this key will not post a notification.

### notifier_msg_installed

![](https://github.com/dataJAR/jamJAR/blob/master/images/jamJAR-installed.png)

The notification text to display when an item is installed, this requires 2 string placeholders (`%s`). 

These are then passed the following:
1. Item Name (i.e. Google Chrome).
2. Item Version (i.e. 56.0.2924.87).

### notifier_msg_nopending

![](https://github.com/dataJAR/jamJAR/blob/master/images/jamJAR-noupdates.png)

The notification text to display when all pending updates have been installed.

### notifier_msg_pending

![](https://github.com/dataJAR/jamJAR/blob/master/images/jamJAR-pending.png)

The notification text to display when there are updates pending.

Currently blocking apps or apps requiring a restart action will all trigger this notification.

### notifier_msg_title

The notification texts title. 

Defaults to `jamJAR`

### notifier_msg_uptodate

![](https://github.com/dataJAR/jamJAR/blob/master/images/jamJAR-latest.png)

The notification text to display when a jamJAR policy is initiated via Self Service & the title attempted to install is up-to-date.

This requires 1 string placeholders (`%s`), which defaults to Item Name (i.e. Google Chrome).

### notifier_path

The path of the application sending the notifications.

Currently only [terminal-notifier](https://github.com/julienXX/terminal-notifier) & Jamf Pro's Management Action have been tested.

If this is defined within jamJAR preferences but is missing, then no notifications are sent when a user is logged in. The only notifications will be from Munki status over the loginwindow.

Defaults to Management Action.

### notifier_sender_id

The bundle ID of the application that sent the notification, this is only used for [terminal-notifier](https://github.com/julienXX/terminal-notifier), but seems that Jamf Pro's Management Action ignores this if sent.

If this preference is not configured, `com.jamfsoftware.selfservice` is used.

### datajar_notifier

Boolean that determines if jamjar should use the datajar notifier for notifications.

Defaults to `False`