---
description: The Kalium menu, screen by screen, and where to check your site's health.
---

# Dashboard

The Kalium dashboard holds your license details, quick links for editing your site, the theme's own settings and the help resources. This page walks through each screen, the **Kalium** menu in the admin bar, and where Kalium reports your server's health.

The top bar shows your current plan and the theme version. The Home screen tells you when an update is available and when something on your server needs attention, so you don't have to visit the Updates page to find out.

<figure><img src="../.gitbook/assets/dashboard-home.png" alt="The Kalium Home screen with the top bar, the Welcome to Kalium 5 panel, Quick Links, the update status card and the System Status card"><figcaption><p>Kalium -> Home</p></figcaption></figure>

***

### The screens

Everything Kalium adds to your admin lives under the **Kalium** menu. The top bar of the dashboard lists **Home**, **Starter Sites**, **Template Parts**, **Typography**, **Settings**, **Plugins** and **Changelog**.

{% tabs %}
{% tab title="Home" %}
The first screen of the dashboard. It holds:

* **The welcome panel**: an introduction to Kalium 5 with a link to each of three features, the **AI Assistant**, **Dynamic Layouts** (the layouts you build in the Customizer) and **Template Parts**. On a site updated from Kalium 4 it reads **Welcome to Kalium 5!** and links to what's new. **Dismiss** hides it for your user only, and no setting brings it back.
* **Quick Links**: direct links to the Customizer sections you'll use most, such as **Site Brand**, **Header**, **Footer**, **Style Tokens**, **Colors**, **Blog Options** and **Custom CSS**, plus the **Style Guide** (see [Style Guide](#style-guide) below). On WordPress 7.2 or later, **Design with AI** comes first and opens the [AI Assistant](ai-assistant.md), while **AI** and **AI Assistant** are on under **Settings** -> **AI & MCP**.
* **The update status**: **Kalium is up to date!**, or **New update available** with a link to the Updates page.
* **System Status**: a short health check of your server (see [System Status and Site Health](#system-status-and-site-health) below).
* **Theme License**: your plan, subscription term, expiration date, license key, owner and email.
* **Help links**: **Feature Request**, **Community**, **Documentation** and **Customer Support**.

This is also where you activate your license. If the **Kalium** menu has no sub-items yet, clicking it brings you here to enter your key.

{% content-ref url="installation/license-activation.md" %}
[license-activation.md](installation/license-activation.md)
{% endcontent-ref %}
{% endtab %}

{% tab title="Starter Sites" %}
Ready-made websites you can install in a few clicks: a complete design with pages, menus and demo content, which you then replace with your own. It's the fastest way to get a site that looks finished.

{% content-ref url="installation/importing-a-starter-site.md" %}
[importing-a-starter-site.md](installation/importing-a-starter-site.md)
{% endcontent-ref %}
{% endtab %}

{% tab title="Template Parts" %}
Reusable pieces of your site you build once and place anywhere: custom sections, replacement headers and footers, popups, and code snippets. This item opens the Template Parts list.

{% content-ref url="../template-parts/what-are-template-parts.md" %}
[what-are-template-parts.md](../template-parts/what-are-template-parts.md)
{% endcontent-ref %}
{% endtab %}

{% tab title="Typography" %}
The fonts on your site. Here you add fonts and choose how they load.

Font sizes, and which font the body text, headings, buttons and forms use, are set in **Appearance** -> **Customize** -> **Styling** -> **Typography**, from the fonts you add here.

{% content-ref url="../typography/fonts/" %}
[fonts](../typography/fonts/)
{% endcontent-ref %}

{% content-ref url="../styling/typography.md" %}
[typography.md](../styling/typography.md)
{% endcontent-ref %}
{% endtab %}

{% tab title="Settings" %}
Where whole features are switched on and off. **Settings decides whether a feature exists, the Customizer decides how it looks.**

Settings has nine sections:

| Section | What it holds |
| --- | --- |
| **Template Parts** | The **Template Parts Extension** switch, **Snippet Files** and **Snippets Safe Mode** |
| **Custom Post Types** | The **Custom Post Types Extension** switch, and a **Manage** switch for each custom post type on your site, named for it |
| **Portfolio** | The **Portfolio Extension** switch and **Portfolio Post Types** |
| **Typography** | The **Typography Extension** switch, how fonts load, and **Import Fonts** and **Export Fonts** |
| **Performance** | Which theme and WordPress scripts load, and **JPEG Image Quality** |
| **Integrations** | **Google Maps API Key** and **Slider Revolution 7** |
| **AI & MCP** | The **AI**, **AI Assistant**, **Default Effort** and **Site Brief** settings and the **Connect over MCP** steps, on WordPress 7.2 or later |
| **Version Control** | Reinstall any released version of Kalium |
| **White Label** | Rebrand the theme and hide parts of the dashboard |

{% content-ref url="theme-settings/" %}
[theme-settings](theme-settings/)
{% endcontent-ref %}

{% content-ref url="theme-settings/version-control.md" %}
[version-control.md](theme-settings/version-control.md)
{% endcontent-ref %}
{% endtab %}

{% tab title="Plugins" %}
Where you install and update the plugins Kalium works with, including four premium plugins bundled with your license: **ACF Pro**, **WPB Page Builder**, **Slider Revolution** and **Layer Slider**.

{% hint style="warning" %}
**Install and update the bundled plugins from here.** They aren't in the WordPress plugin directory, and their updates need an active license.
{% endhint %}

{% content-ref url="installation/installing-required-plugins.md" %}
[installing-required-plugins.md](installation/installing-required-plugins.md)
{% endcontent-ref %}
{% endtab %}

{% tab title="Changelog" %}
What changed in each release. Worth a look before updating, and again if something behaves differently afterward.
{% endtab %}
{% endtabs %}

***

### The Kalium menu in the admin bar

When you view your site while logged in, the site name menu in the admin bar holds a **Kalium** menu. It links to **Dashboard**, **Template Parts**, **Typography**, **Settings** and **Plugins**, so you can reach them straight from the page you're looking at.

The menu shows only on the front end, and only for users who can edit theme options. A screen hidden by White Label is also gone from this menu.

***

### Style Guide

The **Style Guide** quick link on **Home** opens a page that shows your site's styling in one place: colors, headings and body text, links, buttons, a sample form, spacing and the logo. Each part links to the Customizer section that edits it.

Only administrators can open it. Anyone else who loads the same address sees your site as usual.

{% content-ref url="../styling/style-guide.md" %}
[style-guide.md](../styling/style-guide.md)
{% endcontent-ref %}

***

### System Status and Site Health

**This is the first place to look when something isn't working.** Kalium reports your server's health in two places: the **System Status** card on **Kalium** -> **Home**, and a **Kalium Theme** section in WordPress's own Site Health screen.

#### The System Status card

The card lists anything that needs your attention, or **No issues detected** when everything passes. It checks for:

| Issue | What it means |
| --- | --- |
| **Theme version is outdated** | A newer version of Kalium is available |
| **Theme API server is inaccessible** | Your server can't reach Kalium's API server |
| **Memory limit is too low** | PHP has less than 128 MB of memory |
| **Error messages are shown to visitors** | `WP_DEBUG_DISPLAY` is enabled |
| **PHP version is too old** | WordPress reports that your PHP version no longer receives security updates |
| **Child theme templates are not used** | Your child theme has WooCommerce template copies that the store layouts print in place of |

Each issue links to where you can fix it or read more.

{% content-ref url="introduction/before-getting-started/server-requirements.md" %}
[server-requirements.md](introduction/before-getting-started/server-requirements.md)
{% endcontent-ref %}

#### Site Health

For the full picture, go to **Tools** -> **Site Health** -> **Info** and open the **Kalium Theme** section. It shows:

* **Previous versions**: the Kalium versions this site ran before the current one.
* **Subscription term**, **Subscription status** and **Subscription expiration**, or **License**: **Not activated** when no license is active.
* **Database upgrades**: each theme database upgrade and its result: the date it was applied, how many of its steps succeeded, or **Not run yet**.
* **Child theme templates not used**: listed only when your child theme has such templates.
* **API server**: **Reachable**, or **Not reachable** with the reason.
* **Server IP address**: the address your server's outgoing requests come from, which is the one a firewall would block.

The **Server** section on the same screen shows your PHP version and limits.

When you contact support, click **Copy site info to clipboard** and paste the result into your ticket. The copied report leaves out your server IP address.

{% hint style="info" %}
On a multisite network, only super admins can open Site Health.
{% endhint %}

***

### If a screen is missing

Two things hide Kalium's screens, and neither is a fault:

**Your license isn't active.** The **Kalium** menu shows no sub-items until the theme is registered. Click **Kalium** and enter your key.

**White Label is hiding it.** **Kalium** -> **Settings** -> **White Label** can hide the Plugins, Starter Sites, Template Parts, Changelog and Account screens, and the **Kalium Theme** section of Site Health. Its **Hide Extras** switch also removes the plan and version from the top bar, and the welcome panel, the update status, the System Status card, the license details and the help links from **Home**. Whoever built the site usually sets this up.

{% content-ref url="theme-settings/white-label.md" %}
[white-label.md](theme-settings/white-label.md)
{% endcontent-ref %}
