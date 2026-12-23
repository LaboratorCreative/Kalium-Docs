---
description: >-
  Give your products a size guide you write yourself, opened from a link on the
  product's page, in a popup or an off-canvas panel.
---

# Size Guide

Kalium has size guides of its own, with no plugin. A **Size Guide** link on a product's page opens a chart you write, in a popup or an off-canvas panel. One guide can serve a whole category, so you don't add a chart to each product. This page covers turning them on, making a guide and picking its products, the Customizer's **Size Guide** options, and the places the link can show: above **Add to Cart**, beside the sizes or among the product's tabs.

<figure><img src="../../../.gitbook/assets/size-guide-popup.png" alt="A popup titled Size Guide over a T-shirt's page: a table with the chest, length and sleeve of sizes S to XXL in centimeters and inches, then How to measure, with a drawing of a T-shirt marked A, B and C and a line about each measurement"><figcaption><p>A T-shirt's size guide in a popup</p></figcaption></figure>

***

### Turn on size guides

Size guides are off by default.

1. Go to **Kalium** -> **Settings** -> **Shop**.
2. Turn on **Size Guide**.

The **Shop** section shows while WooCommerce is active, and saves as soon as you change it.

<figure><img src="../../../.gitbook/assets/size-guide-settings.png" alt="The Shop settings with the Wishlist and Compare switches off and the Swatches and Size Guide switches on"><figcaption><p>Kalium -> Settings -> Shop</p></figcaption></figure>

With **Size Guide** off, no product shows its guide. Your guides stay in **Kalium** -> **Template Parts**, where their location reads **Size Guide (Disabled)**, and you can still edit them. The Customizer's **Size Guide** section asks you to turn it on, and the **Size Guide** element and tab are grayed out in the builder.

***

### Make a size guide

A size guide is a Section, one of Kalium's [Template Parts](../../../template-parts/what-are-template-parts.md). A product shows the link once a published guide matches it, and a product without a guide shows nothing.

{% stepper %}
{% step %}
#### Open a new guide

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Size Guide**.
2. Click **Add Size Guide** in the note at the top.

The editor opens in a new tab, with the guide already placed at **Size Guide**.
{% endstep %}

{% step %}
#### Write it

1. Enter a title, such as *T-Shirt Size Guide*. It's only for you: the heading visitors see is the Customizer's **Title**.
2. Add a **Table** block with a row for each size, and put the sizes in the first column. For a row of headings, turn on **Header section** in the block's settings.
3. Type the measurements. Kalium doesn't calculate or convert them: visitors see what you type.
4. Add any text and images, such as a drawing that shows how to measure.
{% endstep %}

{% step %}
#### Pick its products

For every product, skip this step: a guide without conditions shows on every product no other guide matches.

1. Click the Kalium icon at the top right of the editor. The **Section Settings** sidebar opens.
2. Under **Display Conditions**, click **Add Condition**.
3. Set the condition for the products the guide is for:
   * **A category's products:** **Current Post** -> **Has** -> **Term** -> **Product categories**, then the categories. Their subcategories count too.
   * **A brand's or a tag's products:** the same, with **Product brands** or **Product tags**.
   * **Products you choose:** **Singular Content** -> **Is** -> **Custom Post Type Single** -> **Products**, then the products.
{% endstep %}

{% step %}
#### Publish it

Click **Publish**. The products' pages now show the **Size Guide** link above **Add to Cart**.

<figure><img src="../../../.gitbook/assets/size-guide-editor.png" alt="A size guide open in the block editor with the Section Settings sidebar; the table of sizes (1), the Kalium icon (2), a display condition for the Clothing category (3) and Publish (4) are marked"><figcaption><p>A size guide in the block editor</p></figcaption></figure>
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
For a category's products, don't pick **WooCommerce** -> **Product Category Archive**. That's the page that lists the category, so the guide would show on none of its products.
{% endhint %}

Your guides are in **Kalium** -> **Template Parts**, on the **Sections** tab. Any section becomes a size guide once its **Location**, under **Placement**, is **Size Guide** in the **WooCommerce - Single** group. You can also build one with Elementor or WPBakery, as any section. See [Creating a Section](../../../template-parts/creating-template-parts/creating-a-section/README.md).

***

### What a good size guide holds

* **One guide for each kind of product.** T-shirts, pants and shoes aren't measured the same way.
* **Every size you sell**, named as in the product's options.
* **The measurements that decide the fit**, such as the chest and length of a T-shirt. Say whether they're the body's or the product's own, since the two differ.
* **Both centimeters and inches**, if you sell abroad.
* **How to measure**, with a line about each measurement and a drawing.
* **A real table, not a picture of one.** Its text stays readable on a phone, and screen readers can read it out.

***

### One guide for a category, another for the rest

A product shows one guide. A guide whose conditions match the product comes before one without conditions, so leave the guide for the rest without any:

| Guide | Condition |
| --- | --- |
| Shoes | **Current Post** -> **Has** -> **Term** -> **Product categories** -> *Shoes* |
| Every other product | None |

When the conditions of several guides match, the one with the lowest **Priority** shows, and of two with the same number, the newest. The same goes for several guides without conditions. **Priority** is beside the guide's **Location**, under **Placement** in its **Section Settings**. A new guide starts at 10.

To leave some products without a guide, such as gift cards, give the guide for the rest a condition: **Current Post** -> **Has Not** -> **Term** -> **Product categories** -> *Gift Cards*. It then matches the shoes too, so set its **Priority** to 20, and they keep their own guide.

{% content-ref url="../../../template-parts/settings/display-conditions.md" %}
[display-conditions.md](../../../template-parts/settings/display-conditions.md)
{% endcontent-ref %}

***

### Customizer options

Go to **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Size Guide**. The options apply to every guide. While the section is open, the preview opens the guide of the product it shows.

{% tabs %}
{% tab title="General" %}
<figure><img src="../../../.gitbook/assets/size-guide-customizer-general.png" alt="The Size Guide section's General tab: a note with the Template Parts and Add Size Guide links, Open In as two pictures with the popup picked, Max Width at 800px, Title empty and Attribute set to None"><figcaption><p>WooCommerce -> General Settings -> Size Guide</p></figcaption></figure>

* **Open In**: **Popup** (the default) opens the guide in the middle of the screen, **Off-Canvas** in a panel on one side.
* **Side**, for **Off-Canvas**: **Left** or **Right** (the default).
* **Max Width**: 800px by default for the popup and 500px for the panel. Each keeps its own.
* **Title**: the guide's heading, and the text of its link. *Size Guide* when empty.
* **Attribute**: shows the link beside the options of the attribute you pick, such as Size. **None** by default. See [Beside the sizes](#beside-the-sizes).
{% endtab %}

{% tab title="Style" %}
<figure><img src="../../../.gitbook/assets/size-guide-customizer-style.png" alt="The Size Guide section's Style tab with Off-Canvas picked: Separators, Background, Titles and Text on the site's own colors, then Padding, Border, Border Radius, Box Shadow and Offset, all empty"><figcaption><p>WooCommerce -> General Settings -> Size Guide -> Style</p></figcaption></figure>

The same options as the [Mini Cart](mini-cart.md#style)'s, in the same order. All but **Offset** style the popup and the panel alike.

* **Separators**: the color of the line under the title. It starts on the site's **Borders** color.
* **Background**, **Titles** and **Text**: the guide's colors. They start on the site's own.
* **Padding** (per device): the space around the title and around the guide. The **M** Spacing token, 20px, when empty.
* **Border** (per device): a line around the guide, with its style, width and color. None when empty.
* **Border Radius** (per device): rounds the guide's corners. They're square when empty.
* **Box Shadow**: a shadow around the guide. None when empty.
* **Offset** (per device), for **Off-Canvas**: the gap between the panel and the edges of the screen, **Vertical** and **Horizontal**. The popup keeps its own 30px.

On phones the guide fills the screen, so **Offset** and **Border Radius** don't apply there.
{% endtab %}
{% endtabs %}

<figure><img src="../../../.gitbook/assets/size-guide-off-canvas.png" alt="The same size guide in a panel along the right side of the T-shirt's page, with the table, the drawing and the lines on how to measure"><figcaption><p>Open In set to Off-Canvas</p></figcaption></figure>

***

### Where the link shows

#### On the product page

The link is the **Size Guide** element of the product page's layout. All four templates hold it, between **Product Price** and **Add to Cart**, and so does the layout of a site updated from Kalium 4. Its options set the text, the ruler icon and whether it's a link or a button. See [Product Page](../product-page.md#size-guide).

**Catalog Mode** keeps the link.

#### Beside the sizes

To show the link beside the sizes a customer picks from, set the Customizer's **Attribute** to your size attribute. It works beside dropdowns and [Swatches](swatches.md).

<div><figure><img src="../../../.gitbook/assets/size-guide-product-page.png" alt="A T-shirt's summary with the Size Guide link on its own line, between the price and the sizes S to XXL"><figcaption><p>Attribute set to None</p></figcaption></figure> <figure><img src="../../../.gitbook/assets/size-guide-attribute.png" alt="The same summary with the Size Guide link at the end of the row of sizes"><figcaption><p>Attribute set to Size</p></figcaption></figure></div>

* **The list holds the attributes of Products -> Attributes.** One added on a product itself isn't in it.
* **Products without that option show the link where the Size Guide element is.** So does every product in **Catalog Mode**, which hides the options.

#### Among the product's tabs

**Product Details**, the element with the product's tabs, can open the guide too:

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Product Page**.
2. In the dock, click **Add Tab**, the **+** beside **Product Details**.
3. Pick **Size Guide**.
4. Click **Publish**.

<figure><img src="../../../.gitbook/assets/size-guide-add-tab.png" alt="The dock with the plus beside Product Details, marked 1, and the list it opens, with Size Guide, marked 2, and Custom Tab"><figcaption><p>Adding the Size Guide tab</p></figcaption></figure>

A click on the tab opens the guide in its popup or panel, and the tab that was open stays open. **Accordions** work the same way. **Stacked** has no tabs to click, so it shows the link.

<figure><img src="../../../.gitbook/assets/size-guide-tab.png" alt="A product's tabs: Description, open, then Additional information, Reviews and Size Guide"><figcaption><p>Size Guide among the product's tabs</p></figcaption></figure>

The tab's **Title** is its label, the Customizer's **Title** when empty. A product without a guide has no such tab. To keep the tab alone, hide the **Size Guide** element.

***

### How the guide opens

* **On phones**, the popup and the panel fill the screen.
* **To close it**, visitors click its close button or outside it, or press Escape.
* **A Table block wider than the guide scrolls sideways**, and its first column stays in view, so keep the sizes there. With a table of another kind, the whole guide scrolls sideways.
* **Its images and embedded videos load when it opens**, not with the page.

The link shows on a product's own page only, not on product cards or on a product shown inside another page.

***

### Translating a size guide

* **The guide** is a Section, so WPML offers it for translation with your other content.
* **The Customizer's Title** prints in the site's language while it's empty. A title you typed is translated in WPML's **String Translation**.
* **The element's Label and the tab's Title** are builder text. See [Translating header, footer and layout text](../../../translation/translating-with-wpml.md#translating-header-footer-and-layout-text).

***

### Size guide plugins

Kalium doesn't read the charts of other plugins. The createIT Size Guide plugin keeps working and shows its own link. To keep it, leave **Size Guide** off in **Kalium** -> **Settings** -> **Shop**, so products don't show two. To move to Kalium's guides, turn **Size Guide** on, make the plugin's charts as guides, then deactivate the plugin.

***

### Common questions

<details>

<summary>The Size Guide element is grayed out in the builder.</summary>

**Size Guide** is off in **Kalium** -> **Settings** -> **Shop**.

</details>

<details>

<summary>Does Kalium calculate the sizes?</summary>

No. The guide shows what you type. Kalium doesn't work out sizes, turn centimeters into inches or read a product's dimensions.

</details>

<details>

<summary>A product doesn't show the link.</summary>

**Size Guide** is off in **Kalium** -> **Settings** -> **Shop**, no published guide matches the product, or its layout holds neither the **Size Guide** element nor its tab. See [The size guide's link doesn't show](../../../troubleshooting/shop-problems.md#the-size-guides-link-doesnt-show) for what to check, in order.

</details>

<details>

<summary>I made a guide for a category, and none of its products show it.</summary>

Its condition is **WooCommerce** -> **Product Category Archive**, the page that lists the category. Set it to **Current Post** -> **Has** -> **Term** -> **Product categories** instead.

</details>

<details>

<summary>A product shows the wrong guide.</summary>

Several guides match it, and the one with the lowest **Priority** shows. Remove the conditions of the guide for the rest, or give the guide you want a lower number than the others. See [One guide for a category, another for the rest](#one-guide-for-a-category-another-for-the-rest).

</details>

<details>

<summary>Attribute is set to Size, and a product still shows the link above its options.</summary>

Its variations don't use that attribute. In the product's **Product data** -> **Attributes**, the attribute has to come from **Products** -> **Attributes** and have **Used for variations** checked.

</details>

{% content-ref url="../product-page.md" %}
[product-page.md](../product-page.md)
{% endcontent-ref %}

{% content-ref url="../../../template-parts/settings/placement.md" %}
[placement.md](../../../template-parts/settings/placement.md)
{% endcontent-ref %}
