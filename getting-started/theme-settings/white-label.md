---
description: Put your agency's name on the WordPress admin in place of Kalium's, and hide the dashboard pages a client doesn't need.
---

# White Label

White Label replaces Kalium's name in the WordPress admin with your agency's, and hides the dashboard pages and details that show which theme a site runs. The section shows under **Kalium** -> **Settings** only when your [license](../license/README.md) includes White Label.

<figure><img src="../../.gitbook/assets/white-label-settings.png" alt="The White Label settings with the switch on, showing Agency Details, Theme Details and the Hide switches from Hide Extras to Hide White Label Settings"><figcaption><p>Kalium -> Settings -> White Label</p></figcaption></figure>

### Turn it on

1. Go to **Kalium** -> **Settings** -> **White Label**.
2. Turn on **White Label**. The settings below it appear, and they apply only while the switch stays on.

{% hint style="warning" %}
Two switches can lock you out of something you need:

* **Hide White Label Settings** hides this section from you too. Bookmark its address first: `/wp-admin/admin.php?page=kalium&tab=settings&section=white-label`. The section still opens there.
* **Hide Plugins Page** removes the screen where the [bundled plugins](../installation/bundled-plugins.md) are installed and updated. Update them before you hand the site over, or leave the page visible.
{% endhint %}

### Agency Details

Your name takes the place of "Kalium" throughout the admin.

* **Agency Name**
* **Agency URL**: where the name links to.
* **Agency Icon**: shown beside the name. 64x64 is recommended.

### Theme Details

How the theme reads under **Appearance** -> **Themes**.

* **Theme Name**
* **Theme Description**
* **Theme Screenshot**: the image on the theme's card, 1200x900 recommended. A capture of the client's own site works well.

{% hint style="warning" %}
Screenshot needed: Appearance -> Themes on a site with White Label on and Theme Name, Theme Description and Theme Screenshot filled in. Show: the active theme's card with the agency's name and image; crop out the other themes. Caption: "The theme card with White Label on".
{% endhint %}

### Hide Extras

Hides what identifies the theme on the dashboard:

* The plan and the version number in the top bar
* On **Home**: the welcome panel, the update card, **System Status**, **Theme License**, the hosting card and the four help cards

The copyright line and links in the dashboard's footer are hidden whenever **White Label** is on, with or without this switch.

### Hide pages and sections

| Switch | What it hides |
| --- | --- |
| **Hide Plugins Page** | **Kalium** -> **Plugins** |
| **Hide Starter Sites Page** | **Kalium** -> **Starter Sites** |
| **Hide Template Parts** | **Template Parts** in the Kalium menu and the admin bar, and its section in **Kalium** -> **Settings** |
| **Hide Site Health Section** | **Kalium Theme** in **Tools** -> **Site Health** -> **Info** |
| **Hide Changelog Page** | **Changelog** |
| **Hide Account Page** | **Kalium** -> **Account** |
| **Hide White Label Settings** | This section |
