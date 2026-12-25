---
description: Fix a starter site list that won't load, an install the server check stops, an install that ends partway, missing images and an uninstall that leaves something behind.
---

# Starter Site Import Problems

Installing a starter site creates pages and posts, downloads its media and installs several plugins in a few requests, so it's where server limits show first. Update Kalium before anything else, then find your case below. The install itself is covered in [Installing a Starter Site](../getting-started/installation/importing-a-starter-site.md).

### The starter sites list is empty or won't load

The list comes from Kalium's API server each time you open the screen, and your server can't reach it.

1. Check the **System Status** card on **Kalium** -> **Dashboard** for **Theme API server is inaccessible**.
2. Go to **Tools** -> **Site Health** -> **Info** -> **Kalium Theme** and read **API server** for the reason.
3. Ask your host to allow outgoing HTTPS requests from the **Server IP address** shown there.

See [Hosting Problems](bad-hosting-environment.md).

### The install dialog says Active Subscription Required

Starter sites install only with an active license. No license, or an expired one that isn't a lifetime license, stops the dialog here.

Activate or renew the license, then reload the screen. See [License and Activation Problems](license-and-activation.md).

### The server check stops the install

After you click **Install**, Kalium checks the server before it writes anything. Each message says what your server has and what the install needs.

| Message about | What it means | What to do |
| --- | --- | --- |
| Memory | The PHP memory limit is under 256 MB. A warning | Ask your host to raise `memory_limit` to 256 MB |
| Zip | PHP's Zip extension is missing, so the media can't be unpacked. An error | Ask your host to enable it |
| Disk space | The uploads folder is short of room for the media and the plugins. An error | Free up space, or ask your host for more |
| Theme API | Kalium's API server doesn't answer. An error | See [the list won't load](#the-starter-sites-list-is-empty-or-wont-load) |
| Time limit | The PHP time limit is under 30 seconds. A warning | Ask your host to raise `max_execution_time` |

A **Server limits warning** lets you click **Continue**, or **Increase limits** to stop and raise them first. **Error (the install could not continue)** stops before anything is written.

{% hint style="warning" %}
Screenshot needed: on a server with a 128 MB memory limit, go to Kalium -> Starter Sites and click Install on any site. Show: the Server limits warning dialog with its Memory message and the Increase limits and Continue buttons. Caption: "A warning lets you continue; an error stops the install".
{% endhint %}

### The install asks for FTP details

Your server can't write plugin files directly, so WordPress asks for FTP credentials before it installs the plugins.

Enter the details your host gave you, or ask your host to let WordPress write to its own folders. Closing the form stops the install.

### An error dialog appears during the install

A dialog titled **Error -** and the part's name stops the install at that part.

1. Read the message. "The server is low on memory" means the content import ran out of memory. A file that "could not be written" means the disk is full or the uploads folder isn't writable.
2. Raise the limit or free the space.
3. Click **Retry** to run the part again, **Continue** to skip it, or **Abort** to stop.

### The install ends with Oops!

**Oops!** means the starter site was only partly installed, and the finish screen lists the errors. The parts that did install are recorded: the card shows **Installed** and lists them under **Imported:**.

1. Fix what the errors name, usually a server limit.
2. Click **Uninstall** on the Installed card and wait for **Uninstall complete**.
3. Install the starter site again.

Installing a different starter site doesn't finish this one. Only one is installed at a time, and installing another removes the current one first.

{% hint style="warning" %}
Screenshot needed: let a starter site install end with errors (for example with a full uploads folder). Show: the Oops! finish screen with its list of errors. Caption: "Oops! lists what didn't install".
{% endhint %}

### Images are missing after the install

The media arrives as one archive with the **Content** part, and it's the largest download of the install. If the install ended with **Oops!** and errors about downloads or media, it didn't arrive.

1. Check the Zip and Disk space rows of [the server check](#the-server-check-stops-the-install).
2. Uninstall the starter site and install it again.
3. If images still fail, your host may block the download. Contact support with the **Server IP address** from Site Health.

### The site doesn't match the demo

A part or a plugin the demo needs wasn't installed.

1. Check that the page builder the starter site is built for is active: the block editor, Elementor or WPBakery. Where a starter site comes in more than one, the install asked you to pick.
2. Check that every plugin installed. Bundled premium plugins can't download without an active license.
3. Check that you left every part under **Content** ticked, **Site Options** and **Sliders** included.
4. Uninstall the starter site and install it again with every part ticked.

### The install says there's existing content

Your site already has posts, pages or menus at the IDs the starter site uses.

Click **Install anyway** to install beside your content, which isn't moved or overwritten, or **Cancel** to stop before anything is written. A fresh WordPress site gives the cleanest result.

### Uninstall left something behind

Uninstalling activates the starter site's plugins first, so their content can be removed too. When a plugin can't be activated, the finish screen lists what stays behind in it, such as its sliders or forms.

1. Install and activate that plugin in **Kalium** -> **Plugins**.
2. Delete what's left in the plugin's own screen.

The starter site's plugins and its child theme stay installed, and with **Deactivate required plugins** ticked the plugins are deactivated. Changes you made to the starter site's content go with it, so copy what you want to keep before you uninstall.
