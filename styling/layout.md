---
description: >-
  Set the site's container width, the space beside it, the spacing between
  blocks, and their values for one page.
---

# Layout

This page covers the site's container width, the space between the container and the window's edge, and the spacing between blocks. It also covers how rows and single pages change them, and the space that ends every page above the footer.

Go to **Appearance** -> **Customize** -> **Styling** -> **Layout**.

<figure><img src="../.gitbook/assets/layout-container-width.png" alt="The Layout section with the Container Width bar, Container Spacing, and Block Spacing under Block Editor"><figcaption><p>Styling -> Layout</p></figcaption></figure>

***

### Container Width

How wide the site's content runs. Pick one choice in the bar:

| Choice | Maximum width |
| --- | --- |
| **Full Width** | The full width of the window, keeping the container's side spacing |
| **L** (the default) | 1296px |
| **M** | 1116px |
| **S** | 936px |
| **Custom** | The value of **Max Container Width**, from 600 to 2600px |

Hover a size to see its width. **Max Container Width** shows only for **Custom**. Left empty, it uses 1296px.

#### Rows in the builder

Each row in the builder has its own **Container Width**. Its **Default** follows the choice here. A row can also take **Full Width**, a size of its own, or **Edge to Edge**, which drops the side spacing so an image or a video in the row meets the window's edges. **Edge to Edge** is a row choice only.

{% content-ref url="../builder/README.md" %}
[README.md](../builder/README.md)
{% endcontent-ref %}

***

### Container Spacing

The space between the container and the window's edge, on each side.

* **Minimum Spacing**: the space on small screens. It starts at 16px.
* **Maximum Spacing**: the space on large screens. It starts at 64px.

The space between scales smoothly with the screen's width. These two are site-wide only, and take typed values, not Style Tokens.

***

### Block Editor

**Block Spacing**\
The space between the blocks of your content, such as paragraphs, or images in a Gallery block. Drag the slider to one of its steps: **No Spacing**, **XX Small**, **X Small**, **Small**, **Medium** (the default), **Large**, **X Large**, **XX Large** or **Custom**. **No Spacing** removes the gap.

**Custom Block Spacing**\
Shown for **Custom**. Your own spacing, per device, in the unit you choose. It can follow a **Spacing** token. See [Settings That Follow a Token](style-tokens/settings-that-follow-a-token.md).

{% hint style="info" %}
Click **Preview Style Guide** in the section's title bar to see the block spacing in the Style Guide, in the preview. See [Style Guide](style-guide.md).
{% endhint %}

***

### Container width and block spacing for one page

A post or page can use its own container width and block spacing:

1. Open the post or page in the block editor.
2. Open the **Kalium** sidebar.
3. Open the **Layout** panel.
4. Turn on **Custom Container Width**.
5. Pick a **Container Width**. For **Custom**, set **Max Container Width**.
6. Optional: turn on **Custom Block Spacing** and pick a **Block Spacing**. For **Custom**, set **Custom Spacing** per device.
7. Save the post or page.

<figure><img src="../.gitbook/assets/layout-kalium-sidebar.png" alt="The block editor's Kalium sidebar with the Layout panel open: Custom Container Width on, marked 4, the Container Width bar, marked 5, and Custom Block Spacing on, marked 6, with Block Spacing"><figcaption><p>Kalium sidebar -> Layout</p></figcaption></figure>

The choices are the same as in **Styling** -> **Layout**, and each size shows its width when you hover it. **Container Width** starts on **L** once you turn on **Custom Container Width**. **Minimum Spacing** and **Maximum Spacing** are site-wide only.

{% content-ref url="../other/kalium-sidebar.md" %}
[kalium-sidebar.md](../other/kalium-sidebar.md)
{% endcontent-ref %}

***

### Space above the footer

Every page ends its content the same distance above the footer: 40px, the **XL** step of the **Spacing** tokens. A sticky sidebar ends there too. Change **XL** in **Styling** -> **Style Tokens** and the space changes on every page. To change it on one layout only, set a bottom **Margin** on the layout's last row (see [Element Settings](../builder/element-settings.md)).

{% content-ref url="style-tokens/README.md" %}
[README.md](style-tokens/README.md)
{% endcontent-ref %}
