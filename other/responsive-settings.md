---
description: >-
  How to set a different value for desktop, tablet and mobile, and why a site
  can look fine on a computer but wrong on a phone.
---

# Responsive Settings

Your site reflows to fit whatever screen it's viewed on, but a layout that fits a phone can still look wrong on it. This page covers the settings that hold a value per device, and where to change columns, text size, visibility and the mobile menu for phones and tablets.

Many Kalium settings can hold a different value per device. A heading that's 48px on a desktop can be 28px on a phone. A grid that's four columns wide can be one.

***

### Setting a different value per device

Look for the small **device icon** beside a setting's name. Where it appears, the setting is responsive.

1. Find the setting, for example a font size, a gap or a column count.
2. Pick the device: click the device icon beside the setting, or a device button at the bottom of the Customizer.
3. Set the value for that device.
4. Click **Publish**.

<figure><img src="../.gitbook/assets/responsive-settings-columns-mobile.png" alt="The Products Loop element's Columns setting with its device icon open on Mobile, marked 2, and the Customizer's device buttons at the bottom of the panel, also marked 2, with the preview on Mobile"><figcaption><p>Columns per device, in the builder and at the bottom of the Customizer</p></figcaption></figure>

Picking a device in one place switches it in the other, and in the preview. The devices cover these widths:

* **Desktop** values apply on every screen, unless you set a value for a smaller device.
* **Tablet** values apply on screens up to 992px wide.
* **Mobile** values apply on screens up to 768px wide.

**A device with no value set inherits from the next size up.** So a value set for desktop applies to tablet and mobile until you give those their own, and a tablet value also reaches phones. Change only the sizes that need it.

The builder works the same way. See [Responsive editing](../builder/README.md#responsive-editing).

{% hint style="info" %}
Getting this wrong is the most common cause of "it looks fine on my computer but broken on my phone". Before assuming something is a bug, check whether the setting has a device icon and what the mobile value is.
{% endhint %}

***

### Changing the number of columns on mobile

Lists of posts and products are laid out in the builder, and their **Columns** setting is on the list's element. It holds a value per device, from 1 to 6.

{% tabs %}
{% tab title="Blog, search and custom post type archives" %}
The **Posts Loop** element of the layout, for example in **Appearance** -> **Customize** -> **Blog** -> **Archive Page**. A new Posts Loop has 3 columns on desktop, 2 on tablet and 1 on mobile. See [Archive Page](../post-types/blog/archive-page.md#posts-loop).
{% endtab %}

{% tab title="Shop" %}
The **Products Loop** element in **Appearance** -> **Customize** -> **WooCommerce** -> **Product Catalog**. If the page has a **Columns Switcher**, a customer's pick there overrides the desktop **Columns** for that customer. See [Products Loop](../post-types/woocommerce/product-catalog/README.md#products-loop).
{% endtab %}

{% tab title="Portfolio" %}
**Columns** under **Grid Options** in **Appearance** -> **Customize** -> **Portfolio** -> **Portfolio Page**. See [Portfolio Page](../post-types/portfolio/portfolio-page.md).
{% endtab %}
{% endtabs %}

To change an element's columns per device:

1. Open the layout, for example **Blog** -> **Archive Page**.
2. In the dock, click the cog on the **Posts Loop**'s title bar.
3. Pick **Mobile** with the device icon beside **Columns**.
4. Set **Columns** to 1.
5. Click **Publish**.

One column is usually right for phones. Two can work for a product grid if the images are simple.

***

### Changing text size on mobile

1. Go to **Appearance** -> **Customize** -> **Styling** -> **Typography**.
2. Click the setting's field, for example **H1**.
3. Pick **Mobile** in the setting's label.
4. Set the size.
5. Click **Publish**.

Phones get their own size and your desktop layout is untouched.

Headings are the usual culprit. A 56px display heading that looks striking on a desktop is overwhelming on a phone, where 28 to 32px is more typical.

{% content-ref url="../styling/typography.md" %}
[typography.md](../styling/typography.md)
{% endcontent-ref %}

A builder element's own **Typography** setting holds values per device too. See [Element Settings](../builder/element-settings.md).

***

### Hiding something on mobile

Several places list the three devices, so you can turn one off:

* **Builder elements**: **Visible On**, in the **Content** tab's **Responsive** section. See [Element Settings](../builder/element-settings.md).
* **The sticky header**: **Enable On**, in a header's **Sticky Header** settings. See [Sticky Header](../general/header/sticky-header.md).
* **The transparent header**: **Enable On**, in a header's **Transparent Header** settings. See [Transparent Header](../general/header/transparent-header.md).
* **Template parts**: **Visibility**, in a part's Container Settings. See [Container Settings](../template-parts/settings/container-settings.md).

Where no such control exists, a CSS snippet with a media query will do it.

***

### When the mobile menu takes over

**Breakpoint**, in **Appearance** -> **Customize** -> **Header** -> **Global Header** -> **Mobile Menu**, sets the screen width at and below which the mobile menu replaces the header. It's 768px by default.

Raise it if your menu has many items and starts wrapping on tablets. Lower it if you have few items and want the full menu on smaller screens.

**Visible On** and column widths in the builder use fixed widths. **Mobile** is narrower than 768px, and **Desktop** starts at a width that depends on what you build:

| Where | Desktop starts at |
| --- | --- |
| A page's layout: blog, shop, pages, search and custom post types | 992px |
| Headers, footers, menu panels and cards | 1200px |

**Tablet** is everything between the two. These widths don't follow **Breakpoint**, so changing it doesn't move where an element hidden on **Mobile** disappears.

{% content-ref url="../general/header/mobile-menu.md" %}
[mobile-menu.md](../general/header/mobile-menu.md)
{% endcontent-ref %}

***

### Making images fit better on mobile

When a grid reflows to one column, images with different shapes can make the page look untidy: one portrait, one landscape, one square.

Set an **Aspect Ratio** on the card's **Post Image** element. Every image is then shown in the same shape, and the grid stays even at any width. **Aspect Ratio** holds a value per device too. See [Post Card](../post-types/blog/post-card.md).

***

### Checking your work

The Customizer has device preview buttons at the bottom of the panel, for desktop, tablet and mobile. They're the quickest way to check a change without leaving the screen.

They're a preview, not a real phone. Before launching, open the site on an actual device: real phones have different fonts, a different scrollbar and a browser bar that takes up space.

***

### When something is wrong on mobile only

Problems that only appear on phones (content hidden behind the header, sideways scrolling, hover effects that don't work) have their own article:

{% content-ref url="../troubleshooting/mobile-problems.md" %}
[mobile-problems.md](../troubleshooting/mobile-problems.md)
{% endcontent-ref %}
