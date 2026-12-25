---
description: >-
  The Integrations settings in Kalium -> Settings: the Google Maps API Key and
  Slider Revolution 7, and the plugins Kalium works with.
---

# Integrations

The **Integrations** settings hold the two things Kalium needs from you to work with an outside service or plugin: a **Google Maps API Key**, and the choice of **Slider Revolution 7**. Other plugins need no setting.

1. Go to **Kalium** -> **Settings**.
2. Click **Integrations**.

Each setting saves as soon as you change it. They're saved apart from the Customizer's options, so an export doesn't carry them to another site.

<figure><img src="../.gitbook/assets/integrations-settings.png" alt="The Integrations settings with the Google Maps API Key field and the Slider Revolution 7 switch"><figcaption><p>Kalium -> Settings -> Integrations</p></figcaption></figure>

### Google Maps API Key

Google asks every site that shows one of its maps for an API key. Without one, a map shows as a gray box with a warning. Kalium uses the key for the **Map** element in [WPBakery](page-builders/wpbakery.md) and for Google Map fields in ACF.

1. Create a key by following [Google's guide to API keys](https://developers.google.com/maps/documentation/javascript/get-api-key), with the **Maps JavaScript API** enabled.
2. Paste it into **Google Maps API Key**.

In the Google Cloud console, restrict the key to your own domain. Anyone can read a key from a page's source, and Google bills the key's owner.

### Slider Revolution 7

Kalium bundles Slider Revolution 6. Turn on **Slider Revolution 7**, off by default, to have version 7 offered as an update in its place. Sliders made in version 6 may not display correctly afterwards, so back up the site first, and follow the steps in [Bundled Plugins](../getting-started/installation/bundled-plugins.md).

### Plugins that need no setting

These switch on when their plugin is active:

| Plugin | What Kalium adds |
| --- | --- |
| **WooCommerce** | The **WooCommerce** section of the Customizer, with the store's layouts, and the **Cart**, **My Account** and **Cart Totals** builder elements |
| **WPML**, **Polylang** or **TranslatePress** | The [Language Switcher](../translation/adding-a-language-switcher.md) element, and [translation of your builder text](../translation/translating-builder-text.md) |
| **Breadcrumb NavXT** | Optional. When it's active, it builds the trail the [Breadcrumb](breadcrumbs.md) element shows |
| **Yoast SEO** or **Rank Math** | The primary category you set in either one is the category a breadcrumb trail goes through |
| **Elementor** and **WPBakery** | Kalium's own widgets and elements |
| **ACF Pro** | The portfolio item fields in [Parameters and Options](parameters-and-options.md) |

Builder elements that need a plugin, such as **Cart** or **Language Switcher**, stay in the element list, grayed out, until it's active.
