---
description: Start from a finished design, install it in a few clicks, and remove it again when you want to.
---

# Installing a Starter Site

A starter site is a complete demo website: pages, posts, menus, media, widgets and theme settings, built with Gutenberg, Elementor or WPBakery. Install one and you edit a finished design instead of starting from an empty site. You can remove it again in one step.

Installing a starter site needs an active license. Without one, the install dialog shows **Active Subscription Required**. See [License](../license/README.md).

### Find a starter site

Go to **Kalium** -> **Starter Sites**. The toolbar narrows the list:

* **All**, **Gutenberg**, **Elementor** and **WPBakery** show the starter sites made with that page builder, each with its count.
* **Search by name or tag** matches a starter site's name, page builders and tags, and works together with the page builder buttons. **Clear search** empties it.
* The two grid buttons switch between 3 and 4 columns on a wide screen.

Each card has an **Install** button and a **Preview** button, which opens the demo in a new tab.

<figure><img src="../../.gitbook/assets/importing-a-starter-site-grid.png" alt="The Starter Sites screen with the All, Gutenberg, Elementor and WPBakery buttons and their counts, the search field, the columns buttons and the first starter site cards"><figcaption><p>Kalium -> Starter Sites</p></figcaption></figure>

### Install it

{% stepper %}
{% step %}
#### Pick a starter site

1. Click **Install** on the starter site's card.
2. If it comes in more than one page builder, pick one under **Select a Page Builder for {Name}**, then click **Next Step**.
{% endstep %}

{% step %}
#### Choose the content

1. In the **Install {Name}** dialog, check the parts you want under **Content**, for example **Content**, **Widgets**, **Site Options** and **Sliders**. The list depends on the starter site, and parts that are already installed show checked and grayed out.
2. Look over **Required Plugins**. These are installed and activated for you, and the list follows your selection. When nothing you picked needs a plugin, it reads **No plugins are required for this selection**.

<figure><img src="../../.gitbook/assets/importing-a-starter-site-install-dialog.png" alt="The Install Furniture dialog with the Required Plugins column on the left, the Content checkboxes on the right, and the Back and Install buttons"><figcaption><p>The install dialog</p></figcaption></figure>
{% endstep %}

{% step %}
#### Run the install

1. Click **Install**.
2. Answer any dialog that appears (see [Dialogs you may see](#dialogs-you-may-see)).
3. Keep the page open until the install finishes.
{% endstep %}

{% step %}
#### Open your site

When you see **Hooray!**, click **View your site now**.

{% hint style="warning" %}
Screenshot needed: install any starter site and wait for the finish screen. Show: the dialog with "Hooray!" and the "View your site now" button; crop out the Starter Sites grid behind it. Caption: "The install finished".
{% endhint %}
{% endstep %}
{% endstepper %}

Your site now looks like the demo. To put your own logo, colors and content in it, continue with [Your First Hour](../your-first-hour.md).

### Dialogs you may see

<details>

<summary>Server limits warning, or an error</summary>

After you click **Install**, Kalium checks the server before anything is installed:

| Check | Needs | If it falls short |
| --- | --- | --- |
| Memory | A PHP memory limit of 256 MB or more | Warning |
| Zip | PHP's Zip extension, which extracts the media archive | Error |
| Disk space | Enough free space in the uploads folder for the starter site's media, plus room for its plugins | Error |
| Theme API | Kalium's API server must answer | Error |
| Time limit | A PHP time limit of at least 30 seconds, or none | Warning |

Each message names what your server has and what the install needs.

* A warning opens **Server limits warning**. Click **Continue** to install anyway, or **Increase limits** to stop and read how to raise them.
* An error opens **Error (the install could not continue)**, and the install stops. Click **Learn more** to read the [Server Requirements](../server-requirements.md), or **Close**.

Your server may also ask for FTP credentials before plugins can be installed. Closing that form stops the install.

</details>

<details>

<summary>Existing content</summary>

A starter site keeps the IDs its posts, pages, terms and menu items have on the demo, so its menus, links and settings find them. If your site already has its own content at some of those IDs, Kalium asks first:

* **Install anyway** installs the starter site beside your content. Your content is never moved or overwritten. The parts of the starter site that can't take their own IDs get new ones, and its images, links, menus and settings still point at them.
* **Cancel** closes the dialog before anything is written.

What a fresh WordPress site leaves behind, such as **Hello World**, **Sample Page**, revisions and trashed posts, doesn't trigger the question. Kalium moves it aside and puts it back if you uninstall the starter site.

</details>

<details>

<summary>Confirm: Alternative Plugin Installation</summary>

Starter sites built with Elementor Pro install **PRO Elements** instead, a free plugin derived from Elementor Pro. Click **Proceed to Install** to continue, or **Abort** to stop.

</details>

### Install over another starter site

Only one starter site is installed at a time. When one is already installed, the **Content** list starts with **Remove current starter site**, checked and grayed out. Kalium removes the current starter site first, then installs the new one. If the removal fails, the install stops before anything new is installed, and you can retry.

### The installed card

An installed starter site gets a card under the **Starter Sites** heading, with its thumbnail, name, page builder and an **Imported:** line that lists the parts you installed. **View site** opens your home page in a new tab, and **Uninstall** opens the uninstall dialog. In the grid, the starter site's card shows an **Installed** badge, and its **Install** button becomes **Uninstall**.

{% hint style="warning" %}
Screenshot needed: Kalium -> Starter Sites with one starter site installed. Show: the installed card under the Starter Sites heading, with its thumbnail, the "Imported:" line and the "View site" and "Uninstall" buttons; crop out the grid below. Caption: "The installed starter site".
{% endhint %}

### Uninstall a starter site

Uninstalling removes everything the starter site added, including its media files, and returns the settings it changed to what they were before. Content the install moved aside is put back.

{% hint style="danger" %}
Any change you made to the starter site's content is removed with it. Copy anything you want to keep before you uninstall.
{% endhint %}

1. Go to **Kalium** -> **Starter Sites**.
2. Click **Uninstall** on the installed card, or on the starter site's card in the grid.
3. In the **Uninstall {Name}** dialog, clear **Deactivate required plugins** if you want the starter site's plugins to stay active.
4. Click **Uninstall**.
5. When you see **Uninstall complete**, close the dialog. The page reloads.

The dialog's **Content** column lists what will be removed. You can't pick parts here: the whole starter site goes. **Required Plugins** lists the plugins the starter site used, which are installed and activated first so their content can be removed too.

{% hint style="warning" %}
Screenshot needed: click Uninstall on an installed starter site. Show: the "Uninstall {Name}" dialog with the "Required Plugins" and "Content" columns and the "Deactivate required plugins" checkbox. Caption: "The uninstall dialog".
{% endhint %}

If the starter site installed a child theme, uninstalling switches back to the theme you used before, and the child theme stays installed. If a plugin the starter site needs can't be activated, the uninstall still runs, and the finish screen lists what stays behind in that plugin, for example its sliders or forms.

### If the install stops

When the install ends with **Oops!**, the finish screen lists the errors, and the starter site is partly installed. The parts that did install are recorded, so the starter site shows as installed and you can remove it with **Uninstall**.

Most failures come from the hosting environment. [Starter Site Import Problems](../../troubleshooting/starter-site-imports.md) has the common causes and fixes. To install starter sites from the command line, see [Starter Sites](../../wp-cli-api/starter-sites.md) under WP-CLI.
