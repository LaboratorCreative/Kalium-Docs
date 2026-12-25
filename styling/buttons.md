---
description: >-
  Set the colors, shadows, padding, corners and border of every button on the
  site, per state, and see which button variants and sizes they reach.
---

# Buttons

These settings style the theme's buttons wherever they appear: form buttons, the block editor's **Button** block, Elementor buttons and the buttons of Kalium's own elements.

Go to **Appearance** -> **Customize** -> **Styling** -> **Buttons**, and click **Preview Style Guide** in the title bar to see every variant, state and size in the preview while you work.

<figure><img src="../.gitbook/assets/buttons-style-guide.png" alt="The Buttons section with Color, Box Shadow (Normal, Hover, Active and Focus) and Padding & Border, beside the Style Guide's buttons in the preview"><figcaption><p>Styling -> Buttons</p></figcaption></figure>

The font of buttons is set in **Styling** -> **Typography** -> **Buttons**. See [Typography](typography.md).

### Color

**Text** and **Background** each have three states:

| State | When it shows | Starts on |
| --- | --- | --- |
| **Normal** | The button at rest | **Text**: the **Site Background** color. **Background**: the **Links** Normal color |
| **Hover** | The pointer is over the button | **Text**: Normal's color. **Background**: the **Links** Hover color |
| **Active** | The button is being pressed | **Text**: Hover's color. **Background**: a shade of Hover's color |

**Site Background** and **Links** are in **Styling** -> **Colors**. Until you change a state, it follows the color it starts on, so changing your link color changes your buttons too.

### Box Shadow

One shadow per state, **Normal**, **Hover**, **Active** and **Focus**, each with a color, X and Y offset, blur and spread, or a **Shadows** token.

* **Normal** has no shadow until you set one.
* **Hover** starts from Normal's shadow, and **Active** from Hover's. Set Normal alone to give all three the same shadow.
* **Focus** shows when the button is reached with the keyboard. It starts as a ring: a 4px spread in the button's Normal background color at 10% opacity.

### Padding & Border

* **Padding**: the space around the label, per device. It starts at 6px above and below and 12px left and right. The four sides are linked: click the link icon to set each side on its own. Takes a **Spacing** token.
* **Border Radius**: the corners, per device. It starts on the **Base** radius token, so changing **Base** in Style Tokens rounds your buttons too. A corner left empty beside a set one keeps **Base**.
* **Border**: the border's width, style and color, for all four sides.
* **Border Hover** and **Border Active** (shown once **Border** has a width): the border color for those two states. **Border Active** starts on **Border Hover**'s color.

To make a setting follow a token, click **Use a token**, the hexagon beside its label. See [Style Tokens](style-tokens/README.md).

### Variants and sizes

The Style Guide shows four button variants and three sizes. The settings above describe the first variant, **Primary**, at its standard size. The others are picked per button:

* **Outline**: a transparent button with its label and border in the button's background color, and no shadow. Set **Fill** to **Outline** on the builder's **Button** element, or pick the **Outline** style on a Button block.
* **Secondary** and **Link**: used by the theme's own templates for lesser actions. **Secondary** has a **Color 5** background with link-colored text, and **Link** has no background.
* Sizes: the **Button** element's **Size** is **Small**, **Default**, **Large** or **Extra large**. Every size but **Default** has its own padding and font size, so **Padding** here and **Font Size** in **Styling** -> **Typography** -> **Buttons** reach standard buttons only.

The **Button** element's other options are in [Elements](../builder/elements.md).

Form fields are styled next, in [Forms](forms.md).
