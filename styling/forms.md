---
description: The look of every form field, from contact forms to checkout.
---

# Forms

These settings set the look and layout of every form on your site, including contact forms, search forms, comment sections, checkout pages and more. Find them under **Appearance** -> **Customize** -> **Styling** -> **Forms**.

<figure><img src="../.gitbook/assets/forms-general-style-guide.png" alt="The Forms General tab with Form Layout and Legacy Form Style, beside the Style Guide's sample form in the preview"><figcaption><p>Styling -> Forms -> General</p></figcaption></figure>

### General

The General tab sets the layout type of your forms and holds the switch for the legacy form style.

#### Form Layout

The basic structure of your forms, with two layout types:

<figure><img src="../.gitbook/assets/forms-layout.jpg" alt="" width="345"><figcaption></figcaption></figure>

#### Type 1

The default layout. Form fields are boxed.

#### Type 2

A more minimal layout, where form fields are underlined instead of boxed.

{% hint style="info" %}
**Legacy Form Style**\
This toggle is for sites migrated from Kalium 3 that want to keep the old Kalium forms. It's not recommended: the option is legacy and will be removed in future updates.
{% endhint %}

***

### Style

In the Style tab, you can customize various aspects of the form fields:

#### Input & Textarea

<figure><img src="../.gitbook/assets/forms-input-textarea.png" alt="The Forms Style tab's Input & Textarea settings from Placeholder to Border Radius, with the token toggles beside Border Width, Padding and Border Radius"><figcaption><p>Styling -> Forms -> Style, Input & Textarea</p></figcaption></figure>

* **Placeholder**: Set the text color for the placeholder in form fields.
* **Text**: Customize the text color for three states, Normal, Hover and Focus.
* **Background**: The field background for the same three states. Type 1 only.
* **Border**: Define the border color for the three states, Normal, Hover and Focus.
* **Border Width**: Adjust the thickness of the border around form fields.
* **Padding**: Control the space inside the form fields to adjust the size and spacing of the text.
* **Border Radius**: Set how rounded the corners of the form fields are.

**Border Width**, **Padding**, **Border Radius** and the **Box Shadow** settings can follow a Style Token. **Border Width** starts on the **Base** border width token. See [Settings That Follow a Token](style-tokens/settings-that-follow-a-token.md).

#### Box Shadow

A shadow around the form fields, for the three states (Normal, Hover and Focus).

<figure><img src="../.gitbook/assets/forms-box-shadow.png" alt="The Forms Box Shadow settings Normal, Hover and Focus"><figcaption><p>Styling -> Forms -> Style, Box Shadow</p></figcaption></figure>

{% hint style="info" %}
Some style settings are hidden when using Type 2, as it lacks a regular border: **Background**, **Border Radius** and the three **Box Shadow** settings appear only for Type 1.
{% endhint %}

#### Textarea

<figure><img src="../.gitbook/assets/forms-textarea.jpg" alt="" width="340"><figcaption></figcaption></figure>

* **Height**: Set the height of the textarea field to control how much text space is available.

#### Checkbox & Radio

<figure><img src="../.gitbook/assets/forms-checkbox-radio.png" alt="The Forms Checkbox & Radio settings Checked and Border Radius"><figcaption><p>Styling -> Forms -> Style, Checkbox & Radio</p></figcaption></figure>

* **Checked**: Define the color that appears when a checkbox or radio button is selected.
* **Border Radius**: Set the roundness of the checkbox and radio button corners.

### Will Form Styling Apply to Other Form Plugins?

Kalium has been tested with the most widely used form plugins. The theme styles the form fields themselves, so its styling reaches any plugin's fields as long as the plugin is not painting over them.&#x20;

In your form plugin's settings, select the **Theme Styled** option, or the nearest equivalent, so the plugin stops applying its own field styles and Kalium's come through.

The supported plugins include&#x20;

* Contact Form 7
* WPForms
* Fluent Forms
* Forminator
* Ninja Forms
