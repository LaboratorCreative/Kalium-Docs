---
description: >-
  Pick how links in your content look and animate, and whether the other links
  are underlined.
---

# Links

**Styling** -> **Links** has two tabs. **Styled** picks an animated style for the links in your content, and **Plain** sets whether the other links are underlined.

Go to **Appearance** -> **Customize** -> **Styling** -> **Links**, and click **Preview Style Guide** in the title bar to watch both kinds of link in the preview while you choose.

<figure><img src="../.gitbook/assets/link-styles-styled-tab.png" alt="The Links Styled tab with the Standard, Underline, Swap and Fill thumbnails, Underline picked, and its Line Options"><figcaption><p>Styling -> Links -> Styled</p></figcaption></figure>

Link colors are set by **Links** in **Styling** -> **Colors**. See [Colors](colors.md).

### Styled

**Link Style** applies to links in running text: the text of posts, pages, excerpts and comments. A builder element with **Apply Link Style** turned on, such as **Text**, **Post Title** or a product card's **Title**, uses it too (see [Elements](../builder/elements.md)). Pick a style from its thumbnails:

| Link Style | What it does |
| --- | --- |
| **Standard** | No effect. Links change color on hover and follow the **Plain** tab's underline. |
| **Underline** (the default) | A line under the link, static or animated |
| **Swap** | On hover, the text slides out and a copy in the hover color slides in |
| **Fill** | A background or a text color fills the link on hover |

Each style except **Standard** has its own options below the thumbnails.

{% tabs %}
{% tab title="Underline" %}
Under **Line Options**:

* **Type**: **Static** or **Animated** (the default).
* **Animation**: shown for **Animated**. **Left**, **Right** (the default), **Left to Right**, **Inside Out** or **Outside In**.
* **Thickness**: the line's thickness. Empty, it's 1px.
* **Position**: **Bottom**, or **Line-through** for a line across the text.
* **Line Color**: the line's color. Empty, it follows the link color.

<figure><img src="../.gitbook/assets/Link Style - Underline.jpg" alt="" width="348"><figcaption><p>Underline link style options</p></figcaption></figure>
{% endtab %}

{% tab title="Swap" %}
Under **Swap Options**, **Direction** sets where the text moves: **Top** or **Bottom**.

{% hint style="warning" %}
Screenshot needed: Styling -> Links -> Styled with Swap picked. Show: the four thumbnails with Swap selected and Swap Options with Direction below them; crop out the preview. Caption: "Swap link style options".
{% endhint %}

Swap doesn't support links that wrap onto more than one line. They may look distorted.
{% endtab %}

{% tab title="Fill" %}
Under **Fill Options**, **Type** is **Background** or **Text**:

* **Background** fills the link's background. Its **Direction** is **Top**, **Right**, **Bottom** or **Left**.
* **Text** fills the text's color. Its **Direction** is **Forwards** or **Backwards**.

With **Background** and **Direction** set to **Top**, **Show Underline** appears. Turn it on to keep a line under the link at rest, and set its **Thickness**.

<figure><img src="../.gitbook/assets/Link Style - Fill.jpg" alt="" width="343"><figcaption><p>Fill link style options</p></figcaption></figure>
{% endtab %}
{% endtabs %}

#### Reverse State

For **Underline** and **Fill**. Turn it on to run the effect in reverse: the link starts in its hover look and loses it on hover.

### Plain

**Text Decoration** sets the underline of every link the Link Style doesn't reach, and of every link while **Link Style** is **Standard**.

* **Normal**: **None** or **Underline** (the default), for the link at rest.
* **Hover**: **None** or **Underline** (the default), for the link under the pointer.

Set **Normal** to **None** and **Hover** to **Underline** to show the underline on hover only.

Buttons are next: they start on your link colors. See [Buttons](buttons.md).
