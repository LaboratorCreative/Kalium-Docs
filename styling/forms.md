---
description: >-
  Set the layout, colors, border, padding and shadow of form fields across the
  site, from contact forms to checkout.
---

# Forms

**Styling** -> **Forms** sets the look of form fields across the site: contact forms, search, comments and the checkout. The text inside fields and their labels are set in **Styling** -> **Typography** (**Inputs** and **Labels**), and form buttons in **Styling** -> **Buttons**.

Go to **Appearance** -> **Customize** -> **Styling** -> **Forms**, and click **Preview Style Guide** in the title bar to try your changes on a sample form.

<figure><img src="../.gitbook/assets/forms-general-style-guide.png" alt="The Forms General tab with Form Layout and Legacy Form Style, beside the Style Guide's sample form in the preview"><figcaption><p>Styling -> Forms -> General</p></figcaption></figure>

### General

**Form Layout** is **Type 1** (the default), which boxes each field, or **Type 2**, which underlines it.

<figure><img src="../.gitbook/assets/forms-layout.jpg" alt="" width="345"><figcaption></figcaption></figure>

**Legacy Form Style** gives the contact form and the comment form the look they had in Kalium 3. It's off by default.

### Style

#### Input & Textarea

<figure><img src="../.gitbook/assets/forms-input-textarea.png" alt="The Forms Style tab's Input & Textarea settings from Placeholder to Border Radius, with the token toggles beside Border Width, Padding and Border Radius"><figcaption><p>Styling -> Forms -> Style, Input & Textarea</p></figcaption></figure>

| Setting | Starts on |
| --- | --- |
| **Placeholder** | A shade of your **Text** color |
| **Text**: **Normal**, **Hover**, **Focus** | Your **Text** color, for all three |
| **Background**: **Normal**, **Hover**, **Focus** (Type 1 only) | Your **Site Background** color, for all three |
| **Border**: **Normal**, **Hover**, **Focus** | A shade of **Color 8**, a shade of **Color 5** on hover, and your **Links** color on focus |
| **Border Width**, 0 to 5px, per device | The **Base** border width token, 1px |
| **Padding**, per device, each side on its own | 6px above and below, 12px left and right |
| **Border Radius**, per device (Type 1 only) | 3px on each corner |

**Text**, **Links** and **Site Background** are the settings of [Colors](colors.md): a field state you leave alone follows them. **Border Width** takes a **Border Width** token, **Padding** a **Spacing** token and **Border Radius** a **Radius** token. See [Style Tokens](style-tokens/README.md).

#### Box Shadow

Type 1 only. One shadow per state, as typed values or a **Shadows** token:

* **Normal** starts as a faint shadow: 1px down, 2px of blur, black at 5% opacity.
* **Hover** starts on Normal's color.
* **Focus** starts as a ring: a 4px spread in the border's Focus color at 10% opacity.

<figure><img src="../.gitbook/assets/forms-box-shadow.png" alt="The Forms Box Shadow settings Normal, Hover and Focus"><figcaption><p>Styling -> Forms -> Style, Box Shadow</p></figcaption></figure>

#### Textarea

**Height** is the height of text areas, per device. It starts at 120px and runs from 50 to 400.

<figure><img src="../.gitbook/assets/forms-textarea.jpg" alt="" width="340"><figcaption></figcaption></figure>

#### Checkbox & Radio

* **Checked**: the color of a ticked checkbox or a selected radio button. It starts on the border's Focus color.
* **Border Radius**: the corners, per device, 3px to start. Takes a **Radius** token.

<figure><img src="../.gitbook/assets/forms-checkbox-radio.png" alt="The Forms Checkbox & Radio settings Checked and Border Radius"><figcaption><p>Styling -> Forms -> Style, Checkbox & Radio</p></figcaption></figure>

### Form plugins

Kalium styles the fields themselves, so a form plugin's fields take these settings wherever the plugin's own stylesheet doesn't override them. Ninja Forms, WPForms and Forminator also get rules of their own in the theme, so their forms match the rest.

The width of the content these forms sit in is next, in [Layout](layout.md).
