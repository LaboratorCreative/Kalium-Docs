---
description: Export your Customizer settings to a file, import them on another site, copy them between the parent and child theme, or reset them.
---

# Manage Options

**Manage Options** saves everything you've set in the Customizer to one file, loads such a file, copies settings between Kalium and its child theme, and resets them to the defaults. Use it to back up before a big change or to move a design to another site.

1. Go to **Appearance** -> **Customize**.
2. Click **Manage Options**, under **Other**.

<figure><img src="../.gitbook/assets/manage-options-in-customizer-start-screen.png" alt="The Customizer's start screen with Manage Options under Other, outlined and marked 2"><figcaption><p>Appearance -> Customize -> Manage Options</p></figcaption></figure>

### Export Options

<figure><img src="../.gitbook/assets/manage-options-1.jpg" alt="" width="337"><figcaption></figcaption></figure>

1. In **Manage Options**, find **Export Options**.
2. Click **Export Theme Options**.

A JSON file named after your site, such as `example.com-export.json`, downloads to your computer.

#### What the file carries

* Every Kalium setting in the Customizer that you've changed. Settings at their default aren't written.
* Your headers, footers, menu panels, mega menus and views, with their **Display Conditions** and order, and every layout and card built in the builder, saved card templates included.
* Style tokens, social icons groups and sidebar styles.
* **Additional CSS**.

#### What it leaves out

| Not in the file | How to move it |
| --- | --- |
| **Kalium** -> **Settings**: Performance, Integrations, Custom Post Types, Template Parts, Typography and White Label | Set them again on the other site. See [Theme Settings](theme-settings/README.md) |
| Your fonts. The settings name them, and the fonts live in **Kalium** -> **Typography** | **Export Fonts** and **Import Fonts** in **Kalium** -> **Settings** -> **Typography**. Import the fonts first |
| WordPress's own Customizer sections, such as **Menus**, **Widgets** and **Homepage Settings** | Set them again |
| Content: template parts, posts, pages, products, menus with each item's **Dropdown**, widgets, and each post's Kalium sidebar settings | **Tools** -> **Export** and **Tools** -> **Import** |
| Settings of a part of the site that's off: **WooCommerce** while the plugin is inactive, **Portfolio** while the **Portfolio Extension** is off, a custom post type while its switch under **Manage Post Types** is off | Turn it on before you export, and on the other site before you import |

### Import Options

<figure><img src="../.gitbook/assets/manage-options-2.jpg" alt="" width="331"><figcaption></figcaption></figure>

1. In **Manage Options**, find **Import Options**.
2. Drop the exported file into the field, or click the field to choose it.
3. Click **Import Theme Options**.

The Customizer reloads with the imported settings. Any other file is refused with "This is not a valid Kalium Theme Options file!"

{% hint style="warning" %}
An import replaces your settings. Every Customizer setting goes back to its default first, and your custom headers, custom footers, mega menus, views and sidebar styles are replaced by the file's. Export your current settings before you import.
{% endhint %}

* Images in the settings, such as a logo or a background, are copied from the other site into your Media Library. A setting whose image can't be fetched is skipped.
* **Additional CSS** is replaced when the file holds any.
* An export from Kalium 4 isn't converted. Update that site to Kalium 5 first, then export from it.

### Transfer Options

**Transfer Options** copies the Customizer settings between Kalium and its child theme on the same site. Each keeps its own settings, so a child theme you've only now activated starts empty.

1. In **Manage Options**, find **Transfer Options**.
2. Click **Copy from Parent Theme**. On the parent theme, the button reads **Copy from Child Theme**.
3. Confirm the prompt.

It copies the other theme's settings, its headers, footers, mega menus and views, and its Additional CSS. A setting the other theme never changed keeps its current value.

### Reset Options

<figure><img src="../.gitbook/assets/manage-options-3.jpg" alt="" width="336"><figcaption></figcaption></figure>

1. In **Manage Options**, find **Reset Options**.
2. Click **Reset Theme Options**.
3. Click **OK** in the prompt.

Every Kalium setting in the Customizer and every layout returns to its default, and the custom headers, custom footers, mega menus, views and sidebar styles you added are deleted. **Kalium** -> **Settings**, your fonts and your content stay as they are.

{% hint style="danger" %}
A reset can't be undone. Export your settings first.
{% endhint %}
