---
description: >-
  Set how wide the site's content runs, the space beside it, and the spacing
  between blocks.
---

# Layout

**Styling** -> **Layout** sets how wide your content runs, how much space stays between it and the window's edge, and how far apart the blocks of your content sit.

Go to **Appearance** -> **Customize** -> **Styling** -> **Layout**.

<figure><img src="../.gitbook/assets/layout-container-width.png" alt="The Layout section with the Container Width bar, Container Spacing, and Block Spacing under Block Editor"><figcaption><p>Styling -> Layout</p></figcaption></figure>

### Container Width

Pick one choice in the bar. Hover a size to see its width.

| Choice | Maximum width |
| --- | --- |
| **Full Width** | The full width of the window, keeping the container's side spacing |
| **L** (the default) | 1296px |
| **M** | 1116px |
| **S** | 936px |
| **Custom** | The value of **Max Container Width**, from 600 to 2600px. Left empty, it's 1296px |

Each row in the builder has a **Container Width** of its own. Its **Default** follows the choice here. A row can also take **Full Width**, a size of its own, or **Edge to Edge**, which drops the side spacing so an image or a video in the row meets the window's edges. See [Building a Layout](../builder/building-a-layout.md).

### Container Spacing

The space between the container and the window's edge, on each side:

* **Minimum Spacing**: the space on small screens. It starts at 16px.
* **Maximum Spacing**: the space on large screens. It starts at 64px.

Between the two, the space scales with the screen's width.

### Block Editor

**Block Spacing** is the space between the blocks of your content, such as paragraphs, or images in a Gallery block. Drag the slider to one of its steps: **No Spacing**, **XX Small**, **X Small**, **Small**, **Medium** (the default), **Large**, **X Large**, **XX Large** or **Custom**.

**Custom Block Spacing** (shown for **Custom**) takes your own spacing, per device, or a **Spacing** token. See [Style Tokens](style-tokens/README.md).

{% hint style="warning" %}
Screenshot needed: Styling -> Layout with the Block Spacing slider dragged to its last step, Custom. Show: the slider on Custom and the Custom Block Spacing field below it with its device icon and hexagon button; crop out Container Width. Caption: "Block Spacing set to Custom".
{% endhint %}

To watch the spacing change, click **Preview Style Guide** in the section's title bar: its **Layout** section shades the space between blocks.

### One page with its own width or spacing

A post or page can use its own container width and block spacing, set in the **Layout** panel of the **Kalium** sidebar in the block editor. The choices are the same as here, and **Minimum Spacing** and **Maximum Spacing** stay site-wide. See [Kalium Sidebar](../other/kalium-sidebar.md).

### Space above the footer

Every page ends its content the same distance above the footer: 40px, the **XL** step of the **Spacing** tokens. Change **XL** in **Styling** -> **Style Tokens** and the space changes on every page. To change it on one layout only, set a bottom **Margin** on the layout's last row. See [Element Settings](../builder/element-settings.md).

One more option frames the whole site: [Site Frame](site-frame.md).
