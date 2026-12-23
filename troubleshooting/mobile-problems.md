---
description: Symptoms that only appear on phones and tablets, and the screen widths Kalium treats as tablet and mobile.
---

# Mobile and Responsive Problems

This page covers things that look fine on a computer and wrong on a phone or tablet. If you're looking for how to *set* a value per device, that's a different article:

{% content-ref url="../other/responsive-settings.md" %}
[responsive-settings.md](../other/responsive-settings.md)
{% endcontent-ref %}

***

### My site looks broken on mobile but fine on desktop

**Check first, in this order:**

1. **Clear all caches.** Mobile is often served a separately cached version of the page, so it can be stale when desktop isn't.
2. **Switch off CSS and JavaScript optimization** temporarily: minify, combine, delay JavaScript. **Combining files is the single most common cause of mobile-only breakage.**
3. **Test on a real device**, not just a narrowed browser window. Some issues only appear with real touch input.

If turning optimization off fixes it, re-enable the settings one at a time until the problem returns.

***

### Which widths count as tablet and mobile

Different widths decide what a phone or tablet gets. Most "it changes at the wrong width" problems come from mixing them up.

| What | Tablet | Mobile |
| --- | --- | --- |
| **Per-device values**, such as a font size, a padding or a column count | 992px wide and narrower | 768px wide and narrower |
| **Visible On** and column widths in a page's layout | 768px to 991px wide | Narrower than 768px |
| **Visible On** and column widths in headers, footers, menu panels and cards | 768px to 1199px wide | Narrower than 768px |
| **The mobile menu** | No tablet step | At and below the header's **Breakpoint**, 768px by default |

So:

* **A header or footer element hidden on Tablet** with **Visible On** is also hidden on a small laptop up to 1199px wide, where per-device values still use the **Desktop** value. In a page's layout, a small laptop counts as **Desktop** from 992px.
* **A tablet value also reaches phones**, unless you set a mobile one.
* **Changing the mobile menu's Breakpoint** doesn't move **Visible On** or the per-device values. If you raise it to 1024px, an element hidden on **Mobile** still shows between 768px and 1024px.

{% content-ref url="../builder/element-settings.md" %}
[element-settings.md](../builder/element-settings.md)
{% endcontent-ref %}

***

### Something shows on mobile that shouldn't, or the other way round

**Check the element's Visible On**, in its **Content** tab's **Responsive** section. All three devices are on by default. Turn off the device the element shouldn't show on, then click **Publish**.

* **Check the row and column too.** A row hidden on **Mobile** hides everything in it.
* **Hide**, in the header of an element's settings in the builder, hides it on every device, not just one.
* **Visible On hides with CSS.** The element's markup stays in the page.

For the header's own menu, **Mobile** in the Menu's **Visible On** means at and below the mobile menu's breakpoint. It starts off, so the menu hides there.

***

### The mobile menu appears at the wrong width

**Breakpoint**, in **Appearance** -> **Customize** -> **Header** -> **Global Header** -> **Mobile Menu**, sets the width at and below which the mobile menu replaces the header's navigation. It's 768px by default, from 320 to 1600px.

Raise it if your menu wraps onto two lines on tablets. Lower it if you have few items and want the full menu on smaller screens.

A header you added follows the Global Header's breakpoint while **Inherit from Global Header** is on in its own **Mobile Menu** section.

{% content-ref url="../general/header/mobile-menu.md" %}
[mobile-menu.md](../general/header/mobile-menu.md)
{% endcontent-ref %}

***

### Content is hidden behind the header

Almost always a transparent header without enough spacing on small screens.

1. Go to **Appearance** -> **Customize** -> **Header**.
2. Click the header that shows on the page, for example **Global Header**.
3. Click **Transparent Header**.
4. Click the **mobile** device icon beside **Spacing** and increase the value.
5. Click **Publish**.

This setting is per device, so your desktop value doesn't apply to phones.

To keep the header from being transparent on phones at all, turn off **Mobile** under **Enable On** in the same settings.

{% content-ref url="../general/header/transparent-header.md" %}
[transparent-header.md](../general/header/transparent-header.md)
{% endcontent-ref %}

***

### The sticky header doesn't stick on phones or tablets

**Enable On**, in the header's **Sticky Header** settings, picks the devices it sticks on. Check that the device you're testing on is picked.

A page set to **On** in the Kalium sidebar's **Header** panel still follows **Enable On**.

{% content-ref url="header-and-menus.md" %}
[header-and-menus.md](header-and-menus.md)
{% endcontent-ref %}

***

### The page scrolls sideways

Something on the page is wider than the screen, usually a fixed width or a negative margin.

**To find it:** narrow your browser window to phone width and look for the element extending past the right edge.

**To fix it:** in the builder or your page builder, set that element's width as a percentage rather than a pixel value, or give it its own mobile width. Builder elements set **Width** and **Max Width** per device in the **Advanced** tab's **Size** section. Check any custom CSS for fixed pixel widths that should be `max-width` instead.

***

### Hover effects don't work on touch screens

This is expected: phones have no hover. Effects that show on hover show on tap instead, which means one tap to reveal and a second to follow the link.

**On a product card**, each element's **Visibility**, in its **Advanced** tab, is set per device. Set it to **Always** on **Mobile** to show the element without a hover. See [Product Card](../post-types/woocommerce/product-catalog/product-card.md).

Elsewhere, choose a hover effect that doesn't cover the content.

***

### Parallax looks wrong or feels heavy

Parallax scrolling is expensive on phones and often misaligns.

**The fix:** turn parallax off in your page builder's row settings, or set it per device where the page builder allows.

Where it doesn't, hide the parallax row on mobile with the page builder's visibility settings and show a simpler row in its place.

***

### A slider is cut off or the wrong height

Slider sizing belongs to the slider plugin, not to Kalium.

Open the slider's own responsive settings and set the height and layer positions per device.

Also check the padding on the row the slider sits in. A fixed-width row will clip a responsive slider no matter what the slider is set to.

***

### Text is too big or too small on phones

Font sizes are per device.

1. Go to **Appearance** -> **Customize** -> **Styling** -> **Typography**.
2. Open the setting, for example **H1**.
3. Click the **mobile** device icon in the setting's label and set the size there.
4. Click **Publish**.

Headings are the usual offender. A 56px display heading that looks striking on a desktop overwhelms a phone screen. 28 to 32px is more typical.

Text inside the header, the footer and the builder layouts is sized on each element, in its **Typography** setting, which is per device too.

{% content-ref url="../styling/typography.md" %}
[typography.md](../styling/typography.md)
{% endcontent-ref %}

***

### Images look wrong when the grid becomes one column

When a grid reflows to a single column, images of different shapes make the page look untidy.

Set an **Aspect Ratio** on the card's **Post Image** element so every image is cropped to the same shape, then regenerate your thumbnails. See [Post Card](../post-types/blog/post-card.md).

{% content-ref url="image-problems.md" %}
[image-problems.md](image-problems.md)
{% endcontent-ref %}

***

### The mobile menu won't open

That has its own article, since it's the most reported mobile issue:

{% content-ref url="header-and-menus.md" %}
[header-and-menus.md](header-and-menus.md)
{% endcontent-ref %}

***

### Testing properly

The Customizer's device preview buttons are useful while you work, but they're an approximation. Before you launch:

* **Open the site on a real phone.** Real devices have different fonts, a browser bar that takes up space, and touch instead of a mouse.
* **Try both orientations.** Landscape catches layout problems portrait hides.
* **Check a tablet and a small laptop.** The widths between 992px and 1199px are where the device rules above differ.
* **Test on both iPhone and Android** if you can. They render some things differently.
