---
description: Start from a finished design, install it in a few clicks, and remove it again when you want to.
---

# Installing a Starter Site

This page covers finding a starter site, installing it, and removing it again. A starter site is a complete demo website (pages, posts, menus, media, widgets and theme settings) built with Gutenberg, Elementor or WPBakery. Many starter sites come in more than one of them.

{% hint style="info" %}
Installing a starter site needs an active license. Without one, the install dialog shows **Active Subscription Required**. See [License](../license/README.md).
{% endhint %}

### Finding a Starter Site

Go to **Kalium** -> **Starter Sites**. The toolbar above the starter sites helps you narrow the list:

* **Page builder buttons:** **All**, **Gutenberg**, **Elementor** and **WPBakery**. Each button shows how many starter sites it has. Pick one to see only the starter sites made with that builder.
* **Search:** type in the **Search by name or tag** field. It matches the starter site's name, its page builders and its tags, and works together with the page builder buttons. If nothing matches, the page says so, and **Clear search** empties the field.
* **Columns:** two grid buttons beside the search switch between 3 and 4 columns. They show only when the screen is wide enough for 4, and your browser remembers the choice.

Each starter site card has an **Install** button and a **Preview** button. **Preview** opens the demo in a new tab.

<figure><img src="../../.gitbook/assets/importing-a-starter-site-grid.png" alt="The Starter Sites screen with the All, Gutenberg, Elementor and WPBakery buttons and their counts, the search field, the columns buttons and the first starter site cards"><figcaption><p>Kalium -> Starter Sites</p></figcaption></figure>

***

### Installing a Starter Site

{% stepper %}
{% step %}
#### Pick a starter site

1. Go to **Kalium** -> **Starter Sites**.
2. Find the starter site you want, and click **Install** on its card.
3. If the starter site comes in more than one page builder, pick a builder under **Select a Page Builder for {Name}**, then click **Next Step**.
{% endstep %}

{% step %}
#### Choose the content

1. In the **Install {Name}** dialog, check the parts you want under **Content**.
2. Review the **Required Plugins** column. These plugins are installed and activated for you.

<figure><img src="../../.gitbook/assets/importing-a-starter-site-install-dialog.png" alt="The Install Furniture dialog with the Required Plugins column on the left, the Content checkboxes on the right, and the Back and Install buttons"><figcaption><p>The install dialog</p></figcaption></figure>
{% endstep %}

{% step %}
#### Run the install

1. Click **Install**.
2. Answer any dialog that appears (see below). Keep the page open until the install finishes.
{% endstep %}

{% step %}
#### Open your site

When you see **Hooray!**, click **View your site now** to open your site.
{% endstep %}
{% endstepper %}

#### The install dialog

* **Content** lists the parts the starter site brings, for example **Content**, **Widgets**, **Site Options** and **Sliders**. The list depends on the starter site. Parts that are already installed show checked and grayed out.
* **Required Plugins** follows your selection. Clearing a part can drop the plugin it needs from the list. When nothing in your selection needs a plugin, the column says **No plugins are required for this selection**.
* **Back** returns to the page builder choice, for starter sites that come in more than one builder.

<details>

<summary>The requirement check</summary>

After you click **Install**, Kalium checks the server before anything is installed:

| Check | Needs | If it falls short |
| --- | --- | --- |
| Memory | A PHP memory limit of 256 MB or more | Warning |
| Zip | PHP's Zip extension, which extracts the media archive | Error |
| Disk space | Enough free space in the uploads folder for the starter site's media, plus room for its plugins | Error |
| Theme API | Laborator's server must answer | Error |
| Time limit | A PHP time limit of at least 30 seconds, or none | Warning |

Each message names what your server has and what the install needs.

* **Warnings** open **Server limits warning**. Click **Continue** to install anyway, or **Increase limits** to stop and read how to raise them.
* **Errors** open **Error (the install could not continue)**. The install stops. Click **Learn more** to read the [server requirements](../introduction/before-getting-started/server-requirements.md), or **Close**.

Your server may also ask for FTP credentials before plugins can be installed. Closing that form stops the install.

</details>

<details>

<summary>Existing content</summary>

A starter site keeps the IDs its posts, pages, terms and menu items have on the demo, so its menus, links and settings find them. If your site already has its own content at some of those IDs, Kalium asks before installing, in a dialog titled **Existing content**:

* **Install anyway** installs the starter site beside your content. Your content is never moved or overwritten. The parts of the starter site that can't take their own IDs get new ones, and the starter site's images, links, menus and settings still point at them.
* **Cancel** closes the dialog before anything is written.

Leftovers of a fresh WordPress site, such as **Hello World**, **Sample Page**, revisions and trashed posts, don't trigger this question. Kalium moves them aside and puts them back if you uninstall the starter site.

</details>

<details>

<summary>Alternative plugins</summary>

Starter sites built with Elementor Pro install **PRO Elements** instead, a free plugin derived from Elementor Pro. Kalium asks first with **Confirm: Alternative Plugin Installation**. Click **Proceed to Install** to continue, or **Abort** to stop.

</details>

<details>

<summary>Installing over another starter site</summary>

Only one starter site is installed at a time. If one is already installed, the install dialog's **Content** list starts with **Remove current starter site**, checked and grayed out. Kalium removes the current starter site first, then installs the new one. If the removal fails, the install stops before anything new is installed, and you can retry.

</details>

***

### The Installed Card

Once a starter site is installed, a card for it sits under the **Starter Sites** heading. It shows the starter site's thumbnail, its name and page builder, and an **Imported:** line listing the parts you installed. It has two buttons:

* **View site** opens your home page in a new tab.
* **Uninstall** opens the uninstall dialog.

In the grid, the starter site's card shows an **Installed** badge, and its **Install** button becomes **Uninstall**.

{% hint style="warning" %}
Screenshot needed: the Installed card under the Starter Sites heading, with View site and Uninstall.
{% endhint %}

***

### Uninstalling a Starter Site

Uninstalling removes everything the starter site added, including its media files, and returns the settings it changed to what they were before. Content the install moved aside is put back.

{% hint style="danger" %}
Any change you made to the starter site's content is removed with it. Copy anything you want to keep before you uninstall.
{% endhint %}

1. Go to **Kalium** -> **Starter Sites**.
2. Click **Uninstall** on the Installed card, or on the starter site's card in the grid.
3. Review the **Uninstall {Name}** dialog.
4. Clear **Deactivate required plugins** if you want to keep the starter site's plugins active afterward.
5. Click **Uninstall**.
6. When you see **Uninstall complete**, close the dialog. The page reloads.

The dialog has two columns:

* **Required Plugins** lists the plugins the starter site used. They're installed and activated first, so their content can be removed too.
* **Content** lists the parts that will be removed. You can't pick parts here: the whole starter site goes.

If the starter site installed a child theme, uninstalling switches back to the theme you used before. The child theme stays installed.

If a plugin the starter site needs can't be activated, the uninstall still runs. The finish screen then lists what stays behind in that plugin, for example its sliders or forms.

{% hint style="warning" %}
Screenshot needed: the Uninstall {Name} dialog, with Required Plugins, Content and the Deactivate required plugins checkbox.
{% endhint %}

***

### If the Install Stops

If the install ends with **Oops!**, the finish screen lists the errors, and the starter site is only partly installed. The parts that did install are recorded, so the starter site shows as installed and you can remove it with **Uninstall**.

Most failures come from the hosting environment. See [Starter Site Import Problems](../../troubleshooting/starter-site-imports.md) for the common causes and fixes.

You can also install and check starter sites from the command line. See [Starter Sites](../../wp-cli-api/starter-sites.md) in the WP-CLI API section.
