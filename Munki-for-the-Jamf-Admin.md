## Getting Started

While jamJAR is designed to be the "glue" between Jamf and munki, this wiki is not meant to be a comprehensive deployment guide for munki.  The [munki wiki](https://github.com/munki/munki/wiki) is extensive and already well-documented.

The purpose of this wiki then is to help the Jamf Admin hit the ground running and quickly implement jamJAR.

## I Have a Jamf, Why Do I Need a Munki?

If you have been a Jamf Admin for any length of time, you are likely aware of the painful process of getting software into your Jamf distribution point, creating a policy to install the software, and scoping that policy to just the machines that need it.

If you happen to be using a tool like [autopkg](https://github.com/autopkg/autopkg) (which is awesome!) to automate the software import, policy creation and smart group scoping for new software versions, there is something fairly critical that the Jamf & policy logic isn't taking into account - is this software version supported on the version of macOS that's installed?  This is particularly important with certain Apple software (_we're looking at you iWork suite_) which is frequently updated only for the newest version of macOS. 

Additionally, some software have additional requirements - a particular driver or other software being already installed, or the prior software version being uninstalled before the new version - which make it challenging and clunky to maintain in Jamf.

Munki helps you address this by including preferences like [`requires`](https://github.com/munki/munki/wiki/Pkginfo-Files#requires) and [`update_for`](https://github.com/munki/munki/wiki/Pkginfo-Files#update_for) for your software to ensure it's installed in a particular order, `minimum_os_version` so you don't inadvertently install a patch that's not supported by the running macOS version, as well as a plethora of scripts tied to the software title itself (rather than tacked on to a policy) as part of the install or uninstall.  See the [full list of munki preference keys](https://github.com/munki/munki/wiki/Supported-Pkginfo-Keys#keys).

Long story short, we **need** a munki to help us be better admins!

## So I Need a Munki ...

Yes!