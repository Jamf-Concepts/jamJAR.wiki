### Introduction

The jamJAR postflight stores it's configuration in the uk.co.dataJAR.jamJAR preference domain.

This can be set via defaults, a plist or (strongly recommended) a profile.

This profile should be installed at the Computer level.

### Defaults

```
<key>log_file_dir</key>
<string>/var/log/</string>
<key>munki_mode</key>
<false/>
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
<string>com.jamfsoftware.selfservice</string>
```

### log_file_dir

This is the directory in which the jamJAR.log is created, this is created via the jamJAR postflight after every run. The log rotates at midnight & appends the date to the old file.

### munki_mode (experimental, testers needed & PR's wanted!)

Set to `True` to enable [Munki Mode](https://github.com/dataJAR/jamJAR/wiki#munki-mode-experimental-testers-needed--prs-wanted)

### 