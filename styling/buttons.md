---
description: >-
  Set the colors, shadows, padding, corners and border of every button on the
  site, per state.
---

# Buttons

These settings style every theme button on the site: buttons in forms, the block editor's **Button** block, Elementor buttons and the buttons of Kalium's own elements. This page covers each setting and the Style Tokens they can follow.

Go to **Appearance** -> **Customize** -> **Styling** -> **Buttons**.

<figure><img src="../.gitbook/assets/buttons-style-guide.png" alt="The Buttons section with Color, Box Shadow (Normal, Hover, Active and Focus) and Padding & Border, beside the Style Guide's buttons in the preview"><figcaption><p>Styling -> Buttons</p></figcaption></figure>

The font of buttons is set in **Styling** -> **Typography** -> **Buttons**. See [Typography](typography.md).

***

### Color

**Text** and **Background** each have three states:

| State | When it shows | Starts on |
| --- | --- | --- |
| **Normal** | The button at rest | **Text**: the **Site Background** color. **Background**: the **Links** Normal color. |
| **Hover** | The pointer is over the button | **Text**: Normal's color. **Background**: the **Links** Hover color. |
| **Active** | The button is being pressed | **Text**: Hover's color. **Background**: a shade of Hover's color. |

**Site Background** and **Links** are in **Styling** -> **Colors**. Until you change a state, it follows the color it starts on, so changing that color changes the button too. Make sure the text and background contrast well, so the label stays readable.

***

### Box Shadow

Four shadows, one per state: **Normal**, **Hover**, **Active** and **Focus**. Each sets a color, X and Y offset, blur and spread.

* **Normal** has no shadow until you set one.
* **Hover** starts from Normal's shadow, and **Active** from Hover's. Set Normal alone to give every state the same shadow.
* **Focus** shows when the button is reached with the keyboard. It starts as a ring: a 4px spread in the button's Normal background color at 10% opacity.

Each shadow can follow a **Shadows** token instead of typed values.

***

### Padding & Border

**Padding**\
The space around the button's label, per device. It starts at 6px above and below and 12px left and right. The four sides are linked: click the link icon to set each side on its own. Each side can follow a **Spacing** token.

**Border Radius**\
How rounded the corners are, per device. It starts on the **Base** radius token, so changing **Base** in Style Tokens rounds your buttons too. Unlink the four corners the same way as **Padding**. A corner left empty beside a set one keeps the **Base** radius.

**Border**\
The border's width, style and color. One border applies to all four sides.

**Border Hover** and **Border Active**\
The border color for those two states. They show once **Border** has a width. **Border Active** starts on **Border Hover**'s color.

***

### Settings that follow a token

**Box Shadow**, **Padding** and **Border Radius** can follow a Style Token. Click **Use a token**, the hexagon button beside the setting's label, then pick a token. The setting then follows the token: change the token in **Styling** -> **Style Tokens** and every button changes with it. Click **Use a value** to type a value again.

{% content-ref url="style-tokens/settings-that-follow-a-token.md" %}
[settings-that-follow-a-token.md](style-tokens/settings-that-follow-a-token.md)
{% endcontent-ref %}

{% hint style="info" %}
Click **Preview Style Guide** in the section's title bar to see every button variant and state in the preview. See [Style Guide](style-guide.md).
{% endhint %}
