---
description: The premium plugins bundled with Kalium, and installing or updating them from one screen.
---

# Installing Bundled Plugins

This page covers the premium plugins that come with Kalium: which ones they are, how to install and update them, and how to switch to Slider Revolution 7. Kalium doesn't need any of them to run. Install only the plugins you use, since every extra plugin adds weight to your site.

{% hint style="info" %}
If you're installing a [starter site](importing-a-starter-site.md), you don't need to install plugins first. The install dialog installs and activates the plugins the starter site needs.
{% endhint %}

### The Bundled Plugins

**Kalium** -> **Plugins** lists four premium plugins, each with a **Premium** badge:

| Plugin | When you need it |
| --- | --- |
| **ACF Pro** | For the Portfolio extension, and for starter sites that use it |
| **WPB Page Builder** | To build pages with WPBakery Page Builder |
| **Slider Revolution** | To create sliders with Slider Revolution |
| **Layer Slider** | To create sliders with LayerSlider |

Each card shows the version Kalium offers, the plugin's author and a button for what you can do next: **Install**, **Activate**, **Update** or **Active**. Installing and updating these plugins needs an active license. See [License](../license/README.md).

Some starter sites need other plugins too, such as Elementor or WooCommerce. The starter site's install dialog installs them for you.

<figure><img src="../../.gitbook/assets/installing-required-plugins-bundled-plugins.png" alt="The Bundled Plugins screen with the ACF Pro, WPB Page Builder, Slider Revolution and Layer Slider cards, each with a Premium badge"><figcaption><p>Kalium -> Plugins</p></figcaption></figure>

### Installing and Updating a Plugin

{% tabs %}
{% tab title="Install" %}
1. Log in to your **WordPress Admin** dashboard.
2. Go to **Kalium** -> **Plugins**.
3. Click **Install** on the plugin's card.

The plugin is installed and activated. If a plugin is installed but not active, its button reads **Activate** instead.
{% endtab %}

{% tab title="Update" %}
1. Log in to your **WordPress Admin** dashboard.
2. Go to **Kalium** -> **Plugins**.
3. Find the card that shows **New version available** with the version number.
4. Click **Update**.

The plugin is updated and stays active.
{% endtab %}
{% endtabs %}

On a multisite network, only network administrators can install and update plugins.

{% hint style="info" %}
With your license active, you can also install a bundled plugin with WP-CLI by its slug, for example `wp plugin install advanced-custom-fields-pro --activate`. The slugs are `advanced-custom-fields-pro`, `js_composer`, `revslider` and `LayerSlider`.
{% endhint %}

### Switching to Slider Revolution 7

Kalium bundles Slider Revolution 6 by default. You can opt in to version 7:

1. Back up your site. Sliders made in version 6 may not display correctly in version 7.
2. Go to **Kalium** -> **Settings** -> **Integrations**.
3. Turn on **Slider Revolution 7**. The setting saves as soon as you switch it.
4. Go to **Kalium** -> **Plugins**.
5. Click **Update** on the **Slider Revolution** card.

{% hint style="warning" %}
Turning the switch off again doesn't downgrade the plugin. Once version 7 is installed, Kalium no longer offers version 6 as an update.
{% endhint %}

***

## Premium Bundled Plugins

When you buy Kalium, it comes with premium plugins like Slider Revolution, ACF Pro, WPBakery Page Builder and LayerSlider at no extra cost. We have paid for an extended license that lets us bundle these plugins with the theme.

Over time, the plugin authors have added extra features that we're not allowed to include in our theme. Some of these plugins might ask you to enter a license key for those additional features or for direct support. You don't need a separate license to use the core features included with Kalium.

You'll always have access to the latest versions of these plugins with your Kalium license, so you can use their main features without any extra charge. For the plugin authors' extra features or their direct support, you need to buy a separate license from them.
