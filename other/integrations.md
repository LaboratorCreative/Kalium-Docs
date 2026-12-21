---
description: >-
  The Integrations settings in Kalium -> Settings: the Google Maps API Key and
  Slider Revolution 7, and the plugins Kalium works with.
---

# Integrations

This page covers the two settings on Kalium's Integrations screen, the **Google Maps API Key** and **Slider Revolution 7**, and the plugins Kalium works with that need no setting at all.

To open the screen:

1. Go to **Kalium** -> **Settings**.
2. Click **Integrations**.

Settings on this screen save as soon as you change them. There is no Save button.

<figure><img src="../.gitbook/assets/integrations-settings.png" alt="The Integrations settings with the Google Maps API Key field and the Slider Revolution 7 switch"><figcaption><p>Kalium -> Settings -> Integrations</p></figcaption></figure>

{% hint style="info" %}
These settings aren't theme options, so a Customizer export doesn't carry them to another site. Enter them again on each site.
{% endhint %}

***

### Google Maps API Key

Google requires every website that shows a Google Map to have its own API key. Without one, a map shows as a gray box with a warning across it instead of your location.

Kalium uses the key for the **Map** element in WPBakery and for Google Map fields in ACF.

#### Getting a key

1. Go to the [Google Maps Platform](https://developers.google.com/maps/documentation/javascript/get-api-key).
2. Create a project.
3. Enable the **Maps JavaScript API**.
4. Create an API key and copy it.
5. Paste it into **Google Maps API Key**.

{% hint style="warning" %}
**Restrict your key to your own domain** in the Google Cloud console. An unrestricted key can be used by anyone who views your page source, and Google bills the key's owner.

Google also requires billing details on the account, though normal traffic for a small site typically falls within its free monthly allowance.
{% endhint %}

<details>

<summary>If your map shows a gray box</summary>

Work down this list:

1. **Is a key entered here?** This is the usual answer.
2. **Is the Maps JavaScript API enabled** for that key's project? A key with the wrong API enabled fails the same way.
3. **Are the key's domain restrictions right?** A key restricted to `example.com` won't work on `staging.example.com`.
4. **Is billing set up** on the Google Cloud account? Google disables keys without it.

The exact reason is usually printed on the gray box itself, or in your browser's developer console.

</details>

{% content-ref url="page-builders/wpbakery.md" %}
[wpbakery.md](page-builders/wpbakery.md)
{% endcontent-ref %}

***

### Slider Revolution 7

**Off by default.** Turn it on to bundle Slider Revolution 7 in place of version 6. The new version is then offered as an update on the **Plugins** tab, and you install it from there.

{% hint style="danger" %}
Sliders made in version 6 may not display correctly after the upgrade. Back up your site before you update.
{% endhint %}

Turning the switch off again doesn't downgrade anything. An installed version 7 is newer than the bundled version 6, so no update is offered.

{% content-ref url="../getting-started/installation/installing-required-plugins.md" %}
[installing-required-plugins.md](../getting-started/installation/installing-required-plugins.md)
{% endcontent-ref %}

***

### Other integrations

Most integrations need no setting. They switch on when their plugin is active:

| Plugin | What Kalium adds |
| --- | --- |
| **WooCommerce** | The **WooCommerce** section of the Customizer, with the store's layouts, and the **Cart**, **My Account** and **Cart Totals** builder elements |
| **WPML**, **Polylang** or **TranslatePress** | The **Language Switcher** element, and translation of the text in your builder layouts |
| **Breadcrumb NavXT** | Optional. When it's active, it builds the trail the **Breadcrumb** element shows. Without it, Kalium builds the trail itself. |
| **Elementor** and **WPBakery** | Kalium's own widgets and elements |
| **ACF Pro** | The portfolio item fields in **Parameters and Options** |

Without its plugin, the **WooCommerce** section doesn't appear in the Customizer. Builder elements that need a plugin, such as **Cart** or **Language Switcher**, stay in the element list grayed out.

{% content-ref url="breadcrumbs.md" %}
[breadcrumbs.md](breadcrumbs.md)
{% endcontent-ref %}

{% content-ref url="../translation/adding-a-language-switcher.md" %}
[adding-a-language-switcher.md](../translation/adding-a-language-switcher.md)
{% endcontent-ref %}

{% content-ref url="parameters-and-options.md" %}
[parameters-and-options.md](parameters-and-options.md)
{% endcontent-ref %}

{% content-ref url="../troubleshooting/settings-not-applying.md" %}
[settings-not-applying.md](../troubleshooting/settings-not-applying.md)
{% endcontent-ref %}
