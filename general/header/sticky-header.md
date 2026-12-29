---
description: >-
  Keep the header at the top of the screen as visitors scroll: which rows
  stick, how the bar appears, and the look and logo it takes once stuck.
---

# Sticky Header

A sticky header stays at the top of the screen as visitors scroll. Each header has its own **Sticky Header** switch, off until you turn it on.

{% hint style="warning" %}
Screenshot needed: turn on Sticky Header with a sticky Background Color and Shrink on the Main Row, then capture the front page twice on a desktop: at the top, and after scrolling. Show: two crops of the top of the window, the header at rest and the shorter stuck bar over the scrolled content. Caption: "The header before and after it sticks".
{% endhint %}

### Turn on the sticky header

1. Go to **Appearance** -> **Customize** -> **Header**.
2. Click **Global Header**, or a custom header.
3. In the **General** tab, turn on **Sticky Header**.
4. Click **Sticky Header** to open its settings.
5. In **Sticky Rows**, choose the rows that stick.
6. Click **Publish**.

<figure><img src="../../.gitbook/assets/sticky-header-settings.png" alt="The Sticky Header subsection of the Global Header, showing Sticky Rows, Mode, Effect, Progress with Scroll, Offset and Enable On"><figcaption><p>Appearance -> Customize -> Header -> Global Header -> Sticky Header</p></figcaption></figure>

The preview reloads after each change. Scroll it to see the result.

### Sticky Header settings

#### Sticky Behavior

| Setting | What it does |
| --- | --- |
| **Sticky Rows** | The rows that stick: **Main Row** (the default), **Top Row**, **Bottom Row**, **Top and Main Rows**, **Main and Bottom Rows** or **All Rows**. A row that doesn't stick scrolls away with the page. |
| **Mode** | **Standard** keeps the bar on screen. **Auto Hide** hides it as visitors scroll down and brings it back as they scroll up. |
| **Effect** | How the bar appears: **None** (the default), **Slide**, **Fade**, **Slide and Fade** or **Slide and Fade Up**. |
| **Progress with Scroll** | On by default, and shown while **Effect** is **None**. The bar changes into its sticky look in step with the scroll. Turn it off to play the change as an animation. |
| **Duration** | The length of the animation, from 0 to 10 seconds. Empty, it's 0.3. Shown while **Progress with Scroll** is off or an **Effect** is set. |
| **Offset** | How far the page scrolls before the header sticks. Enter pixels, such as `50`, or a CSS selector, such as `.site-header__row--top`, to start after that element. |

If none of the rows in **Sticky Rows** shows on a page, the whole header sticks there.

#### Responsive

**Enable On** lists the devices the header sticks on: **Desktop**, **Tablet** and **Mobile**, all on by default. With none picked, the header doesn't stick.

### The sticky look

Turning on **Sticky Header** adds a **Sticky Header** section to each row and element of that header. It sets how the row or element looks once the header sticks. An option left empty changes nothing.

1. Open the header's **Header Layout** in the dock.
2. Click a row's cog, or an element's name.
3. Open the **Style** tab, then **Sticky Header**.
4. Set the colors you need.
5. Click **Publish**.

<figure><img src="../../.gitbook/assets/sticky-header-row-style.png" alt="The Main row's Style tab with the Sticky Header section open, showing Background Color, Text, Links, Menu Links, Border Bottom, Box Shadow, Padding and Shrink"><figcaption><p>A header row's Style tab, Sticky Header section</p></figcaption></figure>

A row's section has **Background Color**, **Text**, **Links**, **Menu Links**, **Border Bottom**, **Box Shadow**, **Padding** and **Shrink**. Set the links once on the row, and change an element only where it should differ: an element's empty sticky color follows its row's.

Sticky options take one value for every device.

A row's background, border, shadow, padding and height change in step with the scroll, as does the logo's width. Text, link and icon colors switch once the header has fully stuck.

#### Options per element

The elements' **Sticky Header** and **Transparent Header** sections hold the same options:

| Element | Options |
| --- | --- |
| **Logo** | **Logo Image** and **Logo Width** in the **Content** tab, **Title Color** and **Tagline Color** in the **Style** tab |
| **Menu** | **Link**, plus **Background** and **Text** when its **Display** is **Buttons** |
| **Language Switcher** | **Link** |
| **Dark Mode** | **Icon Color** |
| **Menu Trigger** | **Color** |
| **Search** | **Icon Color**, **Field Background**, **Field Text**, **Field Border** |
| **Social Icons** | **Color**, **Label Color**, **Shape Color**, each **Normal** and **Hover** |
| **Button** | **Background**, **Text** |
| **My Account**, **Cart**, **Wishlist**, **Compare** | **Icon Color**, **Label Color** |
| **Breadcrumb** | **Link Color**, **Current Page Color**, **Separator Color** |

#### Make a row shorter once stuck

**Shrink** takes a share of the row's **Min Height** (under **Advanced** -> **Size**) once the header sticks: 40% makes a 100px row 60px tall. A row with no **Min Height** doesn't shrink, and a row whose content is taller stops at its content.

For a row sized by its padding, set its sticky **Padding**. **Top** and **Bottom** replace the row's own padding as the header sticks, and a side left empty keeps the row's.

#### The bar's background

Once stuck, the bar takes the header's **Background** color from its **Style** tab. With none set, it takes the **Site Background** from **Styling** -> **Colors**, so the page never shows through. A row's own background, normal or sticky, paints over it.

To let the page show through the stuck bar, set the header's **Background** to a transparent color. See [Styling](styling.md).

### Change the logo once the header sticks

1. Open the header's **Header Layout**.
2. Click the **Logo** element's name.
3. In the **Content** tab, open **Sticky Header**.
4. Click **Select Logo** under **Logo Image** and pick an image.
5. Optional: set **Logo Width**, in pixels.
6. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: with Sticky Header on, open the Global Header's Logo element in the dock, Content tab, and open its Sticky Header section. Show: Logo Image with a picked logo and Logo Width; crop out the preview. Caption: "Logo element, Sticky Header section".
{% endhint %}

The section shows while the Logo's **Image** is **Site Logo** or **Custom**. To shrink the same logo as the header sticks, set **Logo Width** alone. With [Dark Mode](../../styling/dark-mode.md#use-another-logo-in-dark-mode) on, you can pick the image's version for dark mode under **Dark Mode Logo**.

### Sticky and transparent together

A header can be both. While it's transparent and hasn't stuck, it shows its **Transparent Header** look. Once it sticks, it shows its normal look with its **Sticky Header** changes.

The logo does the same: a transparent **Logo Image** gives way to the normal logo once stuck, unless the Logo has a sticky **Logo Image**. See [Transparent Header](transparent-header.md).

### Turn it on or off for one page

A post, page or portfolio item has its own **Sticky Header** setting in the **Header** panel of the block editor's **Kalium** sidebar: **Inherit**, **On** or **Off**. The page can also have its own **Sticky Logo**. See [Header Settings for One Page](in-page-options.md).

### Related settings

* With [Page Transitions](../../other/page-transitions.md) on, **Persistent Header** keeps a stuck header in place while the page below it changes.
* An element in a page layout can stay in view below a sticky header, with its **Position** set to **Sticky**. See [Element Settings](../../builder/element-settings.md).

Next, lay the header over the top of the page: [Transparent Header](transparent-header.md).
