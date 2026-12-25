---
description: >-
  Give your products a size guide you write yourself, opened from a link on the
  product's page, in a popup or an off-canvas panel.
---

# Size Guide

A **Size Guide** link on a product's page opens a chart you write, in a popup or an off-canvas panel. One guide can serve a whole category, so you don't add a chart to each product.

<figure><img src="../../../.gitbook/assets/size-guide-popup.png" alt="A popup titled Size Guide over a T-shirt's page: a table with the chest, length and sleeve of sizes S to XXL in centimeters and inches, then How to measure, with a drawing of a T-shirt marked A, B and C and a line about each measurement"><figcaption><p>A T-shirt's size guide in a popup</p></figcaption></figure>

### Turn on size guides

Turn on **Size Guide** in **Kalium** -> **Settings** -> **Shop** (see [Turn shop features on](README.md#turn-shop-features-on)). A guide is a template part, so **Template Parts** has to be on too, in **Kalium** -> **Settings** -> **Template Parts**.

With **Size Guide** off, no product shows its guide. Your guides stay in **Kalium** -> **Template Parts**, where their location reads **Size Guide (Disabled)**, and you can still edit them.

### Make a size guide

A size guide is a Section, one of Kalium's [Template Parts](../../../template-parts/what-are-template-parts.md). A product shows the link once a published guide matches it.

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
2. Add a **Table** block with a row for each size you sell, named as in the product's options, and put the sizes in the first column. For a row of headings, turn on **Header section** in the block's settings.
3. Type the measurements, and say whether they're the body's or the product's own. Kalium doesn't calculate or convert them: visitors see what you type.
4. Add any text and images, such as a drawing that shows how to measure.

Use a real table rather than a picture of one. Its text stays readable on a phone, and screen readers can read it out.
{% endstep %}

{% step %}
#### Pick its products

A guide without conditions shows on every product no other guide matches. To show it on some products only:

1. Click the Kalium icon at the top right of the editor. The **Section Settings** sidebar opens.
2. Under **Display Conditions**, click **Add Condition**.
3. Set the condition:

| Products | Condition |
| --- | --- |
| A category's, a tag's or a brand's | **Current Product** -> **Has** -> **Category**, **Tag** or **Brand**. Subcategories count too |
| Products you choose | **Singular Content** -> **Is** -> **Custom Post Type Single** -> **Products**, then the products |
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

Your guides are in **Kalium** -> **Template Parts**, on the **Sections** tab. Any section becomes a size guide once its **Location**, under **Placement**, is **Size Guide** in the **WooCommerce - Single** group, so you can also build one with Elementor or WPBakery. See [Creating a Section](../../../template-parts/creating-template-parts/creating-a-section/README.md), and [Display Conditions](../../../builder/display-conditions.md) for building a rule.

### One guide for a category, another for the rest

A product shows one guide. A guide whose conditions match the product comes before one without conditions, so leave the guide for the rest without any:

| Guide | Condition |
| --- | --- |
| Shoes | **Current Product** -> **Has** -> **Category** -> *Shoes* |
| Every other product | None |

When the conditions of several guides match, the one with the lowest **Priority** shows, and of two with the same number, the newest. The same goes for several guides without conditions. **Priority** is beside the guide's **Location**, and a new guide starts at 10.

To leave some products without a guide, such as gift cards, give the guide for the rest a condition: **Current Product** -> **Has Not** -> **Category** -> *Gift Cards*. It then matches the shoes too, so set its **Priority** to 20, and they keep their own guide.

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

All but **Offset** style the popup and the panel alike.

* **Separators**: the color of the line under the title. It starts on the site's **Borders** color.
* **Background**, **Titles** and **Text**: the guide's colors. They start on the site's own.
* **Padding** (per device): the space around the title and around the guide. The **M** Spacing token, 20px, when empty.
* **Border** (per device): a line around the guide. None when empty.
* **Border Radius** (per device): rounds the guide's corners. They're square when empty.
* **Box Shadow**: none when empty.
* **Offset** (per device), for **Off-Canvas**: the gap between the panel and the edges of the screen, **Vertical** and **Horizontal**. The popup keeps its own 30px.

On phones the guide fills the screen, so **Offset** and **Border Radius** don't apply there.
{% endtab %}
{% endtabs %}

<figure><img src="../../../.gitbook/assets/size-guide-off-canvas.png" alt="The same size guide in a panel along the right side of the T-shirt's page, with the table, the drawing and the lines on how to measure"><figcaption><p>Open In set to Off-Canvas</p></figcaption></figure>

Visitors close the guide with its close button, a click outside it or Escape. A **Table** block wider than the guide scrolls sideways with its first column in view, which is why the sizes go there.

### Where the link shows

The link shows on a product's own page only, in one of three places. **Catalog Mode** keeps it.

#### On the product page

The link is the **Size Guide** element of the product page's layout. All four templates hold it, between **Product Price** and **Add to Cart**. Its options:

* **Label**: the link's text. When empty, the Customizer's **Title**.
* **Icon**: a ruler before the text. On by default.
* **Display**: **Link** (the default) or **Button**. For a button, **Size**, **Border**, **Box Shadow** and **Effects** on the **Advanced** tab change the button itself, so a **Width** of 100% makes it fill its row.

A product without a guide shows nothing there.

#### Beside the sizes

To show the link beside the sizes a customer picks from, set the Customizer's **Attribute** to your size attribute. It works beside dropdowns and [Swatches](swatches.md).

<div><figure><img src="../../../.gitbook/assets/size-guide-product-page.png" alt="A T-shirt's summary with the Size Guide link on its own line, between the price and the sizes S to XXL"><figcaption><p>Attribute set to None</p></figcaption></figure> <figure><img src="../../../.gitbook/assets/size-guide-attribute.png" alt="The same summary with the Size Guide link at the end of the row of sizes"><figcaption><p>Attribute set to Size</p></figcaption></figure></div>

The list holds the attributes of **Products** -> **Attributes**, not one added on a product itself. A product whose variations don't use that attribute shows the link where the **Size Guide** element is, and so does every product in **Catalog Mode**, which hides the options.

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

### Translating a size guide

The guide is a Section, so WPML offers it for translation with your other content. The Customizer's **Title** prints in the site's language while it's empty, and a title you typed is translated in WPML's **String Translation**. The element's **Label** and the tab's **Title** are builder text: see [Translating Builder Text](../../../translation/translating-builder-text.md).

### Size guide plugins

Kalium doesn't read the charts of other plugins. To keep a size guide plugin, leave **Size Guide** off, so products don't show two links. To move to Kalium's guides, turn **Size Guide** on, make the plugin's charts as guides, then deactivate the plugin.

Next, [Product Videos](product-videos.md) puts videos in a product's gallery, next to its images.
