---
description: >-
  Replace Kalium's branding in the admin with your own, for agencies handing a
  site to a client.
---

# White Label

**Kalium** -> **Settings** -> **White Label** replaces Kalium's branding throughout the WordPress admin with your own, and hides the dashboard pages and details that reveal which theme the site is built on.

This is built for agencies. If you build sites for clients and would rather the admin say your studio's name than Kalium's, this is the section for it.

{% hint style="info" %}
**This section only appears if your license includes the White Label feature.** If you can't see it in the settings navigation, that's why. See [Managing Licenses](../license/managing-licenses.md).
{% endhint %}

<figure><img src="../../.gitbook/assets/white-label-settings.png" alt="The White Label settings with the switch on, showing Agency Details, Theme Details and the Hide switches from Hide Extras to Hide White Label Settings"><figcaption><p>Kalium -> Settings -> White Label</p></figcaption></figure>

***

### White Label

The master switch. The settings below it appear once it's on, and apply only while it stays on.

***

### Agency Details

Replaces the word "Kalium" throughout the admin with your own name.

**Agency Name**\
What appears in place of "Kalium".

**Agency URL**\
Where your name links to, your own site.

**Agency Icon**\
The icon shown beside it. The recommended size is 64x64.

***

### Theme Details

How the theme itself is presented under **Appearance** -> **Themes**.

**Theme Name**\
The name shown on the theme card.

**Theme Description**\
The text underneath it.

**Theme Screenshot**\
The image on the card. Use one of the client's own site. The recommended size is 1200x900.

***

### Hide Extras

Conceals the theme's version and the other details that identify it. On the Kalium dashboard this hides:

* The plan name and version number in the dashboard's top bar
* The welcome panel on Home
* The update status, **System Status** and **Theme License** cards on Home
* The hosting card on Home
* The **Feature Request**, **Community**, **Documentation** and **Customer Support** cards on Home

The copyright line and links in the dashboard footer are hidden whenever White Label is on, with or without this switch.

***

### Hiding pages and sections

Seven more switches hide individual parts of the admin:

* **Hide Plugins Page**
* **Hide Starter Sites Page**
* **Hide Template Parts**, which also removes its section from Kalium -> Settings and its entry from the admin bar
* **Hide Site Health Section**, which removes the Kalium Theme section from **Tools** -> **Site Health** -> **Info**
* **Hide Changelog Page**
* **Hide Account Page**
* **Hide White Label Settings**

Hide the ones a client has no business seeing, and keep the ones they'll need.

***

### Two warnings worth reading first

{% hint style="warning" %}
**Before turning on "Hide White Label Settings"**\
It hides the White Label section from the settings navigation, **including from you**.

It isn't permanent. The section is still reachable by going straight to its address:

```
/wp-admin/admin.php?page=kalium&tab=settings&section=white-label
```

**Bookmark that before you enable it.** Everything else in White Label can be undone from the section itself, but only if you can reach it.
{% endhint %}

{% hint style="warning" %}
**Hiding the Plugins page removes the Kalium screen where bundled plugins are installed and updated.** Handle plugin updates before handing a site over, or leave that page visible.
{% endhint %}

***

### If a dashboard page is missing

Check the Hide switches here before assuming something broke. A missing **Plugins**, **Starter Sites**, **Changelog** or **Account** page, a missing Kalium Theme section in Site Health, or a missing System Status card on Home is far more often a White Label switch than a fault.

{% content-ref url="../dashboard.md" %}
[dashboard.md](../dashboard.md)
{% endcontent-ref %}
