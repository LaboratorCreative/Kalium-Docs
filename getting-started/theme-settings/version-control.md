---
description: Install any released version of Kalium, to go back after an update or to repair the theme's files.
---

# Version Control

Version Control installs any released version of Kalium over the one you run: an older one to go back after an update, the same one to repair damaged files, or a newer one to update.

{% hint style="warning" %}
Screenshot needed: Kalium -> Settings -> Version Control on a licensed site, with an older version selected in the list. Show: the version list, the Revert button and the "Installed version" line under them; crop out the other sections' content. Caption: "Kalium -> Settings -> Version Control".
{% endhint %}

### Install another version

1. Go to **Kalium** -> **Settings** -> **Version Control**.
2. Pick a version from the list. Versions are listed newest first, yours is marked **(installed)**, and the newest one older than yours is already selected.
3. Click **Revert**.
4. Check the version the popup names, then click its button: **Revert** for an older version, **Reinstall** for the one you run, **Update** for a newer one.
5. Enter your FTP or SSH details if WordPress asks for them. It asks only where it also asks during a normal theme update.
6. Wait until the progress screen says the version was installed, then click **Return to Version Control**.

{% hint style="warning" %}
Screenshot needed: Kalium -> Settings -> Version Control after choosing an older version and clicking Revert. Show: the confirmation popup naming the version, with its Cancel and Revert buttons; crop out most of the page behind it. Caption: "The confirmation before a version is installed".
{% endhint %}

The list is refreshed once an hour at most, so a version released minutes ago may not be in it yet.

### What it changes

Only the theme's files. Your settings, content, uploads and child theme aren't touched.

The install runs like a WordPress theme update. Visitors see the maintenance message for a moment while the files are swapped. Your current files are set aside first and put back if the download or the install fails, so the site stays on the version it had.

Version Control keeps no copy of your site. For that, use a backup plugin or your host's backups.

### What it needs

When one of these is missing, the list and **Revert** are disabled and a message under them says why.

* An activated license. The download is signed with your license key. See [Install and Activate Kalium](../installation/README.md).
* A license the Kalium server accepts. An expired license still sees the list, but the download is refused when you confirm, and the progress screen shows the server's reason. See [License](../license/README.md).
* A theme folder named `kalium`. Every release unpacks to that name, so rename a folder such as `kalium-1`.
* A user who can update themes, administrators by default.

For developers: a theme folder that contains a `.git` folder also disables Version Control, because installing a version would delete the folder with its repository. Switch versions with Git.

### Going back to Kalium 4

After an upgrade to Kalium 5, pick Kalium 4.8.3 or a later 4.x version. Kalium 4 can't read the settings the upgrade converted. From 4.8.3 on it notices them and offers **Restore Kalium 4 Settings**, which puts back the copy of your Kalium 4 settings the upgrade saved. Older 4.x versions have no such step.

The whole way back is in [Migrating from Kalium 4 to 5](../migrating-from-kalium-4-to-5/README.md).
