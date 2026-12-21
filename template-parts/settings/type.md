---
description: The six types, how a new template part gets one, and why this setting decides all the others.
---

# Type

This page covers the six template part types, how you choose one when you create a part, and what changes when you switch it later.

At the top of the settings panel, you'll see the **Type** dropdown. It defines the kind of Template Part you're working on and decides which other settings appear below it.

* **Section**: content placed at a theme location, or anywhere with a shortcode.
* **Header**: replaces the site header wherever its conditions match.
* **Footer**: replaces the site footer wherever its conditions match.
* **Page**: replaces the whole page wherever its conditions match, for example the 404 page, the search page or an archive.
* **Popup**: opens over the page on load, scroll, click, exit intent and more.
* **Snippet**: runs your own PHP, JavaScript or CSS on the site instead of showing content.

<figure><img src="../../.gitbook/assets/type-dropdown.png" alt="The Type dropdown at the top of the settings panel with its help line"><figcaption><p>Section Settings -> Type</p></figcaption></figure>

***

### Choosing the type for a new part

1. Go to **Kalium** -> **Template Parts**.
2. Click **Add New**.
3. In the **Add New Template Part** dialog, click the type you want.
4. Click **Create {Type}**, for example **Create Section**.

<figure><img src="../../.gitbook/assets/type-add-new-dialog.png" alt="The Add New Template Part dialog with its six type cards, the Section card (1) and the Create Section button (2) marked"><figcaption><p>Kalium -> Template Parts -> Add New</p></figcaption></figure>

The editor opens with that type already set. If you click **Add New** while one of the tabs at the top of the screen is open, for example **Footers**, the dialog starts with that type selected. As the dialog says, you can change the type later in the editor.

***

### Adding to a page, or replacing part of it

Some types add to a page and others replace part of it.

**Sections and Popups add to a page.** The page renders as normal and your content is placed into it: a banner after the header, a notice above the checkout button, a popup over the top.

**Headers, Footers and Pages replace.** Where one of these applies, it takes the place of what was there. A Header template part replaces the **Global Header** and any header you added in **Appearance** -> **Customize** -> **Header** on the pages it matches. A Footer template part does the same for footers.

**Snippets do neither.** They run code rather than showing content.

{% content-ref url="../../builder/views.md" %}
[views.md](../../builder/views.md)
{% endcontent-ref %}

***

### What changes when you switch Type

| Type | Settings that appear |
| --- | --- |
| **Section** | Display Conditions, Placement, Container Settings |
| **Header** | Display Conditions, Container Settings, Header Settings |
| **Footer** | Display Conditions, Container Settings, Footer Settings |
| **Page** | Display Conditions, Page Settings |
| **Popup** | Display Conditions, Popup Triggers, Display Frequency, Layout, Overlay, Closing, Animation, Responsive |
| **Snippet** | Snippet Type, Execution Scope, Execute Conditions, Placement, Snippet Settings |

**Header Settings** and **Footer Settings** depend on **Wrap with Container** being on in Container Settings, because the wrapper is what carries them.

**Placement** (the setting that says where on the page something goes) only exists for **Sections** and **Snippets**. The other types already know where they belong: a Header goes where the header goes.

When the Type is **Page**, a notice under the dropdown reminds you to set conditions carefully, so the part doesn't replace pages you didn't mean it to.

***

### Changing the Type later

You can change the Type at any time, and the settings below update immediately. Your content is kept.

{% hint style="danger" %}
The one exception is **Snippet**. Because a Snippet holds a single locked code block rather than normal content, switching a part to or from Snippet asks you to confirm first. The content is replaced, not converted: switching to Snippet deletes the current content, and switching away deletes the snippet's code.
{% endhint %}

{% hint style="warning" %}
Changing Type can make a part stop appearing. A part that worked as a Section may show nothing as a Page until you set a condition that matches a real page. If something disappears after a Type change, the conditions are the first place to look.
{% endhint %}

***

### Where each type is covered

{% content-ref url="../creating-template-parts/creating-a-section/" %}
[creating-a-section](../creating-template-parts/creating-a-section/)
{% endcontent-ref %}

{% content-ref url="../creating-template-parts/replace-the-header.md" %}
[replace-the-header.md](../creating-template-parts/replace-the-header.md)
{% endcontent-ref %}

{% content-ref url="../creating-template-parts/replace-the-footer.md" %}
[replace-the-footer.md](../creating-template-parts/replace-the-footer.md)
{% endcontent-ref %}

{% content-ref url="../creating-template-parts/replace-a-page.md" %}
[replace-a-page.md](../creating-template-parts/replace-a-page.md)
{% endcontent-ref %}

{% content-ref url="../creating-template-parts/popups.md" %}
[popups.md](../creating-template-parts/popups.md)
{% endcontent-ref %}

{% content-ref url="../creating-template-parts/code-snippets/" %}
[code-snippets](../creating-template-parts/code-snippets/)
{% endcontent-ref %}
