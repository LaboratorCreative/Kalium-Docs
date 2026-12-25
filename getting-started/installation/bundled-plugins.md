---
description: The four premium plugins that come with Kalium, and how to install and update them from one screen.
---

# Bundled Plugins

Kalium comes with four premium plugins at no extra cost. It needs none of them to run, so install only the ones you'll use. A [starter site](importing-a-starter-site.md) installs the plugins it needs by itself.

### The four plugins

Go to **Kalium** -> **Plugins**. Each plugin has a **Premium** badge:

| Plugin | When you need it |
| --- | --- |
| **ACF Pro** | For the Portfolio extension, and for starter sites that use it |
| **WPB Page Builder** | To build pages with WPBakery Page Builder |
| **Slider Revolution** | To create sliders with Slider Revolution |
| **Layer Slider** | To create sliders with LayerSlider |

A card shows the version Kalium offers, the plugin's author and one button: **Install**, **Activate**, **Update** or **Active**. Installing and updating need an active license. See [License](../license/README.md).

<figure><img src="../../.gitbook/assets/installing-required-plugins-bundled-plugins.png" alt="The Bundled Plugins screen with the ACF Pro, WPB Page Builder, Slider Revolution and Layer Slider cards, each with a Premium badge"><figcaption><p>Kalium -> Plugins</p></figcaption></figure>

### Install or update a plugin

1. Go to **Kalium** -> **Plugins**.
2. Click **Install** on the plugin's card. The plugin is installed and activated.

A plugin that's installed but not active shows **Activate** instead. When Kalium has a newer version, the card reads **New version available** with the version number, and the button reads **Update**. An updated plugin stays active.

{% hint style="warning" %}
Screenshot needed: Kalium -> Plugins on a site where a bundled plugin is installed in an older version than Kalium offers. Show: that plugin's card with "New version available", the version number and the "Update" button; crop out the other cards. Caption: "A bundled plugin with an update".
{% endhint %}

On a multisite network, only network administrators can install and update plugins.

With WP-CLI, install a bundled plugin by its slug while your license is active, for example `wp plugin install advanced-custom-fields-pro --activate`. The slugs are `advanced-custom-fields-pro`, `js_composer`, `revslider` and `LayerSlider`.

### Switch to Slider Revolution 7

Kalium bundles Slider Revolution 6. To move to version 7:

1. Back up your site. Sliders made in version 6 may not display correctly in version 7.
2. Go to **Kalium** -> **Settings** -> **Integrations**.
3. Turn on **Slider Revolution 7**. The setting saves as soon as you switch it.
4. Go to **Kalium** -> **Plugins** and click **Update** on the **Slider Revolution** card.

{% hint style="warning" %}
Turning the switch off again doesn't downgrade the plugin. Once version 7 is installed, Kalium no longer offers version 6 as an update.
{% endhint %}

### What the bundled license covers

Your Kalium license gives you each plugin's core features and its latest version. A plugin may still ask for a license key of its own: that key is for the extras its author added later and for the author's direct support, which you buy from them. You don't need it for the core features.
