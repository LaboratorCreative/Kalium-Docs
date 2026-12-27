---
description: >-
  The Integrations settings in Kalium -> Settings: the Google Maps API Key, the
  OpenStreetMap Style URL and Slider Revolution 7, and the plugins Kalium works
  with.
---

# Integrations

The **Integrations** settings hold what Kalium needs from you to work with an outside service or plugin: a **Google Maps API Key**, an **OpenStreetMap Style URL** and the choice of **Slider Revolution 7**. Other plugins need no setting.

1. Go to **Kalium** -> **Settings**.
2. Click **Integrations**.

Each setting saves as soon as you change it. They're saved apart from the Customizer's options, so an export doesn't carry them to another site.

<figure><img src="../.gitbook/assets/integrations-settings.png" alt="The Integrations settings with the Google Maps API Key and OpenStreetMap Style URL fields and the Slider Revolution 7 switch"><figcaption><p>Kalium -> Settings -> Integrations</p></figcaption></figure>

### Google Maps API Key

Google asks every site that shows one of its maps for an API key. Without one, the **Map** element in [WPBakery](page-builders/wpbakery.md) and Google Map fields in ACF show a gray box with a warning. The [Map](page-builders/map.md) block works without a key too, with one pin and fewer options.

1. Create a key by following [Google's guide to API keys](https://developers.google.com/maps/documentation/javascript/get-api-key), with the **Maps JavaScript API** enabled.
2. Paste it into **Google Maps API Key**.
3. To search addresses with Google in the **Map** block, enable the **Geocoding API** for the key as well.

In the Google Cloud console, restrict the key to your own domain. Anyone can read a key from a page's source, and Google bills the key's owner.

### OpenStreetMap Style URL

Every OpenStreetMap map of the [Map](page-builders/map.md) block uses the free maps of [OpenFreeMap](https://openfreemap.org/), and needs no key. OpenFreeMap doesn't guarantee that it's always up. For a busy site, use a provider with a plan of its own, such as MapTiler or Stadia Maps, or your own server:

1. Copy the address of a MapLibre style from your provider. Your key is part of that address.
2. Paste it into **OpenStreetMap Style URL**.

All maps then use it. Leave the field empty to go back to OpenFreeMap. In your provider's account, restrict the key to your own domain, since anyone can read it from a page's source.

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
