---
description: >-
  The list won't load, the requirement check stops the install, the install
  stops partway, the site is only partly installed, or Uninstall leaves
  something behind.
---

# Starter Site Import Problems

This page covers what goes wrong while installing or uninstalling a starter site, and how to fix it. Installing a starter site asks a lot of a server: it creates pages and posts, downloads the media and installs several plugins. Almost every problem comes down to one of three things: **server limits**, **an inactive license**, or **a server that can't reach Laborator**.

How to install and uninstall a starter site is covered on its own page:

{% content-ref url="../getting-started/installation/importing-a-starter-site.md" %}
[importing-a-starter-site.md](../getting-started/installation/importing-a-starter-site.md)
{% endcontent-ref %}

{% hint style="info" %}
**Before anything else, make sure Kalium is up to date.** Importer problems have been fixed in several releases.
{% endhint %}

***

### The starter sites list is empty or won't load

The list is fetched from Laborator when you open the screen, so it needs two things to work.

**Check first:**

1. **Is your license active?** Without one, the install dialog shows **Active Subscription Required**. See [License and Activation](license-and-activation.md).
2. **Can your server reach Laborator?** The **System Status** card on **Kalium** -> **Home** flags **Theme API server is inaccessible**. **Tools** -> **Site Health** -> **Info** -> **Kalium Theme** -> **API server** gives the reason, and **Server IP address** shows the address a firewall would block.

**The fix:** activate your license, then reload the page. If the API server isn't reachable, ask your host to allow outbound HTTPS connections from the server IP address Site Health shows.

***

### The requirement check stops the install

After you click **Install**, Kalium checks the server before anything is installed. Each message names what your server has and what the install needs.

| Message about | What it means | The fix |
| --- | --- | --- |
| **Memory** | The PHP memory limit is under 256 MB. A warning: you can click **Continue** | Ask your host to raise `memory_limit` to 256 MB |
| **Zip** | PHP's Zip extension is missing. The media archive can't be extracted | Ask your host to enable PHP's Zip extension |
| **Disk space** | The uploads folder hasn't enough free space for the starter site's media and plugins | Free up space, or ask your host for more |
| **Theme API** | Laborator's server doesn't answer | See [the list won't load](#the-starter-sites-list-is-empty-or-wont-load) above |
| **Time limit** | The PHP time limit is under 30 seconds. A warning: you can click **Continue** | Ask your host to raise `max_execution_time` |

* **Server limits warning** means you can install anyway. **Increase limits** stops so you can raise them first.
* **Error (the install could not continue)** means the install stops before it starts. Nothing has been written.

To run the same check without starting an install, use WP-CLI: `wp kalium starter-site check <id>`. See [Starter Sites](../wp-cli-api/starter-sites.md).

{% content-ref url="../getting-started/introduction/before-getting-started/server-requirements.md" %}
[server-requirements.md](../getting-started/introduction/before-getting-started/server-requirements.md)
{% endcontent-ref %}

***

### The install asks for FTP details

Your server can't write plugin files directly, so WordPress asks for FTP credentials before it installs the plugins.

Enter the details your host gave you. Closing the form stops the install. If you'd rather not enter them, ask your host to let WordPress write to its own folders.

***

### An error dialog appears during the install

A dialog titled **Error -** followed by the part's name stops the install at that part. Depending on the error, it offers:

* **Retry** runs the same part again. Use it after a timeout, or after you've raised a limit.
* **Continue** skips the part and carries on with the rest.
* **Abort** stops the install.

"The server is low on memory" means the content import ran out of memory partway. Raise the PHP memory limit, then click **Retry**.

A message that a downloaded file or a media file "could not be written" means the disk is full or the uploads folder isn't writable, even when the requirement check passed. Free up space, then click **Retry**.

***

### The install ends with Oops!

**Oops!** means the starter site was only partly installed. The finish screen lists the errors.

The parts that did install are recorded. The starter site's card shows **Installed**, the Installed card lists what was imported under **Imported:**, and its button becomes **Uninstall**.

**To finish the install:**

1. Fix the cause the errors name, usually a server limit.
2. Click **Uninstall** on the Installed card, and wait for **Uninstall complete**.
3. Install the starter site again.

{% hint style="warning" %}
**Don't install a different starter site to "finish" a partial one.** Only one starter site is installed at a time: installing another removes the current one first, then installs the new one.
{% endhint %}

The WP-CLI `install` command removes the installed starter site first too, then installs the one you name.

***

### Images are missing after the install

The media arrives as one archive with the **Content** part, and it's the slowest download of the install.

**Check first:** did the install end with **Hooray!** or **Oops!**? If it ended with errors about downloads or media, the media didn't arrive.

**The fix:** check the **Zip** and **Disk space** messages above, then uninstall and install the starter site again.

If images still fail, your server may be unable to reach Laborator's media server. Some hosts and some regions block it. Check **API server** in Site Health, and contact support with your **Server IP address**.

***

### The install worked but the site doesn't match the demo

**Check first:**

1. **Is the right page builder active?** Each starter site is built for Gutenberg, Elementor or WPBakery, and the demo won't look right without it. If the starter site comes in more than one, the install asked you to pick one.
2. **Did every plugin install?** The installer installs and activates the plugins the parts you checked need. A plugin missing afterwards means its task failed. **Bundled premium plugins can't download without an active license**, and that's usually what stops the task.
3. **Did you install every part?** Clearing a part under **Content**, such as **Site Options** or **Sliders**, leaves it out, along with the plugin it needs.

**The fix:** uninstall the starter site, then install it again with every part checked.

***

### The install says there's existing content

The **Existing content** dialog means your site already has its own posts, pages or menus at the IDs the starter site uses.

* **Install anyway** installs the starter site beside your content. Your content isn't moved or overwritten.
* **Cancel** stops before anything is written.

For a clean result, install into a fresh WordPress site.

***

### Uninstall left something behind

Uninstalling activates the starter site's plugins first, so their content can be removed too. If a plugin can't be activated, the uninstall still runs, and the finish screen lists what stays behind in that plugin, such as its sliders or forms.

**The fix:** install and activate that plugin from **Kalium** -> **Plugins**, then delete what's left in the plugin's own screen.

Other things to know:

* **Changes you made to the starter site's content are removed with it.** Copy anything you want to keep first.
* **The starter site's plugins stay installed.** With **Deactivate required plugins** checked, they're deactivated.
* **A child theme the starter site installed stays installed.** The uninstall switches back to the theme you used before.

***

### Giving the install the best chance

If you're about to install and want it to go smoothly:

* **Install into a fresh WordPress install** where possible. Starter sites are designed for that, and it avoids clashing with content you already have.
* **Ask your host to raise the memory limit** to 256 MB before you start, and make sure PHP's Zip extension is on.
* **Make sure your license is active**: the install and the bundled plugins depend on it.
* **Don't close the tab** while it runs.
* **Install on a staging site first** if you have one, especially on a live site with real content.

{% content-ref url="bad-hosting-environment.md" %}
[bad-hosting-environment.md](bad-hosting-environment.md)
{% endcontent-ref %}
