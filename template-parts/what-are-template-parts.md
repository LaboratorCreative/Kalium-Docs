---
description: >-
  Content and code you build once and show on the pages you choose: sections,
  headers, footers, pages, popups and snippets.
---

# What are Template Parts?

A template part is a piece of content or code you build once and show on the pages you choose. You build it like a page, in the block editor, Elementor or WPBakery, and its Display Conditions decide where it shows: on one page, on every product, to logged-in visitors only, or between two dates.

### The six types

| Type | What it does | Guide |
| --- | --- | --- |
| **Section** | Adds content at a location you choose, such as after the header | [Creating a Section](creating-template-parts/creating-a-section/README.md) |
| **Header** | Replaces the site header on the pages it matches | [Header and Footer Template Parts](creating-template-parts/header-and-footer-template-parts.md) |
| **Footer** | Replaces the site footer on the pages it matches | [Header and Footer Template Parts](creating-template-parts/header-and-footer-template-parts.md) |
| **Page** | Replaces a whole page, such as the 404 page | [Replace a Page](creating-template-parts/replace-a-page.md) |
| **Popup** | Opens over the page on load, scroll, click or exit intent | [Popups](creating-template-parts/popups.md) |
| **Snippet** | Runs your own PHP, CSS or JavaScript | [Code Snippets](creating-template-parts/code-snippets/README.md) |

A section or a popup adds to a page and leaves the rest of it alone. A header, footer or page takes the place of what Kalium would show there. If the header you set in the Customizer stops showing on some pages, a Header template part is probably matching them.

### Create a template part

1. Go to **Kalium** -> **Template Parts**.
2. Click **Add New**, next to the page title.
3. In the **Add New Template Part** dialog, click a type, for example **Section**.
4. Click **Create Section**. The button is named after the type you picked.
5. Enter a title, build the content and set the part's settings in the sidebar.
6. Click **Publish**.

<figure><img src="../.gitbook/assets/creating-template-parts-add-new-dialog.png" alt="The Add New Template Part dialog with its six type cards, the Section card (1) and the Create Section button (2) marked"><figcaption><p>Kalium -> Template Parts -> Add New</p></figcaption></figure>

Open the dialog from a type's tab, such as **Headers**, and that type is already selected. **New** -> **Template Part** in the admin bar skips the dialog and starts a **Section**.

The [AI Assistant](../getting-started/ai-assistant.md) can build template parts and snippets for you. A new part it makes is saved as a draft, which the list shows as **Disabled** until you enable it.

### The settings sidebar

Click the Kalium icon at the top right of the editor to open the part's settings. The sidebar is named after the type, for example **Section Settings**.

<figure><img src="../.gitbook/assets/template-parts-settings-panel.png" alt="The template part editor with the Kalium icon (1) marked and the Section Settings panel open, showing Type, Display Conditions, Placement and Container Settings"><figcaption><p>Section Settings</p></figcaption></figure>

**Type** comes first and decides which panels follow:

| Type | Panels |
| --- | --- |
| **Section** | Display Conditions, Placement, Container Settings |
| **Header** | Display Conditions, Container Settings, Header Settings |
| **Footer** | Display Conditions, Container Settings, Footer Settings |
| **Page** | Display Conditions, Page Settings |
| **Popup** | Display Conditions, Popup Triggers, Display Frequency, Layout, Overlay, Closing, Animation, Responsive |
| **Snippet** | Snippet Type, Execution Scope, Execute Conditions, Placement, Snippet Settings |

* **Display Conditions** decide which pages the part applies to. A part with no condition shows nowhere, so add one before you look for it on the site. [Display Conditions](../builder/display-conditions.md) lists every rule you can build.
* **Placement** decides where on the page a section prints or a snippet loads. [Placement](settings/placement.md) lists the locations.

You can change **Type** later and the content stays. **Snippet** is the exception: it holds one code block and no content, so switching a part to or from **Snippet** asks you to confirm and then empties it.

### The Template Parts list

<figure><img src="../.gitbook/assets/creating-template-parts-list.png" alt="Kalium -> Template Parts on the All tab, listing template parts with their type, conditions and shortcode"><figcaption><p>Kalium -> Template Parts</p></figcaption></figure>

The tabs filter the list by type. The **Conditions** column reads each part's Display Conditions in words, or *No display conditions set*. Sections and snippets also show their placement and the shortcode that prints them.

Point at a part for its actions:

* **Disable** stops the part from showing without deleting it. Its status reads **Disabled** until you click **Enable**.
* **Duplicate** makes a copy, which starts **Disabled**.

To switch several parts at once, select them and pick **Enable** or **Disable** from the bulk actions.

{% hint style="warning" %}
Screenshot needed: Kalium -> Template Parts, pointer on one row so its actions show, with a second row in the Disabled state. Show: the row actions with Disable and Duplicate, and the Disabled label on the other row. Crop out the admin menu. Caption: "A part's actions, and a disabled part".
{% endhint %}

### Kalium -> Settings -> Template Parts

<figure><img src="../.gitbook/assets/template-parts-settings.png" alt="The Template Parts settings with Template Parts Extension, Snippet Files with its folder path marked Writable, and Snippets Safe Mode"><figcaption><p>Kalium -> Settings -> Template Parts</p></figcaption></figure>

Three switches, each saved the moment you flip it. The two for snippets show while the first is on.

| Switch | Default | What it does |
| --- | --- | --- |
| **Template Parts Extension** | On | Turns the whole feature on or off |
| **Snippet Files** | On | Saves each snippet as a file in `wp-content/uploads/kalium-snippets/`, beside its copy in the database |
| **Snippets Safe Mode** | Off | Stops every snippet from running until you turn it off again |

With **Template Parts Extension** off:

* The **Kalium** -> **Template Parts** menu is gone.
* No template part shows and no snippet runs.
* Products lose their [size guide](../post-types/woocommerce/general-settings/size-guide.md).
* **Content Section** leaves the block editor, Elementor and WPBakery, and the builder's **Section** element is grayed out.

Nothing is deleted. Your template parts are back when you turn the switch on again. If the menu is missing while the switch is on, check **Hide Template Parts** in [White Label](../getting-started/theme-settings/white-label.md).

**Snippet Files** lets your server and your visitors' browsers cache snippets. The line under the switch says whether the folder is **Writable**. If it isn't, snippets run from the database and everything still works. A snippet's file stays while the snippet is disabled or in the trash, and is removed when you delete the snippet for good or change its **Type**. [Code Snippets](creating-template-parts/code-snippets/README.md) has the rest.

**Snippets Safe Mode** is for the day a snippet breaks the site: [When a Snippet Goes Wrong](creating-template-parts/code-snippets/troubleshooting-snippets.md).

The first template part most sites need is a section.

{% content-ref url="creating-template-parts/creating-a-section/README.md" %}
[README.md](creating-template-parts/creating-a-section/README.md)
{% endcontent-ref %}
