---
description: Where you change how the site looks, and how its settings behave.
---

# Customizer

The Customizer is where you edit how Kalium looks and behaves: colors, typography, headers, footers, page layouts and more. You see each change in a live preview before it reaches your site.

You can publish Customizer changes immediately, save them as a draft, or schedule them, so you can prepare updates in advance and have them go live at the right time.

### How to Start Customizing

To access the Customizer, go to **Appearance** -> **Customize** from the WordPress Admin menu.

<figure><img src="../.gitbook/assets/customizer-start-screen.png" alt="The Customizer start screen with the General Options, Content and Other groups on the left and the site preview on the right"><figcaption><p>Appearance -> Customize</p></figcaption></figure>

Use the search function to go straight to a section or option.

Each control option is self-explanatory. For more about a setting, hover over the question mark icon <img src="../.gitbook/assets/Customizer Questionmark.jpg" alt="" data-size="line">  to read what it does.

The responsive controls at the bottom of the Customizer switch between device viewports, so you can preview changes within the site frame.

***

### Design with AI

On WordPress 7.2 or later, **AI Assistant** sits below the search box, under **Design with AI**. Describe a change in your own words, see it in the preview, and accept or discard it. It needs an AI provider and an active license.

{% content-ref url="ai-assistant.md" %}
[ai-assistant.md](ai-assistant.md)
{% endcontent-ref %}

***

### What's in the Customizer

Kalium's options sit in three groups:

**General Options**

* **General**: Brand, Social Icons, Image Placeholder, Media, Lightbox Settings, Custom JavaScript, Scroll to Top, Page Transitions and Maintenance Mode
* **Styling**: Style Tokens, Colors, Typography, Links, Buttons, Forms, Layout and Site Frame
* **Header** and **Footer**: the Global Header and Global Footer, and any custom headers and footers you add
* **Sidebars**

**Content**

* **Pages**, **Blog**, **Portfolio**, **WooCommerce** and **Search Page**, each with the layouts of its pages
* Any custom post type you manage under **Kalium** -> **Settings** -> **Custom Post Types**

**Other**

* **Manage Options**: export, import, transfer and reset your Customizer settings
* **Documentation**: opens this documentation in a new tab

{% content-ref url="../styling/style-tokens/README.md" %}
[README.md](../styling/style-tokens/README.md)
{% endcontent-ref %}

***

### Open a section from the preview

You don't have to find a section in the panel first. Rest the pointer on a part of the page in the preview, and an edit button appears over it, such as **Edit Global Header** or **Edit Product Page**. Click it to open the section that styles that part.

The buttons cover the header and footer, the menu panels (**Mobile Menu**, **Fullscreen Menu**, **Off-Canvas Side Menu** and **Off-Canvas Top Menu**), sidebars, and the layouts of pages, the blog, custom post types, the shop, the portfolio and the **Search Page**. Cards have one each too: hover a post, a product, a product category or a search result to open the card that builds it, such as **Edit Post Card** or **Edit Grid Product Card**. A portfolio item opens its **Card Options**.

The buttons hide while the Customizer controls are collapsed. They show only in the preview, never on your live site.

Opening a section never changes the page in the preview. Sections that have a page of their own, such as **Product Catalog**, **Cart Page** or **Maintenance Mode**, have a **Show Page in Preview** button in their title bar, the eye icon. Click it to see the section's page, and click it again to go back to the page you were on.

Most **Styling** sections (all but **Site Frame**) and **General** -> **Brand** also have a **Preview Style Guide** button in their title bar. It loads the Style Guide into the preview, so you can see your colors, type, buttons and forms on one page while you change them.

{% content-ref url="../styling/style-guide.md" %}
[style-guide.md](../styling/style-guide.md)
{% endcontent-ref %}

***

### Responsive Controls

Responsive controls have an icon representing different device screens.&#x20;

Click this icon to switch between viewports such as _Desktop_, _Tablet_, and _Mobile_. The values you enter apply to the selected viewport.&#x20;

Values are inherited from _Desktop_ -> _Tablet_ -> _Mobile_: a value you set for _Desktop_ also applies to _Mobile_ unless you set a different value for _Mobile_. A value set for _Mobile_ doesn't override the _Desktop_ or _Tablet_ settings.

{% content-ref url="../other/responsive-settings.md" %}
[responsive-settings.md](../other/responsive-settings.md)
{% endcontent-ref %}

***

### Nothing is saved until you publish

Everything you change is a preview until you click **Publish** at the top. Close the Customizer without publishing and your changes are discarded.

Some changes you accept in the AI Assistant are the exception: template parts, code snippets, fonts, **Kalium** -> **Settings**, a page's own settings, and adding or deleting a header, footer or similar entry are saved when you accept them. See [What Accept does](ai-assistant.md#what-accept-does).

The arrow beside **Publish** offers two more options:

**Save Draft**\
Keeps your changes without applying them to the live site. Come back later and publish when you're ready.

**Schedule**\
Publishes automatically at a date and time you choose, handy for a seasonal look that should go live at midnight.

***

### Why a setting might not be visible

Kalium hides settings that don't apply yet, which keeps the panels manageable but can be confusing when you're looking for one.

**A setting appears when the setting it depends on is set.** In a header's section, **Sticky Header** only opens its own settings once it's switched on. Inside them, **Progress with Scroll** only shows while **Effect** is **None**, and **Duration** only once you pick an effect or turn **Progress with Scroll** off. If you can't find something, check the settings directly above where you expect it.

**A whole section can be switched off.** The Portfolio and WooCommerce sections disappear entirely when their feature is inactive: Portfolio when **Portfolio Extension** is off under **Kalium** -> **Settings** -> **Portfolio**, WooCommerce when the plugin isn't active.

**Use the search box.** Typing a few letters of a setting's name is usually faster than clicking through the panels.

{% content-ref url="theme-settings/" %}
[theme-settings](theme-settings/)
{% endcontent-ref %}

***

### The Customizer vs. everything else

Kalium has several places that change how your site looks:

| Where | What it controls |
| --- | --- |
| **Appearance** -> **Customize** | How your whole site looks |
| **Kalium** -> **Settings** | Which features exist at all |
| **Kalium** -> **Typography** | Which fonts your site has and how they load. Sizes are set in **Styling** -> **Typography** |
| **Kalium sidebar** in the block editor | Settings for one single page, post or portfolio item |
| **Kalium** -> **Template Parts** | Custom sections, headers, footers and popups |

{% hint style="info" %}
**A Customizer setting stopped working on one page?** Check that page's **Kalium** sidebar in the block editor. A per-page setting beats the site-wide one.

**On several pages?** A Template Part is probably replacing that part of the site.
{% endhint %}

{% content-ref url="../other/kalium-sidebar.md" %}
[kalium-sidebar.md](../other/kalium-sidebar.md)
{% endcontent-ref %}

{% content-ref url="../styling/typography.md" %}
[typography.md](../styling/typography.md)
{% endcontent-ref %}

{% content-ref url="../troubleshooting/settings-not-applying.md" %}
[settings-not-applying.md](../troubleshooting/settings-not-applying.md)
{% endcontent-ref %}

***

### Backing up and moving your settings

**Appearance** -> **Customize** -> **Manage Options** exports every Customizer setting to a file, and imports one back.

Use it before making big changes, and when moving a site: **theme settings are stored per site and don't travel with a copy of your files.**

{% hint style="warning" %}
**The export holds Customizer settings only.** The values under **Kalium** -> **Settings**, such as Performance, Integrations and White Label, aren't in it, so set them again on the new site. Move your fonts with **Export Fonts** and **Import Fonts** under **Kalium** -> **Settings** -> **Typography**.
{% endhint %}

{% content-ref url="../troubleshooting/manage-options-in-customizer.md" %}
[manage-options-in-customizer.md](../troubleshooting/manage-options-in-customizer.md)
{% endcontent-ref %}

***

### If a change doesn't show on the live site

If it looks right in the Customizer preview but not on your actual site, it's almost always caching:

1. Clear your caching plugin, your host's cache, and any CDN
2. Check that CSS/JavaScript optimization isn't serving an older combined file
3. Load the page in a private browsing window

The preview bypasses caching. Your visitors don't.
