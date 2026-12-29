---
description: Find a setting in the Customizer, preview a change, and publish it when it looks right.
---

# Customizer

The Customizer is where you set how the site looks: colors, type, the header and footer, and the layout of every kind of page. Each change shows in a live preview first, so try things freely. Go to **Appearance** -> **Customize**.

<figure><img src="../.gitbook/assets/customizer-start-screen.png" alt="The Customizer start screen with the General Options, Content and Other groups on the left and the site preview on the right"><figcaption><p>Appearance -> Customize</p></figcaption></figure>

### Find a setting

Type a few letters of a section's or a setting's name in the search box. To browse, Kalium's sections sit in three groups:

| Group | Sections |
| --- | --- |
| **General Options** | **General** (Brand, Social Icons, Image Placeholder, Media, Lightbox, Custom JavaScript, Scroll to Top, Page Transitions, Maintenance Mode), **Styling** (Style Tokens, Colors, Typography, Links, Buttons, Forms, Layout, Site Frame, Dark Mode), **Header**, **Footer** and **Sidebars** |
| **Content** | **Pages**, **Blog**, **Portfolio**, **WooCommerce**, **Search Page**, and each custom post type you manage in **Kalium** -> **Settings** -> **Custom Post Types** |
| **Other** | **Manage Options** and **Documentation** |

A setting with a question mark <img src="../.gitbook/assets/Customizer Questionmark.jpg" alt="" data-size="line"> explains itself when you hover the icon.

**AI Assistant**, under **Design with AI** below the search box, changes settings from a request in your own words. See [AI Assistant](ai-assistant.md).

### Open a section from the preview

Rest the pointer on a part of the page in the preview and an edit button appears over it, such as **Edit Global Header** or **Edit Product Page**. Click it to open the section that styles that part.

The header, the footer, the menu panels, sidebars and page layouts have one. So do cards: hover a post, a product, a product category or a search result for a button such as **Edit Post Card**. The portfolio has three: **Edit Portfolio Page** over the listing, **Edit Project Page** over a project, and **Edit Card Options** over an item. The buttons hide while the Customizer's controls are collapsed, and never show on the live site.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize with the pointer resting on the header in the preview. Show: the preview's header with the Edit Global Header button over it, and enough of the left panel to place it; crop out the lower half of the page. Caption: "An edit button over the header".
{% endhint %}

Opening a section doesn't change the page in the preview. Two buttons in a section's title bar do:

* **Show Page in Preview** (the eye icon) loads the section's own page, in sections that have one, such as **Product Catalog**, **Cart Page** or **Maintenance Mode**. Click it again to go back.
* **Preview Style Guide** loads the [Style Guide](../styling/style-guide.md), so your colors, type, buttons and forms are on one page while you change them. It's in **General** -> **Brand** and in every **Styling** section but **Site Frame** and **Dark Mode**.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> Styling -> Colors. Show: the section's title bar with the Preview Style Guide button, close enough to read its icon; crop out the controls below. Caption: "Preview Style Guide in a section's title bar".
{% endhint %}

### Preview, then publish

What you change stays a preview until you click **Publish**. Close the Customizer without publishing and the changes are gone. The arrow beside **Publish** has two more choices: **Save Draft** keeps the changes for later without applying them, and **Schedule** publishes them at a date and time you pick.

Two kinds of change don't wait for **Publish**:

* Adding, duplicating, renaming, deleting and reordering headers, footers and views save at once. Reordering changes which one your site shows right away. See [Views](../builder/views.md) and [Custom Headers](../general/header/custom-headers.md).
* Some changes you accept in the AI Assistant, such as a menu, a font or a code snippet. See [Reviewing Changes](ai-reviewing-changes.md).

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize with one unpublished change, and the arrow beside Publish clicked. Show: the top of the panel with Publish and its open choices, Publish, Save Draft and Schedule; crop out everything below. Caption: "Publish, Save Draft and Schedule".
{% endhint %}

### Values per device

A setting with a device icon takes a value for desktop, tablet and mobile. A device you leave empty uses the larger device's value. See [Responsive Settings](../other/responsive-settings.md).

The device buttons at the bottom of the panel resize the preview.

### Why a setting might not be visible

Kalium hides settings that don't apply yet.

* A setting appears once the one it depends on is set. In a header's section, **Sticky Header** opens its settings when you turn it on. Inside them, **Progress with Scroll** shows while **Effect** is **None**. When you can't find a setting, look at the ones directly above where you expect it.
* A whole section can be off. **Portfolio** needs **Portfolio Extension** on under **Kalium** -> **Settings** -> **Portfolio**, and **WooCommerce** needs the plugin active.

### What the Customizer doesn't hold

| Where | What it sets |
| --- | --- |
| **Kalium** -> **Settings** | Which features are on. See [Theme Settings](theme-settings/README.md) |
| **Kalium** -> **Typography** | Which fonts the site has and how they load. See [Fonts](../typography/fonts/README.md) |
| **Kalium** -> **Template Parts** | Sections, replacement headers and footers, popups and code snippets. See [What are Template Parts?](../template-parts/what-are-template-parts.md) |
| The **Kalium** sidebar in the block editor | The settings of one page, post or portfolio item, which win over the Customizer's on that page. See [Kalium Sidebar](../other/kalium-sidebar.md) |

When a change looks right in the preview and wrong on the site, a cache is almost always serving the old page. See [Where to Start](../troubleshooting/README.md).

### Back up and move your settings

**Manage Options** exports every Customizer setting to a file, imports one, and resets them. See [Manage Options](manage-options.md).

Headers, footers and page layouts are built in the Customizer from rows and elements. That's next:

{% content-ref url="../builder/README.md" %}
[README.md](../builder/README.md)
{% endcontent-ref %}
