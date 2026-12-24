---
description: >-
  Kalium -> Settings is where whole features are switched on and off, separate
  from the Customizer, which decides how they look.
---

# Theme Settings

This page explains what belongs in **Kalium** -> **Settings** rather than the Customizer, lists its sections, and covers the usual reasons a menu or screen goes missing.

**The Customizer**, **Appearance** -> **Customize**, decides how your site _looks_. Colors, fonts, header layout, the shop grid.

**Theme Settings**, **Kalium** -> **Settings**, decides which features _exist_. Whether Template Parts is available at all, whether the portfolio module is loaded, which custom post types get Kalium layouts.

<figure><img src="../../.gitbook/assets/theme-settings-sections.png" alt="Kalium Settings with its nine sections listed on the left, from Template Parts to White Label, and the Template Parts section open"><figcaption><p>Kalium -> Settings</p></figcaption></figure>

Settings on this screen save as soon as you change them. There is no Save button.

***

### The sections

| Section               | What it controls                                                                           |
| --------------------- | ------------------------------------------------------------------------------------------ |
| **Template Parts**    | Whether the Template Parts system is available, and how Snippets are stored and guarded    |
| **Custom Post Types** | Which post types from plugins or custom code get Kalium layouts, widget areas and features |
| **Portfolio**         | The portfolio module, and which post types use it                                          |
| **Shop**              | The [wishlist](../../post-types/woocommerce/general-settings/wishlist.md) and its page, [compare](../../post-types/woocommerce/general-settings/compare.md), [swatches](../../post-types/woocommerce/general-settings/swatches.md), [size guides](../../post-types/woocommerce/general-settings/size-guide.md), the [Buy Now](../../post-types/woocommerce/general-settings/buy-now.md) button and [product videos](../../post-types/woocommerce/general-settings/product-videos.md). Shown while WooCommerce is active |
| **Typography**        | Whether fonts load and how, the font editor defaults, and where fonts are stored           |
| **Performance**       | Which theme and WordPress scripts and styles load, and JPEG image quality                  |
| **Integrations**      | The Google Maps API key and the Slider Revolution 7 option                                 |
| **AI & MCP**          | Whether Kalium uses your AI provider, and what AI apps connected to the site may do        |
| **Version Control**   | Reinstalling any released version of Kalium                                                |
| **White Label**       | Replacing Kalium's branding with your own                                                  |

{% content-ref url="template-parts.md" %}
[template-parts.md](template-parts.md)
{% endcontent-ref %}

{% content-ref url="custom-post-types.md" %}
[custom-post-types.md](custom-post-types.md)
{% endcontent-ref %}

{% content-ref url="portfolio.md" %}
[portfolio.md](portfolio.md)
{% endcontent-ref %}

{% content-ref url="version-control.md" %}
[version-control.md](version-control.md)
{% endcontent-ref %}

{% content-ref url="white-label.md" %}
[white-label.md](white-label.md)
{% endcontent-ref %}

The **Typography** section is covered with the rest of the typography system, since its settings only make sense alongside it:

{% content-ref url="../../typography/typography-settings.md" %}
[typography-settings.md](../../typography/typography-settings.md)
{% endcontent-ref %}

**AI & MCP** shows on WordPress 7.2 or later. Its settings are covered with the AI Assistant:

{% content-ref url="../ai-assistant.md" %}
[ai-assistant.md](../ai-assistant.md)
{% endcontent-ref %}

To connect Claude, ChatGPT or Codex to your site with **MCP**, follow the steps here:

{% content-ref url="../connect-ai-apps.md" %}
[connect-ai-apps.md](../connect-ai-apps.md)
{% endcontent-ref %}

**Performance** and **Integrations** have their own pages under Other:

{% content-ref url="../../other/performance.md" %}
[performance.md](../../other/performance.md)
{% endcontent-ref %}

{% content-ref url="../../other/integrations.md" %}
[integrations.md](../../other/integrations.md)
{% endcontent-ref %}

**Shop** shows while WooCommerce is active. Its **Swatches** switch is covered with the store's swatches:

{% content-ref url="../../post-types/woocommerce/general-settings/swatches.md" %}
[swatches.md](../../post-types/woocommerce/general-settings/swatches.md)
{% endcontent-ref %}

***

### Why a menu or a screen might be missing

When part of the Kalium admin seems to be missing, the cause is usually a setting on this screen:

<details>

<summary>The Template Parts menu is gone.</summary>

**Template Parts Extension** is off, or **Hide Template Parts** is on under White Label.

</details>

<details>

<summary>The Portfolio options vanished from the Customizer.</summary>

**Portfolio Extension** is off, or the post type was removed from **Portfolio Post Types**.

</details>

<details>

<summary>A custom post type has no Customizer screens.</summary>

**Custom Post Types Extension** is off, or that post type's **Manage** switch is off.

</details>

<details>

<summary>Products show dropdowns, not swatches.</summary>

**Swatches** is off under Shop. A site updated from Kalium 4 starts with it off.

</details>

<details>

<summary>A dashboard page is missing: Plugins, Starter Sites, Changelog or Account.</summary>

Check the Hide switches under White Label.

</details>

<details>

<summary>The Kalium Theme section is missing from Site Health.</summary>

**Hide Site Health Section** is on under White Label.

</details>

<details>

<summary>The AI Assistant is missing from the Customizer.</summary>

**AI** or **AI Assistant** is off under AI & MCP, or the site runs a WordPress version older than 7.2.

</details>

<details>

<summary>None of my snippets run, but they're all published.</summary>

**Snippets Safe Mode** is on.

</details>

<details>

<summary>I can't find the White Label section.</summary>

Either your license doesn't include it, or **Hide White Label Settings** is on.

</details>

{% hint style="info" %}
Turning a feature off never deletes anything. Your template parts, portfolio items and settings all stay where they are, and come back when you switch the feature on again.
{% endhint %}
