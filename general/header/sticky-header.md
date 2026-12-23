---
description: >-
  Keep the header on screen as visitors scroll: which rows stick, how the bar
  appears, its colors and its logo once stuck.
---

# Sticky Header

A sticky header stays at the top of the screen as visitors scroll. This page covers turning it on, its **Sticky Header** settings, the sticky look of rows and elements, the sticky logo, and turning it on or off for a single page.

***

### Turn on the sticky header

1. Go to **Appearance** -> **Customize** -> **Header**.
2. Click **Global Header**, or a header you added.
3. In the **General** tab, turn on **Sticky Header**.
4. Click **Sticky Header** to open its settings.
5. In **Sticky Rows**, choose the rows that stick.
6. Set the other options you need (see [Sticky Header settings](#sticky-header-settings)).
7. Click **Publish**.

<figure><img src="../../.gitbook/assets/sticky-header-settings.png" alt="The Sticky Header subsection of the Global Header, showing Sticky Rows, Mode, Effect, Progress with Scroll, Offset and Enable On"><figcaption><p>Appearance -> Customize -> Header -> Global Header -> Sticky Header</p></figcaption></figure>

Each header has its own **Sticky Header**, which starts off. Turning it on for the **Global Header** doesn't turn it on for the headers you add. A header you copy with **Start from** or **Duplicate** takes the sticky settings of the header it copies.

The sticky settings don't change the preview as you edit. Each change reloads the preview, and you see the result once you scroll it.

***

### Sticky Header settings

#### Sticky Behavior

**Sticky Rows**\
The rows that stick: **Main Row** (the default), **Top Row**, **Bottom Row**, **Top and Main Rows**, **Main and Bottom Rows** or **All Rows**. Only neighboring rows can stick together. A row that doesn't stick scrolls away with the page.

**Mode**\
**Standard** keeps the bar on screen. **Auto Hide** hides it as visitors scroll down and brings it back as they scroll up.

**Effect**\
How the bar appears: **None** (the default), **Slide**, **Fade**, **Slide and Fade** or **Slide and Fade Up**. With an effect, the bar appears in its sticky state at once, so **Progress with Scroll** is hidden.

**Progress with Scroll**\
On by default, and shown while **Effect** is **None**. The bar's change into its sticky look follows the scroll. Turn it off to play the change as an animation instead.

**Duration**\
The length of the animation, in seconds, from 0 to 10. Left empty, it's 0.3 seconds. It shows while **Progress with Scroll** is off or an **Effect** is set.

**Offset**\
How far the page scrolls before the header sticks. Enter a number of pixels, for example `50`, or a CSS selector, for example `.site-header__row--top`, to start after that element.

#### Responsive

**Enable On**\
The devices the header sticks on: **Desktop**, **Tablet** and **Mobile**. All three are on by default. With none picked, the header doesn't stick.

{% hint style="info" %}
If none of the rows in **Sticky Rows** shows on a page, the whole header sticks there.
{% endhint %}

***

### The sticky look

Turning on **Sticky Header** adds a **Sticky Header** section to each row and element of that header. The section sets how the row or element looks once the header sticks. Left empty, a sticky option changes nothing.

1. Open the header's **Header Layout** in the dock under the preview.
2. Open a row's settings (the cog on its title bar) or an element's settings (click its name).
3. Open the **Style** tab.
4. Open **Sticky Header**.
5. Set the colors you need.
6. Click **Publish**.

<figure><img src="../../.gitbook/assets/sticky-header-row-style.png" alt="The Main row's Style tab with the Sticky Header section open, showing Background Color, Text, Links, Menu Links, Border Bottom, Box Shadow, Padding and Shrink"><figcaption><p>A header row's Style tab, Sticky Header section</p></figcaption></figure>

Each element has its own options:

| Row or element | Sticky Header options |
| --- | --- |
| Rows | **Background Color**, **Text**, **Links**, **Menu Links**, **Border Bottom**, **Box Shadow**, **Padding**, **Shrink** |
| Logo | **Logo Image** and **Logo Width** in the **Content** tab, **Title Color** and **Tagline Color** in the **Style** tab |
| Menu | **Link**, plus **Background** and **Text** when its **Display** is **Buttons** |
| Language Switcher | **Link** |
| Menu Trigger | **Color** |
| Search | **Icon Color**, **Field Background**, **Field Text**, **Field Border** |
| Social Icons | **Color**, **Label Color**, **Shape Color**, each **Normal** and **Hover** |
| Button | **Background**, **Text** |
| My Account, Cart, Wishlist, Compare | **Icon Color**, **Label Color** |
| Breadcrumb | **Link Color**, **Current Page Color**, **Separator Color** |

Sticky options take one value for every device.

An element whose sticky color is empty follows its row's sticky **Links** or **Menu Links**, where the row sets them. So set the links once on the row, and change an element only where it should differ.

Sizes and backgrounds move with the scroll as the header sticks: a row's **Background Color**, **Border Bottom**, **Box Shadow**, **Padding** and **Shrink**, and the logo's width. Text, link and icon colors switch once the header has fully stuck.

The elements are covered in [Elements](header-layout/elements.md).

#### Make a row shorter once stuck

**Shrink** takes a share of the row's **Min Height** (under **Advanced** -> **Size**) once the header sticks. For example, 40% makes a 100px row 60px tall. A row with no **Min Height** doesn't shrink, and a row whose content is taller stops at its content.

For a row sized by its padding, set its sticky **Padding** instead. **Top** and **Bottom** replace the row's own padding as the header sticks, and a side left empty keeps the row's.

#### The bar's background

Once stuck, the bar takes the color of the header's **Background**, from its **Style** tab (see [Styling](styling.md)). With no Background set, it takes the **Site Background** from **Styling** -> **Colors**, so the page never shows through. A row's own background, normal or sticky, paints over it.

To let the page show through the stuck bar, set the header's **Background** to a transparent color.

***

### Change the logo once the header sticks

The sticky logo is set on the header's **Logo** element.

1. Open the header's **Header Layout**.
2. Open the **Logo** element's settings (click its name).
3. In the **Content** tab, open **Sticky Header**.
4. Click **Select Logo** under **Logo Image**, and pick an image.
5. Optional: set **Logo Width**, in pixels.
6. Click **Publish**.

The **Sticky Header** section shows while the Logo's **Image** is **Site Logo** or **Custom**. Set only **Logo Width** to shrink the same logo as the header sticks. The Logo element is covered in [Elements](header-layout/elements.md).

***

### Sticky and transparent together

A header can be both. While it's transparent and hasn't stuck, it shows its **Transparent Header** look. Once it sticks, the transparent look steps aside and the header shows its normal look with its **Sticky Header** changes.

On a transparent page, a Logo with a transparent **Logo Image** shows the normal logo again once stuck, unless it has a sticky **Logo Image** of its own. See [Transparent Header](transparent-header.md).

***

### Turn it on or off for one page

A post, page or portfolio item can decide for itself in the block editor's **Kalium** sidebar, in its **Header** panel:

* **Sticky Header**: **Inherit** follows the header. **On** makes the header stick on that page even when its **Sticky Header** is off. **Off** keeps it from sticking.
* **Sticky Logo** and **Sticky Logo Width** give that page its own sticky logo.

**On** still follows the header's **Enable On** devices. See [In-Page Options](in-page-options.md).

{% hint style="info" %}
While an **Off-Canvas Top Menu** whose **Reveal Mode** is **Push** is open, the header stops sticking, then sticks again once the panel closes. With **Over**, it stays stuck. See [Menu Panels](menu-panels.md).
{% endhint %}

Builder elements in your page layouts can stay in view below a sticky header too, with their **Position** set to **Sticky**. See [Element Settings](../../builder/element-settings.md).
