---
description: >-
  The elements a header can hold, and the options of the header's own: Logo,
  Menu Trigger, My Account, Cart Totals, Cart, Wishlist and Compare.
---

# Elements

A header column holds elements: the logo, a menu, a search icon, a cart. The header's own elements are described here. The elements every layout shares are on [Elements](../../../builder/elements.md), and the settings every element has, such as **Visible On**, **Margin** and **Custom CSS**, are on [Element Settings](../../../builder/element-settings.md).

<figure><img src="../../../.gitbook/assets/elements-add-list.png" alt="The add list open in a header column, with the Core, Site and Shop groups; Language Switcher is grayed out because no multilingual plugin is active"><figcaption><p>The header's add list</p></figcaption></figure>

### The header's add list

Click **+** on a column to open the list.

| Group | Elements |
| --- | --- |
| **Core** | Row, Group, Heading, Text, Button, Image, Breadcrumb, Social Icons, Search, Section and Date |
| **Site** | Logo, Menu, Menu Trigger, Language Switcher, and Dark Mode while it's on in **Styling** |
| **Shop** | Payment Icons, My Account, Cart Totals, Cart, Wishlist and Compare |

An element that can't work yet is grayed out. Hover its warning icon to read why:

| Element | Its warning | What to do |
| --- | --- | --- |
| **My Account**, **Cart Totals**, **Cart**, **Wishlist**, **Compare** | *WooCommerce is not active.* | Activate WooCommerce |
| **Wishlist** | *Turn on Wishlist and choose a Wishlist Page in Kalium → Settings → Shop.* | Turn on **Wishlist** and pick a **Wishlist Page** there |
| **Compare** | *Turn on Compare in Kalium → Settings → Shop.* | Turn on **Compare** there |
| **Language Switcher** | *No multilingual plugin is active.* | Activate WPML, Polylang or TranslatePress |

**Widget Area** isn't offered in a header. Place one in a footer or a menu panel.

### Logo

The site's logo, with the site title and tagline beside it if you turn them on.

<figure><img src="../../../.gitbook/assets/elements-logo-settings.png" alt="The Logo element's settings, Content tab, with Image set to Site Logo, Logo Width and Link"><figcaption><p>Logo element, Content tab</p></figcaption></figure>

{% tabs %}
{% tab title="Content" %}
**Content** section:

* **Image**: **Site Logo** (the default), **Custom** or **None**. **Site Logo** is the logo from **Appearance** -> **Customize** -> **General** -> **Brand**. Until you set one there, the site title shows in its place.
* **Logo**: the image for **Custom**, picked with **Select Logo**.
* **Dark Mode Logo**: its version for dark mode, shown once the logo is picked, while [Dark Mode](../../../styling/dark-mode.md#use-another-logo-in-dark-mode) is on. The site logo's is on [Brand and Logo](../../brand-and-logo.md).
* **Logo Width** (per device): the logo's width in pixels, from 20.
* **Link**: where the logo links to. Empty, it links to the home page.

**Site Title** section:

* **Site Title**: shows the site title beside the image. Off by default. With **Image** set to **None** the title always shows, so the element is never empty.
* **Text**: the title's text. Empty, it's the site title from **Settings** -> **General**.
* **Link**: links the title to the logo's link. On by default.

**Tagline** section:

* **Tagline**: shows the tagline. Off by default.
* **Text**: the tagline's text. Empty, it's the site's tagline.

**Sticky Header** and **Transparent Header** sections, each shown while the header has that state switched on:

* **Logo Image**: another logo for that state, such as a white one over a hero image. It takes a **Dark Mode Logo** too.
* **Logo Width**: its width in that state. The transparent width is set per device.

**Responsive** section: **Title Visible On** and **Tagline Visible On** hide the title or the tagline on a device while the image still shows there.
{% endtab %}

{% tab title="Style" %}
* **Layout**: **Image Position** (**Left**, **Right** or **Top**) and **Gap** place the image and the text. **Horizontal Alignment** and **Vertical Alignment** line them up.
* **Site Title**: **Title Typography** and **Title Color** (**Normal** and **Hover**).
* **Tagline**: **Tagline Typography** and **Tagline Color**.
* **Sticky Header** and **Transparent Header**: **Title Color** and **Tagline Color** for each state. The transparent ones start white.
{% endtab %}
{% endtabs %}

Brand's **Logo Width** applies while every device of the element's **Logo Width** is empty, and shows there as the placeholder. The logo itself is set on [Brand and Logo](../../brand-and-logo.md).

A page can replace the image with its own **Custom Logo**. See [Header Settings for One Page](../in-page-options.md).

### Menu

A navigation menu, on **Main Menu (location)** by default. Its options have their own page: [Menu](menu.md).

On small screens a header's **Menu** hides and the mobile menu takes over. To leave one in place there, such as a short menu in the **Top Row**, turn on **Mobile** in its **Visible On**.

### Menu Trigger

The hamburger icon, with an optional label. A click opens a menu panel, or reveals the **Menu** in the trigger's own column.

<figure><img src="../../../.gitbook/assets/elements-menu-trigger-settings.png" alt="The Menu Trigger element's settings, Content tab, with Opens set to Fullscreen Menu and the Label and Responsive sections closed"><figcaption><p>Menu Trigger element, Content tab</p></figcaption></figure>

{% tabs %}
{% tab title="Content" %}
**Content** section:

* **Opens**: what a click opens.
  * **Fullscreen Menu** (the default), **Off-Canvas Side Menu** or **Off-Canvas Top Menu**: a menu panel. See [Menu Panels](../menu-panels.md).
  * **Standard Menu**: the **Menu** in the same column, which stays hidden until the click.
  * **Mobile Menu**: the mobile menu. This trigger shows only at and below the mobile menu's **Breakpoint**.

**Standard Menu** section, shown when **Opens** is **Standard Menu**:

* **Effect**: how the menu's items come in. **Fade** (the default), **Slide from Left**, **Slide from Right**, **Slide from Top**, **Slide from Bottom** or **Scale**.
* **Order**: **From the First Item**, **From the Last Item** or **All at Once** (the default).

**Label** section:

* **Label**: adds text beside the icon. Off by default.
* **Text**: the label, *Menu* by default.
* **Text when Open**: the label while the menu is open, *Close* by default.
* **Label Position**: **Before** or **After** the icon. **After** by default.
{% endtab %}

{% tab title="Style" %}
* **Icon**: **Bars** (the default) or **None** for a text-only trigger. Shown while **Label** is on.
* **Color**: **Normal**, **Hover** and **Active**, for the icon and the label. Empty, they follow the header's **Links** color.
* **Number of Bars**: **Two** or **Three** (the default).
* **Width**, **Height** and **Thickness**: the icon's size, 23, 18 and 2 pixels by default.
* **Sticky Header** and **Transparent Header**: a **Color** for each state. The transparent one starts white.
{% endtab %}
{% endtabs %}

To move the icon to the other side of the header, put the trigger in the column you want, before or after the other elements.

Below the mobile menu's breakpoint every **Menu Trigger** opens the mobile menu, whatever **Opens** says. A header with no trigger still gets a toggle there. See [Mobile Menu](../mobile-menu.md).

A panel's settings show in the Customizer only while the header holds a trigger that opens it. A hidden trigger, or one in a hidden column, doesn't count.

### Language Switcher

Links to the current page in each of the site's languages, as a dropdown or a line of names, codes or flags. Its options are on [Adding a Language Switcher](../../../translation/adding-a-language-switcher.md).

### Dark Mode

A moon that turns the site dark, then a sun that turns it light again. The list offers it once **Dark Mode** is on in **Appearance** -> **Customize** -> **Styling**. Its options are on [Dark Mode](../../../styling/dark-mode.md).

### My Account

A link to the WooCommerce account page, with an icon.

{% tabs %}
{% tab title="Content" %}
* **Guest Label**: the text for visitors who aren't logged in, *Login or Register* by default.
* **Customer Label**: the text for logged-in customers, *My Account* by default. `{name}` prints the customer's first name.
* **Label Visible On**: hides the label on a device while the icon still shows.
{% endtab %}

{% tab title="Style" %}
* **Icon**: **Icon**, **Avatar** (logged-in customers see their profile picture in place of the icon), **Icon Size**, **Icon Gap** and **Icon Color** (**Normal** and **Hover**).
* **Label**: **Apply Link Style** and **Label Color** (**Normal** and **Hover**).
* **Sticky Header** and **Transparent Header**: **Icon Color** and **Label Color**. The transparent ones start white.
{% endtab %}
{% endtabs %}

### Cart Totals

The cart's amount as text.

* **Amount**: **Cart Total** (the default), **Cart Subtotal** or **Cart Total Excluding Tax**.
* **Label**: text before the amount, for example *Total:*.
* **Hide when Empty**: hides the element while the cart is empty.

### Cart

A cart icon with the number of items on it. A click opens the mini cart or goes to the cart page.

{% hint style="warning" %}
Screenshot needed: add Search, Wishlist, Compare, Cart and My Account to the Main Row's last column, put two products in the cart, and open the front page on a desktop. Show: the right end of the header with the five icons and the Cart's badge; crop out the rest of the page. Caption: "The header's shop elements".
{% endhint %}

{% tabs %}
{% tab title="Content" %}
**Content** section:

* **Label**: optional text beside the icon.
* **Hide when Empty**: hides the element while the cart is empty.
* **Badge**: the number of items on the icon. On by default.
* **Click**: **Opens the Mini Cart** (the default) or **Goes to the Cart Page**.

**Popup** section, shown when **Click** opens the mini cart and the mini cart's **Type** is **Popup**:

* **Shows On**: **Click** (the default) or **Hover**.
* **Alignment**: **Left** (the default), **Center** or **Right** of the cart icon.

Whether the mini cart is a drawer or a popup is set on [Mini Cart](../../../post-types/woocommerce/general-settings/mini-cart.md).
{% endtab %}

{% tab title="Style" %}
* **Icon**: **Icon**, a shopping bag by default, then **Icon Size** and **Icon Color** (**Normal** and **Hover**).
* **Label**: **Label Color**.
* **Badge**: **Background** and **Text**. While **Text** is empty the number is white, or black on a light background.
* **Sticky Header** and **Transparent Header**: the icon's and the label's colors for each state. The transparent ones start white.
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
Screenshot needed: open the Global Header, add a Cart element and click its name in the dock, with the Mini Cart's Type set to Popup. Show: the Cart's Content tab with Label, Hide when Empty, Badge, Click and the Popup section; crop out the preview. Caption: "Cart element, Content tab".
{% endhint %}

### Wishlist

A link to the **Wishlist Page**, with the number of saved products on its icon. **Label**, **Hide when Empty**, **Badge** and the Style tab work as on **Cart**. Its icon is a heart outline by default.

Guests don't see the link while the wishlist's **Available To** is **Logged-in Users**. See [Wishlist](../../../post-types/woocommerce/general-settings/wishlist.md).

### Compare

A link to the product comparison, with the number of marked products on its icon. **Label**, **Hide when Empty**, **Badge** and the Style tab work as on **Cart**. Its icon is two arrows by default.

**Opens** sets what a click does:

* **Comparison** (the default) opens the comparison, in its dialog or on the **Compare Page**.
* **Bar** shows the bar at the bottom of the window, on any page, the cart and the checkout included. A second click hides it, and it stays hidden for the visit until the visitor clicks again or marks another product. With no product marked there is no bar, and the click opens an empty comparison.

See [Compare](../../../post-types/woocommerce/general-settings/compare.md).

### Core elements in a header

The Core elements work as they do in every layout, with these differences:

* **Search** starts with **Display** set to **Icon**: the field opens when the icon is clicked.
* **Social Icons** shows 24 as its **Gap** placeholder, the header's spacing between items.
* **Button**, **Breadcrumb**, **Search** and **Social Icons** have **Sticky Header** and **Transparent Header** sections, like the header's own elements.

### Sticky Header and Transparent Header sections

A header's rows and most of its elements have a **Sticky Header** and a **Transparent Header** section on their Style tab, for the colors they take in that state. The **Logo** has them on its Content tab too, for its image and width.

Each section shows only while the header has that state switched on. [Sticky Header](../sticky-header.md) lists the options per element.

### In the footer and the menu panels

The footer and the menu panels offer the same elements, with these differences:

* No **Menu Trigger**.
* **Widget Area** is offered.
* No **Sticky Header** or **Transparent Header** sections.
* A footer's **Menu** stays visible on every device unless you change its **Visible On**.
* In the mobile menu and the **Off-Canvas Side Menu**, a **Menu** starts vertical, with its submenus as an accordion and an arrow caret, and a **Language Switcher** starts on the **List** design.

Next, the menu's dropdowns, carets and colors: [Menu](menu.md).
