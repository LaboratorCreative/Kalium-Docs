---
description: >-
  The settings every builder element shares: spacing, size, border, Sticky
  position, Effects, device visibility, Show When conditions and Custom CSS.
---

# Element Settings

This page covers the settings that come with almost every element in the builder, whatever it shows: how the settings panel is laid out, which settings you can set per device, and how Sticky, Effects and Show When work. An element's own options are on [Elements](elements.md).

<figure><img src="../.gitbook/assets/element-settings-sticky.png" alt="The Archive Title element's settings on the Advanced tab, with the Layout section open and Position set to Sticky"><figcaption><p>Element settings, Advanced tab -> Layout</p></figcaption></figure>

***

### How the settings are laid out

Click an element's name in the builder to open its settings, or the cog on the title bar of a row, column or group. See [How the Builder Works](README.md) for the builder itself.

The settings sit on up to three tabs, always in this order:

* **Content**: what the element shows. Its last section, **Responsive**, holds **Visible On**.
* **Style**: the element's own colors and sizes.
* **Advanced**: the shared settings on this page.

A tab shows only when the element has settings on it. An element with settings on one tab shows no tabs at all. Each tab is split into sections, and one section is open at a time.

* **A dot** on a tab or a section marks changed values.
* **Revert All Values**, the undo button beside a changed section's name, sets every setting in that section back to its default.
* **Restore default**, beside a setting's name, resets that setting alone.
* **Per device:** a setting with **Desktop**, **Tablet** and **Mobile** icons beside its name keeps a value for each device, and a device left empty takes the value of the next larger one. Below, these settings are marked *(per device)*. See [Responsive editing](README.md#responsive-editing).
* **Use a token:** the hexagon button beside **Margin**, **Padding**, **Border Radius**, **Box Shadow** and the Hover **Duration** swaps the field for a list of style tokens, and the setting then follows that token. See [Settings That Follow a Token](../styling/style-tokens/settings-that-follow-a-token.md).

***

### The Advanced tab

The Advanced tab holds the same sections on almost every element, in this order: **Layout**, **Size**, **Border**, **Box Shadow**, **Text**, **Effects**, **Display Conditions** and **Custom CSS**. An element of a product card adds **Visibility** after **Effects**.

A few elements carry less:

* **Query** (inside a Posts Loop) and the Post Image's parts have no Advanced tab. They print nothing of their own.
* Product Details' **Description**, **Additional Information**, **Reviews** and **Size Guide** tabs carry only **Display Conditions**. A **Custom Tab** has a Group's Advanced tab.
* The Overlay's **Content** slot carries only **Display Conditions** and **Custom CSS**.
* The Overlay's **Layer** has no **Layout** or **Size**, and its **Effects** have no Hover tab.

An element shown as a button applies its **Size**, **Border**, **Box Shadow** and **Effects** to the button itself. That's **Add to Cart**, **Buy Now**, **Wishlist**, **Compare**, **Read More** and **Category Button** with **Display Type** set to **Button**, and **Size Guide** with **Display** set to **Button**. A **Width** of 100% makes the button fill its row, and a button wider or taller than its label keeps the label centered, or on the side its **Text Align** sets. Shown as a link, the same settings apply to the element around the link.

#### Layout

* **Margin** (per device): the space outside the element, per side.
* **Padding** (per device): the space inside the element, per side.
* **Position** (per device): **Default**, **Absolute**, **Relative** or **Sticky**. See [Sticky position](element-settings.md#sticky-position) below.
* **Position Offset** (per device): the distance from each side, for **Absolute** and **Sticky**. It shows only with one of those two.
* **Z-Index**: which element sits on top where two overlap. It shows for **Absolute**, **Relative** and **Sticky**.
* **Overflow**: **Default**, **Auto**, **Visible**, **Scroll**, **Hidden**, **Hidden X** or **Hidden Y**. It decides what happens to content larger than the element.
* **CSS Classes**: class names added to the element, separated by spaces, for your own CSS.

**Absolute** takes the element out of the flow and places it by its **Position Offset**, against the nearest element around it that has a position of its own, for example a column set to **Relative**.

#### Size

**Min Width**, **Width**, **Max Width**, **Min Height**, **Height** and **Max Height**, all per device. Each takes a number and a unit.

#### Border

* **Border**: width, style and color, for all four sides at once or for each side.
* **Border Radius**: the roundness of each corner. The corners are linked until you unlink them.

#### Box Shadow

* **Box Shadow**: **X**, **Y**, **Blur**, **Spread** and a color, with an **Inset** option for a shadow inside the element.

#### Text

* **Typography** (per device): the font settings of **Appearance** -> **Customize** -> **Styling** -> **Typography**, for the element's text. The font list groups **Theme Fonts**, **WP Fonts** and **System Fonts**. A font you pick here loads on the page with the element.
* **Text Shadow**: **X**, **Y**, **Blur** and a color.
* **Text Align** (per device): **Default**, **Left**, **Center** or **Right**. In a button wider than its label, it moves the label to that side.
* **Text Wrap** (per device): **Default**, **Wrap**, **No Wrap**, **Balance** or **Pretty**. **Balance** evens out line lengths, for headings. **Pretty** avoids a single word on the last line, for paragraphs.

#### Effects

**Effects** filter, move, rotate, scale and skew an element, at rest and on hover. Its **Normal** and **Hover** tabs each hold three fields:

* **Filter**: changes the element itself. Its **Adjust** tab holds **Blur**, **Brightness**, **Contrast**, **Saturate** and **Opacity**, and its **Color** tab **Grayscale**, **Sepia**, **Hue** and **Invert**.
* **Backdrop Filter**: the same functions, applied to what shows through the element. It works only where the element's background is see-through.
* **Transform**: moves the element without moving anything around it. Its tabs are **Move** (**Move X**, **Move Y**), **Rotate** (**Rotate**, **Rotate X**, **Rotate Y**, **Perspective**), **Scale** (**Scale**, **Scale X**, **Scale Y**), **Skew** (**Skew X**, **Skew Y**) and **Origin** (**Origin X**, **Origin Y**).

The **Hover** tab adds **Duration**, the time the change takes, on the **Base** duration token by default.

* Each field reads what's set, such as *Blur 10px · Saturate 150%*, and opens a slider for each function.
* **Scale** is a factor: **1** leaves the size as it is. The slider runs from 0 to 2, and typing reaches -5 to 5, so **Scale X** at **-1** mirrors the element.
* **Perspective** gives **Rotate X** and **Rotate Y** their depth. On its own it changes nothing.
* **Origin** is the point the element rotates, scales and skews around, in percent of its size. It's the center by default.
* A Hover **Transform** stays still for visitors whose device asks for reduced motion.
* While any effect applies, elements set to **Absolute** inside the element, and dropdowns such as a menu's, are placed against it.

Effects aren't set per device.

#### Display Conditions

**Show When** decides on which pages the element shows. See [Show When](element-settings.md#show-when) below.

#### Custom CSS

**Add Your Own Custom CSS** takes CSS rules for this element. Write whole rules, selector included. `:self` stands for the element's own selector:

```css
:self {
	border-left: 3px solid currentColor;
}

:self a:hover {
	text-decoration: underline;
}
```

{% hint style="warning" %}
A rule without `:self` isn't limited to the element. It applies to the whole page, as any CSS does.
{% endhint %}

***

### Sticky position

**Sticky** keeps an element in view while the page scrolls, below the sticky header when the header has one. You can pick it on any element that has a **Position** setting.

1. Click the element to open its settings.
2. Open the **Advanced** tab.
3. Open the **Layout** section.
4. Beside **Position**, click the icon of the largest device the element should stick on, usually **Desktop**.
5. Set **Position** to **Sticky**.
6. Optional: in **Position Offset**, set the top to change the gap below the header.
7. Optional: to stop it sticking on a smaller device, click that device's icon and set **Position** to **Default**.
8. Click **Publish**.

How it behaves:

* **It sticks from the device you pick it on down to smaller ones**, until a device is set to something else.
* **The gap below the header** is the top of **Position Offset**. While the top is empty, the gap is the **M** Spacing token, 1.25rem by default.
* **It moves only inside what holds it.** An element in a column stops at the end of its column, and a column stops at the end of its row. A sticky element needs a container taller than itself, such as a sidebar column beside long content.
* **A sticky column stops stretching** to its row's height, which leaves it room to move.
* **Z-Index** shows with **Sticky**. Raise it if other content scrolls over the element.
* **An Overflow** other than **Default** or **Visible** on a container around the element keeps it from sticking.

The Product Page's templates use **Sticky** to keep the product summary beside the gallery.

***

### Visibility per device

**Visible On**, in the **Content** tab's **Responsive** section, has **Desktop**, **Tablet** and **Mobile** buttons, all on by default. Turn one off to hide the element on that device. A header Menu is the exception: its **Mobile** starts off and means below the mobile menu's breakpoint (see [Menu](../general/header/header-layout/menu.md)).

* **Visible On** hides the element with CSS. Its markup stays on the page.
* **Hide**, in the header of an element's settings in the builder, hides it on every device, and the page doesn't print it at all.
* **Show When** leaves the element out where its rules don't match (see below).

The elements of a product card also have a **Visibility** section on the Advanced tab: **Visibility** (per device) is **Always**, **Hover** or **Hidden**, with a **Hover Animation**, **Animation Duration** and **Animation Delay** for **Hover**. See [Product Card](../post-types/woocommerce/product-catalog/product-card.md).

***

### Show When

**Show When**, in the Advanced tab's **Display Conditions** section, shows the element only where its rules match. It uses the same rules as a template part's Display Conditions.

1. Click the element to open its settings.
2. Open the **Advanced** tab.
3. Open the **Display Conditions** section.
4. Under **Show When**, click **Add Condition**.
5. In the first field, pick a group, for example **General Page**.
6. In the second, pick **Is** or **Is Not**. Some rules offer other choices, such as **Has** or **At Least**, once the third field is set.
7. In the third, pick what to match, for example **Front Page**. Some choices add a field for a value, such as a page or a user role.
8. To add another rule, click **Add Condition** again, then set **AND** or **OR** on the new rule.
9. Click **Publish**.

How the rules combine:

* **No rules:** the element always shows.
* **AND** ties a rule to the one before it. **OR** starts another set. The element shows when every rule of any one set matches.

The rule groups are **General Page**, **Archive**, **Taxonomy**, **Singular Content**, **Current Post**, **Current Product**, **User**, **WooCommerce**, **Date & Time** and **Custom Condition**. Each choice is described on the template parts page:

{% content-ref url="../template-parts/settings/display-conditions.md" %}
[display-conditions.md](../template-parts/settings/display-conditions.md)
{% endcontent-ref %}

Things to know:

* **Current Post** reads the post the element shows: each post of a card, or the page's own post on a single page. In a header or footer on an archive page, it reads one of the listed posts, so use **Archive** or **Taxonomy** rules there.
* **Current Product** reads the product the element shows: each product of a card, or the page's own on a product page. On any other page, and in the header and footer of the shop's lists, its rules don't match.
* **An element with rules** shows a funnel beside its name in the builder, with the tooltip "Has display conditions". The preview leaves the element out wherever its rules don't match.
* **Rules leave out the element's markup, not its styles**, so a card keeps its look on the posts that show the element.
* **The Section element** also has **Respect Its Conditions**, which applies the section's own Display Conditions. See [Elements](elements.md#section).

***

### Settings some elements add

These sections aren't on every element. They're described with the elements that carry them.

* **Direction**, **Horizontal Alignment**, **Vertical Alignment**, **Gap** and **Order**, in the **Content** section of rows, columns and groups. See [Group](elements.md#group).
* **Background** (per device), in the **Style** tab of rows, columns and groups in most builders, and of a few elements such as **Breadcrumb**. It's the same background field as **Styling** -> **Colors** -> **Site Background**: a color, a gradient or an image.
* **Sticky Header** and **Transparent Header** sections, in the **Style** tab of most header elements, such as **Button** and **Search**, when they sit in a header row. They show while that header's sticky or transparent header is on. See [Header Elements](../general/header/header-layout/elements.md).
* **Visibility** and **Placement**, on the elements of a product card. See [Product Card](../post-types/woocommerce/product-catalog/product-card.md).
