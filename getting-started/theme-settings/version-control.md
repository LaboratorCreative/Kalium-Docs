---
description: >-
  Reinstall any released version of Kalium, to go back after an update or to
  repair the theme files.
---

# Version Control

This page covers the Version Control section of the Kalium settings: what it lists, how to install another version, what it needs to work, and how to use it to go back to Kalium 4.

{% hint style="warning" %}
Screenshot needed: Kalium -> Settings -> Version Control with the version list, the Revert button and the "Installed version" line.
{% endhint %}

***

### Where to find it

Go to **Kalium** -> **Settings** -> **Version Control**.

***

### What it lists

The list holds every released version of Kalium, newest first, as the Kalium server publishes them.

* The version you're running is marked **(installed)**. The line under the list also shows it, as **Installed version**.
* The newest version older than yours is selected when the page opens, since that's the one you most likely want after an update.
* The list is refreshed at most once an hour. A version released a few minutes ago may not show yet.

***

### Installing another version

1. Go to **Kalium** -> **Settings** -> **Version Control**.
2. Choose a version from the list.
3. Click **Revert**.
4. Check the version named in the dialog that opens, then click its confirm button. It reads **Revert** for an older version, **Reinstall** for the version you're running, and **Update** for a newer one.
5. If WordPress asks for your FTP or SSH connection details, enter them. It asks only on servers where it asks for them during a normal theme update too.
6. Wait until the progress screen says the version was installed successfully.
7. Click **Return to Version Control**.

***

### What a revert changes

{% hint style="success" %}
**Only the theme files.** Your settings, content and uploads are not touched. A child theme isn't touched either.
{% endhint %}

The install runs the same way as a WordPress theme update:

* The site shows the maintenance message for a moment while the files are swapped.
* Your current theme files are set aside first. If the download or the install fails, they are put back, and the site stays on the version it had.

The same control works in both directions. Pick the version you're running to reinstall it and repair damaged theme files, or pick a newer one to update to it.

{% hint style="info" %}
Kalium doesn't keep its own copy of the theme before each update. Version Control downloads the version you choose instead. If you want a copy of your whole site before an update, use a backup plugin or your host's backup tool.
{% endhint %}

***

### What it needs

When something below is missing, the list and the **Revert** button are disabled, and a message under them says why.

**An activated license.**\
The download is signed with your license key. Without a key, the message reads "Activate the theme license to revert to another version." See [License Activation](../installation/license-activation.md).

**A license the Kalium server accepts.**\
An expired license still sees the list, but the download is refused when you confirm, and the progress screen shows the reason the server gave. Theme updates follow the same rule. See [License](../license/README.md).

**A theme folder named `kalium`.**\
Every release unpacks to a folder called `kalium`. If yours has another name, for example `kalium-1` after an upload, Version Control is disabled until you rename it. See [Installing via FTP](../installation/installing-theme-via-ftp.md).

**Permission to update themes.**\
Only users who can update themes on the site, administrators by default, can install a version.

{% hint style="info" %}
**For developers:** if the theme folder contains a `.git` folder, Version Control is disabled, because installing a version would delete the folder along with its repository. Switch versions with Git instead.
{% endhint %}

***

### Going back to Kalium 4

Version Control is the way back to Kalium 4 after an upgrade to 5.0. Pick a 4.x version in the list and install it.

Kalium 4 can't read the settings the upgrade converted. Kalium 4.8.2 and later notice this and offer **Restore Kalium 4 Settings**, which puts back the copy of your Kalium 4 settings the upgrade saved. TODO(verify): that 4.8.2 or later is published in the Version Control list.

The upgrade page covers the full process:

{% content-ref url="../migrating-from-kalium-4-to-5/README.md" %}
[README.md](../migrating-from-kalium-4-to-5/README.md)
{% endcontent-ref %}

{% hint style="info" %}
Earlier versions of Kalium saved a zip of the theme to your uploads folder before each update, named like `kalium-4.7.1-150126-0930.zip`. Those files stay where they are and aren't listed anywhere. Delete them by hand if you need the space.
{% endhint %}
