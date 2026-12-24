---
description: >-
  The elements you can add to a header, and the options of the header's own:
  Logo, Menu, Menu Trigger, Language Switcher, My Account, Cart Totals, Cart,
  Wishlist and Compare.
---

# Elements

This page lists the elements a header's rows can hold and describes the options of the header's own elements. It also shows where to find settings such as a full width header, submenu arrows and the menu label.

Every element also has the settings all builder elements share, such as **Visible On**, Margin, Padding, Border, **Effects**, **Show When** and **Custom CSS**. They're described once, on [Element Settings](../../../builder/element-settings.md).

<figure><img src="../../../.gitbook/assets/elements-add-list.png" alt="The add list open in a header column, with the Core, Site and Shop groups; Language Switcher is grayed out because no multilingual plugin is active"><figcaption><p>The header's add list</p></figcaption></figure>

***

### The header's add list

You add elements to a column of the header's **Top Row**, **Main Row** or **Bottom Row**. See [Header Layout](README.md) for the rows and columns. The add list groups the elements like this:

| Group | Elements |
| --- | --- |
| **Core** | Row, Group, Heading, Text, Button, Image, Breadcrumb, Social Icons, Search, Section and Date |
| **Site** | Logo, Menu, Menu Trigger and Language Switcher |
| **Shop** | Payment Icons, My Account, Cart Totals, Cart, Wishlist and Compare |

* **The Core elements** are described on [Elements](../../../builder/elements.md#core-elements). The differences in a header are under [Core elements in a header](#core-elements-in-a-header).
* **Payment Icons** is described on [Elements](../../../builder/elements.md#payment-icons).
* **Widget Area** isn't offered in the header. You can place one in a footer or a menu panel.
* **Menu Trigger** is offered only in the header, not in the footer or a menu panel.
* **My Account, Cart Totals, Cart, Wishlist and Compare** are grayed out while WooCommerce isn't active. Hover the warning icon to read *WooCommerce is not active.*
* **Wishlist** is also grayed out until Kalium's wishlist is on and has its page. Its warning reads *Turn on Wishlist and choose a Wishlist Page in Kalium → Settings → Shop.*
* **Compare** is also grayed out until **Compare** is on. Its warning reads *Turn on Compare in Kalium → Settings → Shop.*
* **Language Switcher** is grayed out until WPML, Polylang or TranslatePress is active. Its warning reads *No multilingual plugin is active.*

***

### Where to find common header settings

| To do this | Use |
| --- | --- |
| Run the header across the full window width | The row's **Container Width**: **Full Width**, or **Edge to Edge** for no side padding. Open the row's settings with the cog on its title bar. Each row has its own. See [How the Builder Works](../../../builder/README.md#row-settings). |
| Show an arrow beside menu items that have a submenu | The Menu element's **Caret** section. See [Menu](menu.md#carets). |
| Add a label such as "Menu" beside the hamburger icon | The Menu Trigger element's **Label**, **Text** and **Text when Open**. See [Menu Trigger](#menu-trigger). |
| Put the hamburger icon on the left or the right | Place the Menu Trigger in the column you want, before or after the other elements. |
| Add a search icon or field | The **Search** element. See [Core elements in a header](#core-elements-in-a-header). |
| Add a cart icon | The **Cart** element. See [Cart](#cart). |
| Add a wishlist icon with the number of saved products | The **Wishlist** element. See [Wishlist](#wishlist). |
| Add a compare icon with the number of marked products | The **Compare** element. See [Compare](#compare). |
| Add a language switcher | The **Language Switcher** element. See [Language Switcher](#language-switcher). |
| Change the logo for the sticky or the transparent header | The Logo element's **Sticky Header** and **Transparent Header** sections. See [Logo](#logo). |

***

### Logo

The site's logo image, with the site title and tagline beside it if you turn them on.

<figure><img src="../../../.gitbook/assets/elements-logo-settings.png" alt="The Logo element's settings, Content tab, with Image set to Site Logo, Logo Width and Link"><figcaption><p>Logo element, Content tab</p></figcaption></figure>

{% tabs %}
{% tab title="Content" %}
**Content** section:

* **Image**: **Site Logo** (the default), **Custom** or **None**. **Site Logo** draws the logo set in **Appearance** -> **Customize** -> **General** -> **Brand**. Without a site logo there, the site title shows instead.
* **Logo**: the image to use, picked with **Select Logo**. Shows for **Custom**.
* **Logo Width** (per device): the logo's width in pixels, from 20. Hidden for **None**.
* **Link**: where the logo links to. Empty, it links to the home page.

**Site Title** section:

* **Site Title**: shows the site title beside the image. Off by default. With **Image** set to **None**, the title always shows, so the element is never empty.
* **Text**: the title's text. Empty, it's the site title from **Settings** -> **General**.
* **Link**: the title links to the logo's link. On by default.

**Tagline** section:

* **Tagline**: shows the tagline. Off by default.
* **Text**: the tagline's text. Empty, it's the site's tagline.

**Sticky Header** section, shown while the header's Sticky Header is on:

* **Logo Image**: a different logo while the header is stuck.
* **Logo Width** (one value for every device): its width while stuck.

**Transparent Header** section, shown while the header's Transparent Header is on:

* **Logo Image**: a different logo while the header is transparent, such as a white one.
* **Logo Width** (per device): its width while transparent.

**Responsive** section: **Title Visible On** and **Tagline Visible On** hide the title or the tagline on a device while the image still shows there.
{% endtab %}

{% tab title="Style" %}
* **Layout** section: **Image Position** (**Left**, **Right** or **Top**) and **Gap** place the image and the text. **Horizontal Alignment** and **Vertical Alignment** line them up.
* **Site Title** section: **Title Typography** and **Title Color** (**Normal** and **Hover**).
* **Tagline** section: **Tagline Typography** and **Tagline Color**.
* **Sticky Header** and **Transparent Header** sections: **Title Color** and **Tagline Color** for each state. The transparent ones start white.
{% endtab %}
{% endtabs %}

How the width works:

* **A device left empty takes the width of the next wider device.** Set Desktop alone and Tablet and Mobile use it too.
* **Brand's Logo Width**, in **General** -> **Brand**, applies only while every device here is empty. Its value shows as the field's placeholder.

{% content-ref url="../../../styling/brand-and-logo.md" %}
[brand-and-logo.md](../../../styling/brand-and-logo.md)
{% endcontent-ref %}

***

### Menu

A navigation menu. **Menu** picks a menu location or a menu, **Main Menu (location)** by default. **Direction** runs the items **Horizontal** or **Vertical**, and the Style tab's **Display** shows the links **Plain**, **Animated** or as **Buttons**.

Below the mobile menu's breakpoint, a header Menu hides and the Menu Trigger opens the mobile menu instead. In a header Menu's **Visible On**, **Mobile** means below that breakpoint: turn it on to leave the Menu in place, for example a short menu in the top row.

Submenus, carets, item states and colors are covered on their own page:

{% content-ref url="menu.md" %}
[menu.md](menu.md)
{% endcontent-ref %}

***

### Menu Trigger

The hamburger icon, with an optional label. It opens a menu panel, or reveals the Menu in its own column.

<figure><img src="../../../.gitbook/assets/elements-menu-trigger-settings.png" alt="The Menu Trigger element's settings, Content tab, with Opens set to Fullscreen Menu and the Label and Responsive sections closed"><figcaption><p>Menu Trigger element, Content tab</p></figcaption></figure>

{% tabs %}
{% tab title="Content" %}
**Content** section:

* **Opens**: what a click opens.
  * **Fullscreen Menu** (the default), **Off-Canvas Side Menu** or **Off-Canvas Top Menu**: a menu panel. See [Menu Panels](../menu-panels.md).
  * **Standard Menu**: the Menu in the same column. It stays hidden until the trigger is clicked, then its items come in.
  * **Mobile Menu**: the mobile menu. A trigger set to this shows only at and below the mobile menu's **Breakpoint**. See [Mobile Menu](../mobile-menu.md).

**Standard Menu** section, shown when **Opens** is **Standard Menu**:

* **Effect**: how the Menu's items come in: **Fade** (the default), **Slide from Left**, **Slide from Right**, **Slide from Top**, **Slide from Bottom** or **Scale**.
* **Order**: **From the First Item**, **From the Last Item** or **All at Once** (the default).

**Label** section:

* **Label**: adds text beside the icon. Off by default.
* **Text**: the label, *Menu* by default.
* **Text when Open**: the label while the menu is open, *Close* by default.
* **Label Position**: **Before** or **After** the icon. **After** by default.
{% endtab %}

{% tab title="Style" %}
**Icon** section:

* **Icon**: **Bars** (the default) or **None**, for a text-only trigger. Shown while **Label** is on.
* **Color**: **Normal**, **Hover** and **Active**, for the icon and the label. Empty, they follow the header's **Links** color.
* **Number of Bars**: **Two** or **Three** (the default).
* **Width**, **Height** and **Thickness**: the icon's size, 23, 18 and 2 pixels by default.

The **Sticky Header** and **Transparent Header** sections each have a **Color** for that state. The transparent one starts white.
{% endtab %}
{% endtabs %}

Things to know:

* **Below the mobile menu's breakpoint, every Menu Trigger opens the mobile menu**, whatever **Opens** says.
* **A panel appears only while the header holds a trigger for it.** Its section in the Customizer shows up when you add the trigger. A hidden trigger, or one inside a hidden column, doesn't count.
* **A header with no Menu Trigger** still opens the mobile menu: below the breakpoint, its Menu turns into a toggle in the same place. See [Mobile Menu](../mobile-menu.md#where-the-toggle-appears).

***

### Language Switcher

Links to the current page in each of the site's languages. It works with WPML, Polylang or TranslatePress.

* **Design**: **Menu Panel** (the default), **Light Card**, **Codes**, **Flags**, **Segmented**, **Flag and Name** or **List**. A design sets the starting values of the other options. **Menu Panel** and **Light Card** open as a dropdown. The others list the languages in a line.
* **Label**: **Native Name**, **Translated Name**, **Code**, **Native Name (Translated Name)**, **Translated Name (Native Name)**, **None** or **Custom**, with a **Custom Label** such as `{name} ({code})`.
* **Flag**, **Hide Current Language**, and for a dropdown **Opens On** and **Alignment**.
* **Missing Translations**: **Plugin Setting**, **Link to Home Page** or **Skip**, for languages the page has no translation in.
* A **Caret** section, and on the Style tab **Links**, **Flag**, **Current Language**, **Items**, **Frame**, **Dropdown**, **Sticky Header** and **Transparent Header** sections.

The element is described in full here:

{% content-ref url="../../../translation/adding-a-language-switcher.md" %}
[adding-a-language-switcher.md](../../../translation/adding-a-language-switcher.md)
{% endcontent-ref %}

***

### My Account

A link to the WooCommerce account page, with an icon.

{% tabs %}
{% tab title="Content" %}
* **Guest Label**: the text for visitors who aren't logged in, *Login or Register* by default.
* **Customer Label**: the text for logged-in customers, *My Account* by default. `{name}` prints the customer's first name.
* **Label Visible On** (**Responsive** section): hides the label on a device while the icon still shows.
{% endtab %}

{% tab title="Style" %}
* **Icon** section: **Icon**, **Avatar** (logged-in customers see their profile picture in place of the icon), **Icon Size**, **Icon Gap** and **Icon Color** (**Normal** and **Hover**).
* **Label** section: **Apply Link Style** and **Label Color** (**Normal** and **Hover**).
* **Sticky Header** and **Transparent Header** sections: **Icon Color** and **Label Color**. The transparent ones start white.
{% endtab %}
{% endtabs %}

***

### Cart Totals

The cart's amount as text.

* **Amount**: **Cart Total** (the default), **Cart Subtotal** or **Cart Total Excluding Tax**.
* **Label**: text before the amount, for example *Total:*.
* **Hide when Empty**: hides the element while the cart is empty.

***

### Cart

A cart icon with the number of items. A click opens the mini cart or goes to the cart page.

{% tabs %}
{% tab title="Content" %}
**Content** section:

* **Label**: optional text beside the icon.
* **Hide when Empty**: hides the element while the cart is empty.
* **Badge**: the number of items on the icon. On by default.
* **Click**: **Opens the Mini Cart** (the default) or **Goes to the Cart Page**.

**Popup** section, shown when **Click** opens the mini cart and the mini cart's **Type** is **Popup**:

* **Shows On**: **Click** (the default) or **Hover**.
* **Alignment**: **Left**, **Center** or **Right** of the cart.

Whether the mini cart is a drawer or a popup is set in **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Mini Cart**. See [Mini Cart](../../../post-types/woocommerce/general-settings/mini-cart.md).
{% endtab %}

{% tab title="Style" %}
* **Icon** section: **Icon**, a shopping bag by default with other bags, a cart and a basket suggested, then **Icon Size** and **Icon Color** (**Normal** and **Hover**).
* **Label** section: **Label Color**.
* **Badge** section: **Background** and **Text**. While **Text** is empty, the number is white, or black on a light background.
* **Sticky Header** and **Transparent Header** sections: the icon's and the label's colors for that state. The transparent ones start white.
{% endtab %}
{% endtabs %}

***

### Wishlist

A link to the **Wishlist Page**, with the number of saved products on its icon, as the **Cart** counts the cart's items. It needs Kalium's wishlist turned on and a **Wishlist Page** picked, both in **Kalium** -> **Settings** -> **Shop**. See [Wishlist](../../../post-types/woocommerce/general-settings/wishlist.md).

{% tabs %}
{% tab title="Content" %}
* **Label**: optional text beside the icon.
* **Hide when Empty**: hides the element while the wishlist is empty.
* **Badge**: the number of saved products on the icon. On by default.
{% endtab %}

{% tab title="Style" %}
* **Icon** section: **Icon**, a heart outline by default with a filled heart and two stars suggested, then **Icon Size** and **Icon Color** (**Normal** and **Hover**).
* **Label** section: **Label Color** (**Normal** and **Hover**).
* **Badge** section: **Background** and **Text**. While **Text** is empty, the number is white, or black on a light background.
* **Sticky Header** and **Transparent Header** sections: the icon's and the label's colors for that state. The transparent ones start white.
{% endtab %}
{% endtabs %}

With **Available To** set to **Logged-in Users**, guests don't see the link.

***

### Compare

A link to the product comparison, with the number of marked products on its icon. It needs **Compare** turned on in **Kalium** -> **Settings** -> **Shop**. See [Compare](../../../post-types/woocommerce/general-settings/compare.md).

{% tabs %}
{% tab title="Content" %}
* **Label**: optional text beside the icon.
* **Hide when Empty**: hides the element while no product is marked.
* **Badge**: the number of marked products on the icon. On by default.
* **Opens**: what a click does. **Comparison** (the default) opens the comparison, in its dialog or on the **Compare Page**. **Bar** shows the bar at the bottom of the window, and a second click hides it.
{% endtab %}

{% tab title="Style" %}
* **Icon** section: **Icon**, two arrows by default with a refresh icon suggested, then **Icon Size** and **Icon Color** (**Normal** and **Hover**).
* **Label** section: **Label Color** (**Normal** and **Hover**).
* **Badge** section: **Background** and **Text**. While **Text** is empty, the number is white, or black on a light background.
* **Sticky Header** and **Transparent Header** sections: the icon's and the label's colors for that state. The transparent ones start white.
{% endtab %}
{% endtabs %}

With **Opens** set to **Bar**:

* **The link shows the bar on any page**, the cart and the checkout included.
* **A hidden bar stays hidden for the visit**, until the visitor clicks the link again or marks another product.
* **With no product marked**, there is no bar. A click opens the comparison, which says there are no products to compare.

***

### Core elements in a header

The Core elements work as described on [Elements](../../../builder/elements.md#core-elements), with these differences in a header:

* **Search** starts with **Display** set to **Icon**: the search field opens when the icon is clicked. In the footer and the menu panels it starts as **Field**.
* **Social Icons** shows 24 as its **Gap** placeholder, the header's spacing between items.
* **Button**, **Breadcrumb**, **Search** and **Social Icons** add **Sticky Header** and **Transparent Header** sections, like the header's own elements.
* **Heading**, **Text**, **Image**, **Date**, **Section** and **Group** work as they do everywhere.

***

### Sticky Header and Transparent Header sections

Most header elements, and the header's rows, have a **Sticky Header** and a **Transparent Header** section on their Style tab. The Logo also has them on its Content tab, for its images. They hold the colors, and for the Logo the image and width, that the element takes in that state.

* **They show only while that header's Sticky Header or Transparent Header is switched on.**
* **They show only in the header.** The same element in the footer or a panel has none.
* **An empty sticky color** keeps the element's normal one.
* **The transparent colors** of the Logo's title and tagline, the Menu's links, the Menu Trigger, My Account, Cart, Wishlist and Compare start white, for a header laid over a dark image.

{% content-ref url="../sticky-header.md" %}
[sticky-header.md](../sticky-header.md)
{% endcontent-ref %}

{% content-ref url="../transparent-header.md" %}
[transparent-header.md](../transparent-header.md)
{% endcontent-ref %}

***

### The same elements in the footer and the panels

The footer and the menu panels offer the header's elements, with a few differences:

* **No Menu Trigger.** A trigger in a panel would point at the panel it sits in.
* **Widget Area** is offered, with a **Widget Area** chooser. See [Elements](../../../builder/elements.md#widget-area).
* **The footer's Menu stays visible** on every device unless you change its **Visible On**, where **Mobile** is the phone width, as for any element.
* **In the mobile menu and the Off-Canvas Side Menu**, elements go inside a **Group**. A Menu there starts vertical, with its submenus as an accordion and an arrow caret, and the Language Switcher starts on the **List** design.
* **No Sticky Header or Transparent Header sections.**

{% content-ref url="../mobile-menu.md" %}
[mobile-menu.md](../mobile-menu.md)
{% endcontent-ref %}

{% content-ref url="../menu-panels.md" %}
[menu-panels.md](../menu-panels.md)
{% endcontent-ref %}
