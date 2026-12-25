---
description: What each screen of the Kalium dashboard is for, and where Kalium reports your site's health.
---

# Dashboard

**Kalium** -> **Dashboard** is the theme's home in your WordPress admin. It tells you when an update waits or your server needs attention, and its top bar leads to every other Kalium screen.

<figure><img src="../.gitbook/assets/dashboard-home.png" alt="The Kalium Home screen with the top bar, the Welcome to Kalium 5 panel, Quick Links, the update status card and the System Status card"><figcaption><p>Kalium -> Dashboard, on its Home tab</p></figcaption></figure>

### The top bar

| Item | What it opens |
| --- | --- |
| **Home** | The first tab, described below |
| **Starter Sites** | Ready-made sites with pages, menus and demo content. See [Installing a Starter Site](installation/importing-a-starter-site.md) |
| **Template Parts** | Your sections, replacement headers and footers, popups and code snippets. See [What are Template Parts?](../template-parts/what-are-template-parts.md) |
| **Typography** | The fonts your site has and how they load. See [Fonts](../typography/fonts/README.md). Sizes, and the font each kind of text uses, are set in the Customizer under [Typography](../styling/typography.md) |
| **Settings** | The switches for whole features, and the theme's own tools. See [Theme Settings](theme-settings/README.md) |
| **Plugins** | The plugins Kalium works with. Four premium ones come with your license: **ACF Pro**, **WPB Page Builder**, **Slider Revolution** and **Layer Slider**. Install and update those here, since they aren't in the WordPress plugin directory. See [Bundled Plugins](installation/bundled-plugins.md) |
| **Changelog** | What's new in the version you run, then the changes of every release |

The bar also shows your plan and the theme's version. The plan opens **Kalium** -> **Account**, where you manage this site's [license](license/README.md). The version opens **Changelog**, or the Updates page when a newer version waits. **Changelog** has no entry in the admin menu, so these two are the way in.

Until the license is activated, the **Kalium** menu has no sub-items and opens the activation screen. See [Install and Activate Kalium](installation/README.md).

### Home

* The welcome panel introduces the [AI Assistant](ai-assistant.md), **Dynamic Layouts** (the layouts you build in the Customizer with [the builder](../builder/README.md)) and **Template Parts**. **Dismiss** hides it for your user, and no setting brings it back.
* **Quick Links** open the Customizer sections you'll use most, such as **Site Brand**, **Header**, **Colors** and **Custom CSS**, and the [Style Guide](../styling/style-guide.md). **Design with AI** comes first while the AI Assistant is on.
* The update card reads **Kalium is up to date!** or **New update available**. See [Updating Kalium](installation/updating-kalium.md).
* **System Status** lists what needs attention on your server.
* **Theme License** shows your plan, subscription term and expiration, license key, owner and email.
* **Kalium + Hosting** links to Laborator's hosting plans.
* Four cards lead to help: **Feature Request**, **Community**, **Documentation** and **Customer Support**.

### The Kalium menu in the admin bar

While you view your site logged in, the site name menu in the admin bar has a **Kalium** menu with **Dashboard**, **Template Parts**, **Typography**, **Settings** and **Plugins**. It shows on the front end only, to users who can edit theme options.

{% hint style="warning" %}
Screenshot needed: open any page of the site while logged in as an administrator and hover the site name in the admin bar, then Kalium. Show: the admin bar with the Kalium menu open on its five links; crop out the page below the first few hundred pixels. Caption: "The Kalium menu in the admin bar".
{% endhint %}

### System Status and Site Health

When something isn't working, look here first.

#### The System Status card

The card on **Home** reads **No issues detected**, or lists what it found. Each issue links to where you fix it or read more.

| Issue | What it means |
| --- | --- |
| **Theme version is outdated** | A newer version of Kalium is available |
| **Theme API server is inaccessible** | Your server can't reach Kalium's API server, which bundled plugins and starter sites download from |
| **Memory limit is too low** | PHP has less than 128 MB of memory |
| **Error messages are shown to visitors** | `WP_DEBUG_DISPLAY` is enabled |
| **PHP version is too old** | WordPress reports that your PHP version no longer receives security updates |
| **Child theme templates are not used** | Your child theme has WooCommerce template copies that the store layouts print in place of |

For the memory limit and the PHP version, see [Server Requirements](server-requirements.md).

{% hint style="warning" %}
Screenshot needed: Kalium -> Dashboard on a site with a PHP memory limit under 128 MB (or any one issue). Show: the System Status card with its issue and the link beside it; crop out the rest of Home. Caption: "System Status with an issue".
{% endhint %}

#### Site Health

Go to **Tools** -> **Site Health** -> **Info** and open **Kalium Theme** for the detail:

| Row | What it shows |
| --- | --- |
| **Previous versions** | The Kalium versions this site ran before |
| **Subscription term**, **Subscription status**, **Subscription expiration** | Your license, or **License**: **Not activated** |
| **Database upgrades** | Each theme database upgrade with the date it ran and how many of its steps succeeded, or **Not run yet** |
| **Features turned off** | **Portfolio**, **Template Parts** or both. Listed only when one is switched off in **Kalium** -> **Settings** |
| **Child theme templates not used** | Listed only when your child theme has such templates |
| **API server** | **Reachable**, or **Not reachable** with the reason |
| **Server IP address** | The address your server's outgoing requests come from, the one a firewall would block |

The **Server** section of the same screen has your PHP version and limits.

When you contact support, click **Copy site info to clipboard** and paste the result into your ticket. The copy leaves out your server IP address. On a multisite network, only super admins can open Site Health.

{% hint style="warning" %}
Screenshot needed: Tools -> Site Health -> Info with the Kalium Theme section expanded. Show: the section's rows and the Copy site info to clipboard button above them; crop out the other sections. Caption: "Tools -> Site Health -> Info -> Kalium Theme".
{% endhint %}

A screen or card missing from the dashboard is usually hidden by [White Label](theme-settings/white-label.md), which agencies use to rebrand the admin.
