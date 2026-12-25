---
description: >-
  The settings every builder element shares: spacing, size, border, text,
  Effects, Sticky position, Visible On, Show When and Custom CSS.
---

# Element Settings

Almost every element, whatever it shows, comes with the same settings for spacing, size, borders, effects and visibility. Click an element's name in the builder to open them, or the cog on the title bar of a row, column or group.

<figure><img src="../.gitbook/assets/element-settings-sticky.png" alt="The Archive Title element's settings on the Advanced tab, with the Layout section open and Position set to Sticky"><figcaption><p>Element settings, Advanced tab -> Layout</p></figcaption></figure>

### The tabs

* **Content**: what the element shows. Its last section, **Responsive**, holds **Visible On**.
* **Style**: the element's own colors and sizes.
* **Advanced**: the shared settings below.

A tab shows only when the element has settings on it. Each tab is split into sections, and one is open at a time.

* A dot on a tab or a section marks changed values.
* **Revert All Values**, beside a changed section's name, sets the whole section back to its defaults. **Restore default**, beside a setting's name, resets that setting alone.
* A setting with **Desktop**, **Tablet** and **Mobile** icons keeps a value per device, marked *(per device)* below. A device left empty takes the larger device's value. See [Responsive Settings](../other/responsive-settings.md).
* The hexagon button beside a spacing, radius, shadow or duration setting, such as **Margin**, **Gap** or **Border Radius**, swaps the field for a list of style tokens, and the setting then follows the token. See [Style Tokens](../styling/style-tokens/README.md).

### The Advanced tab

Its sections come in this order: **Layout**, **Size**, **Border**, **Box Shadow**, **Text**, **Effects**, **Display Conditions** and **Custom CSS**. A few parts carry fewer, such as a Posts Loop's **Query**, which prints nothing of its own.

#### Layout

* **Margin** (per device): the space outside the element, per side.
* **Padding** (per device): the space inside the element, per side.
* **Position** (per device): **Default**, **Absolute**, **Relative** or **Sticky**. **Absolute** takes the element out of the flow and places it against the nearest element around it that has a position of its own, such as a column set to **Relative**. For **Sticky**, see [Sticky position](#sticky-position).
* **Position Offset** (per device, shown for **Absolute** and **Sticky**): the distance from each side.
* **Z-Index** (shown for every position but **Default**): which element sits on top where two overlap.
* **Overflow**: **Default**, **Auto**, **Visible**, **Scroll**, **Hidden**, **Hidden X** or **Hidden Y**.
* **CSS Classes**: class names for your own CSS, separated by spaces.

#### Size

**Min Width**, **Width**, **Max Width**, **Min Height**, **Height** and **Max Height**, all per device, each a number and a unit.

#### Border and Box Shadow

* **Border**: width, style and color, for all four sides at once or for each side.
* **Border Radius**: the roundness of each corner.
* **Box Shadow**: **X**, **Y**, **Blur**, **Spread** and a color, with **Inset** for a shadow inside the element.

An element shown as a button, such as **Add to Cart** or **Read More**, applies its **Size**, **Border**, **Box Shadow** and **Effects** to the button itself. A **Width** of 100% makes the button fill its row.

#### Text

* **Typography** (per device): the font settings you know from [Typography](../styling/typography.md), for this element's text.
* **Text Shadow**: **X**, **Y**, **Blur** and a color.
* **Text Align** (per device): **Default**, **Left**, **Center** or **Right**.
* **Text Wrap** (per device): **Default**, **Wrap**, **No Wrap**, **Balance** or **Pretty**. **Balance** evens out line lengths, for headings. **Pretty** avoids a single word on the last line, for paragraphs.

#### Effects

**Effects** filter, move, rotate, scale and skew an element, at rest (**Normal**) and on hover (**Hover**). Each tab holds three fields:

* **Filter** changes the element itself. Its **Adjust** tab holds **Blur**, **Brightness**, **Contrast**, **Saturate** and **Opacity**, and its **Color** tab **Grayscale**, **Sepia**, **Hue** and **Invert**.
* **Backdrop Filter** applies the same functions to what shows through the element. It needs a see-through background.
* **Transform** moves the element without moving anything around it. Its tabs are **Move**, **Rotate**, **Scale**, **Skew** and **Origin**.

The **Hover** tab adds **Duration**, the time the change takes.

* **Scale** is a factor: 1 leaves the size as it is, and a **Scale X** of -1 mirrors the element.
* **Perspective**, on the **Rotate** tab, gives **Rotate X** and **Rotate Y** their depth. Alone it changes nothing.
* **Origin** is the point the element turns and scales around, the center by default.
* While an effect applies, elements set to **Absolute** inside the element, and dropdowns such as a menu's, are placed against it.

Effects aren't set per device, and a Hover **Transform** stays still for visitors who ask for reduced motion.

{% hint style="warning" %}
Screenshot needed: open any element's Advanced tab, open Effects, and on the Normal tab click Filter and set Blur and Saturate. Show: the Effects section with its Normal and Hover tabs, the Filter field reading its summary, and the open panel with the Adjust and Color tabs and sliders. Caption: "Advanced tab -> Effects".
{% endhint %}

#### Custom CSS

**Add Your Own Custom CSS** takes whole CSS rules, selector included. `:self` stands for the element's own selector:

```css
:self {
	border-left: 3px solid currentColor;
}

:self a:hover {
	text-decoration: underline;
}
```

A rule without `:self` isn't limited to the element. It applies to the whole page.

### Sticky position

**Sticky** keeps an element in view while the page scrolls, below the sticky header when the header has one.

1. Open the element's settings, then the **Advanced** tab and its **Layout** section.
2. Beside **Position**, click the icon of the largest device the element should stick on, usually **Desktop**.
3. Set **Position** to **Sticky**.
4. To stop it sticking on a smaller device, click that device's icon and set **Position** to **Default**.
5. Click **Publish**.

The element moves only inside what holds it, so it needs a container taller than itself: a sidebar column beside long content, or the product summary beside a tall gallery. The gap below the header is the top of **Position Offset**, and the **M** spacing token while that's empty. An **Overflow** other than **Default** or **Visible** on a container around the element keeps it from sticking.

### Show or hide an element

Three settings decide whether an element shows, and they do different things:

| Setting | Where | What it does |
| --- | --- | --- |
| **Hide** | The header of the element's settings | The site doesn't print the element at all |
| **Visible On** | **Content** tab -> **Responsive** | Hides it with CSS on the devices you turn off. Its markup stays on the page |
| **Show When** | **Advanced** tab -> **Display Conditions** | Prints it only on the pages, posts or products its rules match |

#### Visible On

**Visible On** has **Desktop**, **Tablet** and **Mobile** buttons, all on to start with. Turn one off to hide the element on that device. [Responsive Settings](../other/responsive-settings.md) gives the screen widths behind the three.

#### Show When

1. Open the element's settings, then the **Advanced** tab and its **Display Conditions** section.
2. Under **Show When**, click **Add Condition** and build the rule.
3. Click **Publish**.

With no rules, the element always shows. Rules are built the same way everywhere in Kalium, and [Display Conditions](display-conditions.md) lists every one. Two groups read the element's own post:

* **Current Post** reads the post the element shows: each post of a card, or the page's own post on a single page.
* **Current Product** does the same for products. On any other page its rules don't match.

An element with rules shows a funnel beside its name in the builder, and the preview leaves it out wherever its rules don't match.

{% hint style="warning" %}
Screenshot needed: in WooCommerce -> Product Catalog -> Grid Product Card, open the Sale Badge's Advanced tab and add two Show When rules joined by AND. Show: the Display Conditions section with both rules and the Add Condition button. Caption: "Advanced tab -> Display Conditions".
{% endhint %}

The elements of a product card have one more way: a **Visibility** section that shows them **Always**, on **Hover** or **Hidden**. See [Product Card](../post-types/woocommerce/product-catalog/product-card.md).

To give some pages a different layout altogether, add a view:

{% content-ref url="views.md" %}
[views.md](views.md)
{% endcontent-ref %}
