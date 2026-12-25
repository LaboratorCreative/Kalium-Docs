---
description: Lay out every product's page in the builder, starting from one of four templates, with a sticky summary, a sidebar and layouts for some products only.
---

# Product Page

**Product Page** is the layout every product's page shows in: the gallery, the summary beside it with the price and **Add to Cart**, then the details and related products.

<figure><img src="../../.gitbook/assets/product-page-overview.png" alt="The Product Page section: 1 marks the Product Page Layout card, 2 the builder docked under a product in the preview"><figcaption><p>WooCommerce -> Product Page</p></figcaption></figure>

### Open the Product Page

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Product Page**.
2. Change **Product Page Layout** in the dock under the preview.
3. Click **Publish**.

Click **Show Page in Preview**, the eye icon in the section's title bar, to see one of your latest products that has gallery images. If the builder is new to you, start with [The Builder](../../builder/README.md).

### Templates

The layout starts from one of four templates. **Standard** is the default.

| Template | What it holds |
| --- | --- |
| **Standard** | **Notices**, then the **Product Gallery** in half the row and the summary beside it: **Breadcrumb**, **Product Title** with **Product Navigation** beside it, **Product Rating**, **Short Description**, **Product Price**, **Size Guide**, **Add to Cart**, **Wishlist** and **Compare** side by side, **Product Meta**, **Product Share** and a **WooCommerce Hook**. Below, **Product Details**, **Upsells** and **Related Products**, a group each. |
| **Sidebar** | Standard's content in a column three quarters of the row wide, with **Upsells** and **Related Products** three products a row, and a **Widget Area** in the last quarter. On mobile, the widgets go below. |
| **Wide Gallery** | Standard with a wider gallery, seven of the row's twelve columns, showing the images as **Grid 2**. |
| **Accordion** | Standard with **Product Details** inside the summary as **Accordions**, its **Reviews** hidden, and a **Product Reviews** group where Standard has its tabs. |

On mobile, the gallery and the summary stack, the gallery first.

To switch, click **Templates** in the dock and pick one. A template replaces the whole layout. See [Building a Layout](../../builder/building-a-layout.md).

<figure><img src="../../.gitbook/assets/product-page-templates.png" alt="The dock's Templates tab for the Product Page, showing Standard, Sidebar, Wide Gallery and Accordion"><figcaption><p>Product Page templates</p></figcaption></figure>

Every element of the layout and its options are on [Product Page Elements](product-page-elements.md), and the gallery has a page of its own, [Product Gallery](product-gallery.md).

### The sticky summary

In all four templates, the summary's column is sticky on desktop and tablet: it stays in view, below a sticky header, while a taller gallery scrolls. On mobile it scrolls with the page.

To turn it off:

1. In the dock, click the cog on the summary's column.
2. Open the **Advanced** tab.
3. In **Layout**, pick the desktop device and set **Position** to **Default**.
4. Click **Publish**.

**Position Offset**'s top sets the gap below the header. Any element can be sticky this way. See [Element Settings](../../builder/element-settings.md).

{% hint style="warning" %}
Screenshot needed: open a product with a tall gallery (Wide Gallery template, six images) and scroll halfway down the gallery. Show: the summary column still in view beside the lower gallery images, below the header. Caption: "The summary stays in view beside a long gallery".
{% endhint %}

### Add a sidebar

The product page's sidebar is a **Widget Area** element in a column of the layout. The **Sidebar** template comes with one.

Left on **Default**, it shows the **Single Product** widget area, filled under **Appearance** -> **Widgets**. To show it on the left, drag its column before the content's column. A Widget Area without widgets takes no room. See [Widget Areas](../../general/sidebars/widget-areas.md).

### A layout for some products

A view gives some products a layout of their own, for example the products of one category.

1. Click **Duplicate**, the copy icon in the section's title bar.
2. Enter a **Title** and click **Duplicate**.
3. Set the view's **Display Conditions**. For the products of a category, pick **Current Product** -> **Has** -> **Category**, then the category.
4. Change its layout and click **Publish**.

The section then lists **Default Product Page**, each view with its switch, and **Add Product Page View**. See [Views](../../builder/views.md).

### A product inside another page

WooCommerce's `[product_page]` shortcode shows a product inside a page or a post. It shows in **Default Product Page**'s layout, never a view's, at the width of the place it sits in.

A password protected product shows WordPress's password form in place of the layout.

Next, pick how the product's images show:

{% content-ref url="product-gallery.md" %}
[product-gallery.md](product-gallery.md)
{% endcontent-ref %}
