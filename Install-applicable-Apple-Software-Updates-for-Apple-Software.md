## Problem

When installing certain Apple software on a Mac - like Final Cut Pro & Motion - additional updates become available via Apple's Software Update mechanism.

As this software is subject to change by Apple, it's not a great long-term solution to import these into your `munki_repo` for deployment.

## Solution

If you are using something like [reposado](https://github.com/wdas/reposado) to mirror Apple's Software Update content and [enable munki to install these available updates for you](https://github.com/munki/munki/wiki/Apple-Software-Updates-With-Munki), you can use this in combination with jamJAR to install this available content after the initial software install.

## Use Case(s)?

### Self Service Software Install

See this [blog post](https://aporlebeke.wordpress.com/2018/06/14/jamf-munki-reposado-and-jamjar-a-solution-for-installing-applicable-apple-software-updates-via-self-service/) for more details.

Use Jamf Policy and [`jamJAR.py`](https://github.com/dataJAR/jamJAR/tree/master/script) script to install Final Cut Pro or Motion and trigger a subsequent `managedsoftwareupdate` run to install these updates.