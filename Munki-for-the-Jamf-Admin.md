## Getting Started

While jamJAR is designed to be the "glue" between Jamf and munki, this wiki is not meant to be a comprehensive deployment guide for munki.  The [munki wiki](https://github.com/munki/munki/wiki) is extensive and already well-documented.

The purpose of this wiki then is to help the Jamf Admin hit the ground running and quickly implement jamJAR.

## I Have a Jamf, Why Do I Need a Munki?

If you have been a Jamf Admin for any length of time, you are likely aware of the painful process of getting software into your Jamf distribution point, creating a policy to install the software, and scoping that policy to just the machines that need it.

If you happen to be using a tool like [autopkg](https://github.com/autopkg/autopkg) (which is awesome!) to automate the software import, policy creation and smart group scoping for new software versions, there is something fairly critical that the Jamf & policy logic isn't taking into account - is this software version supported on the version of macOS that's installed?  This is particularly important with certain Apple software (_we're looking at you iWork suite_) which is frequently updated only for the newest version of macOS. 

Additionally, some software have additional requirements - a particular driver or other software being already installed, or the prior software version being uninstalled before the new version - which make it challenging and clunky to maintain in Jamf.

Munki helps you address this by including preferences like [`requires`](https://github.com/munki/munki/wiki/Pkginfo-Files#requires) and [`update_for`](https://github.com/munki/munki/wiki/Pkginfo-Files#update_for) for your software to ensure it's installed in a particular order, `minimum_os_version` so you don't inadvertently install a patch that's not supported by the running macOS version, as well as a plethora of scripts tied to the software title itself (rather than tacked on to a policy) as part of the install or uninstall.  See the [full list of munki preference keys](https://github.com/munki/munki/wiki/Supported-Pkginfo-Keys#keys).

Long story short, we **need** a munki to help make our jobs easier and be better admins!

## So I Need a Munki ...

Yes!  At the end of the day, munki depends on [a few things](https://github.com/munki/munki/wiki#requirements).

### 1) Create a munki_repo

Since you're using Jamf, you already have a configured distribution point (DP) which stores your software.  By default, Jamf uses SMB/AFS to mount the DP to your endpoints in order to download software, which is great.  However, you have the ability to use HTTP/HTTPS distribution as well.

If you already have a web server setup for HTTP/HTTPS distribution, you're already ahead of the game and can simply repurpose this to server as your `munki_repo`.  If you're currently setup only for SMB/AFS mounting, that's OK, too.  You have a few options for setting up a web server for use with munki:

1. Use a Docker container
2. Setup a local web server of your choice

#### Use a Docker container

If you're not familiar with Docker, this may not be your best first choice.  Although, you may decide to use this opportunity to get your feet wet, as there are several docker images ready and available to install for this purpose.

* [macadmins/netboot-httpd](https://hub.docker.com/r/macadmins/netboot-httpd/)
    * Just a nginx web server
* [macadmins/munki](https://hub.docker.com/r/macadmins/munki/)
    * Web server w/ munki out of the box

Docker runs on all major platforms, so you can quickly install Docker on your OS of choice, pull a web server image ...

`docker pull <docker/imagename>`

... and build yourself a container.

Before you build your container, you'll want to create your munkisort of persistent storage.  Mount your Jamf DP ... 
