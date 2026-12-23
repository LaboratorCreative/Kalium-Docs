---
description: The panel beside the editor, and which settings each type shows.
---

# Settings

This page covers the settings panel beside the template part editor: how to open it, and which settings each type shows.

The panel controls how and where a template part appears on your site. Its settings depend on the part's type: Section, Header, Footer, Page, Popup or Snippet.

***

## Settings Panel

To open the Template Part settings, click the **Kalium icon** in the top-right corner while editing a Template Part.

This toggles the settings panel on the right side of the editor. The panel is named after the type, for example **Section Settings** or **Snippet Settings**.

<figure><img src="../../.gitbook/assets/template-parts-settings-panel.png" alt="The template part editor with the Kalium icon (1) marked and the Section Settings panel open, showing Type, Display Conditions, Placement and Container Settings"><figcaption><p>Section Settings</p></figcaption></figure>

***

### What's on the panel

**Type** comes first, and it decides everything below it. Change the Type and the panel rebuilds itself with the settings that apply.

| Type | Settings you'll see |
| --- | --- |
| **Section** | Display Conditions, Placement, Container Settings |
| **Header** | Display Conditions, Container Settings, Header Settings |
| **Footer** | Display Conditions, Container Settings, Footer Settings |
| **Page** | Display Conditions, Page Settings |
| **Popup** | Display Conditions, Popup Triggers, Display Frequency, Layout, Overlay, Closing, Animation, Responsive |
| **Snippet** | Snippet Type, Execution Scope, Execute Conditions, Placement, Snippet Settings |

Two settings are shared by everything, though they behave slightly differently:

**Display Conditions** decide **which pages** the part applies to. Every type has them, and **without at least one condition a part is never shown**, with two exceptions. On a Snippet they're called **Execute Conditions**, and an empty list there means *no restriction* rather than *never*. On a Section placed at **Size Guide**, it means the products no other [size guide](../../post-types/woocommerce/general-settings/size-guide.md) matches.

**Placement** decides **where on the page** something goes. Only **Sections** and **Snippets** have it. The other types already know where they belong.

{% content-ref url="type.md" %}
[type.md](type.md)
{% endcontent-ref %}

{% content-ref url="display-conditions.md" %}
[display-conditions.md](display-conditions.md)
{% endcontent-ref %}

{% content-ref url="placement.md" %}
[placement.md](placement.md)
{% endcontent-ref %}

{% content-ref url="container-settings.md" %}
[container-settings.md](container-settings.md)
{% endcontent-ref %}

***

{% hint style="info" %}
**A setting you expected isn't there?** Check the **Type** first, since most of the panel changes with it. A Header part has no Placement, and a Section has no Header Settings. Header Settings and Footer Settings also need **Wrap with Container** on in Container Settings.
{% endhint %}
