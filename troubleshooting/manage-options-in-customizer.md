---
description: >-
  Export, import, transfer and reset your Customizer settings, and what an
  export file does and doesn't carry.
---

# Manage Options in Customizer

This page covers the **Manage Options** section of the Customizer: exporting your settings to a file, importing them on another site, copying them between the parent and the child theme, and resetting them. It also lists what an export carries and what you move another way.

### Accessing Manage Options

1. Go to **Appearance** -> **Customize** in the WordPress dashboard.
2. Click **Manage Options**, under **Other**.

<figure><img src="../.gitbook/assets/manage-options-in-customizer-start-screen.png" alt="The Customizer's start screen with Manage Options under Other, outlined and marked 2"><figcaption><p>Appearance -> Customize -> Manage Options</p></figcaption></figure>

***

### Exporting Options

<figure><img src="../.gitbook/assets/manage-options-1.jpg" alt="" width="337"><figcaption></figcaption></figure>

1. In **Manage Options**, find **Export Options**.
2. Click **Export Theme Options**.

A JSON file named after your site, such as `example.com-export.json`, downloads to your computer. Keep it as a backup, or import it on another site.

#### What an export carries

* **Every Kalium setting in the Customizer that you've changed.** Settings left at their default aren't written, since they don't need to be.
* **Your headers, footers, panels and views**, with their **Display Conditions** and their order, and every layout you built in the builder: the blog's, custom post types', the search page's, pages', the store's and their cards, your saved card templates included.
* **Style Tokens**, social icons groups and sidebar styles.
* **Additional CSS.**

#### What it doesn't carry

* **Kalium** -> **Settings**: Performance, Integrations (the Google Maps API key and Slider Revolution 7), Custom Post Types, Template Parts, Typography and White Label. These belong to the site, not the Customizer. Set them again on the other site.
* **Your fonts.** The Customizer's typography settings name fonts, but the fonts themselves live in **Kalium** -> **Typography**. Move them with **Export Fonts** and **Import Fonts**, in **Kalium** -> **Settings** -> **Typography**, under **Transfer Fonts**. Import the fonts first, so the settings that name them find them.
* **WordPress's own Customizer sections**, such as **Menus**, **Widgets** and **Homepage Settings**. Only **Additional CSS** travels.
* **Content:** template parts, posts, pages, products, menus and widgets, and the settings each post holds in the Kalium sidebar. Use WordPress's **Tools** -> **Export** and **Tools** -> **Import** for content.
* **Settings of a part of the site that's off when you export.** The **WooCommerce** settings are in the file only while WooCommerce is active, the **Portfolio** settings only while the **Portfolio Extension** is on, and a custom post type's only while its **Manage** switch is on. Turn them on before you export, and on the other site before you import.

{% content-ref url="../getting-started/theme-settings/README.md" %}
[README.md](../getting-started/theme-settings/README.md)
{% endcontent-ref %}

***

### Importing Options

<figure><img src="../.gitbook/assets/manage-options-2.jpg" alt="" width="331"><figcaption></figcaption></figure>

1. In **Manage Options**, find **Import Options**.
2. Drop the exported JSON file into the field, or click it to choose the file.
3. Click **Import Theme Options**.

The Customizer reloads with the imported settings.

{% hint style="warning" %}
**An import replaces your settings, it doesn't merge with them.** Every Customizer setting goes back to its default first, and your headers, footers and views are replaced by the file's. A setting the file doesn't hold ends up at its default. Export your current settings first if you might want them back.
{% endhint %}

How an import handles a few things:

* **Images** in your settings, such as a logo or a background, are copied from the other site into your Media Library. A setting whose image can't be fetched is skipped, so it doesn't point at an unrelated image.
* **Additional CSS** is replaced by the file's, when the file holds any.
* **An export from Kalium 4 isn't converted.** Kalium 5 renamed or replaced many 4.x settings, and only the upgrade converts them. Update the Kalium 4 site to Kalium 5 first, then export from it.

***

### Transferring Between Parent and Child Theme

**Transfer Options** copies the settings across in one step when you move between the Kalium parent theme and its child theme on the same site. On the child theme its button reads **Copy from Parent Theme**, and on the parent, **Copy from Child Theme**.

1. In **Manage Options**, find **Transfer Options**.
2. Click **Copy from Parent Theme** or **Copy from Child Theme**.
3. Confirm the prompt.

It copies the other theme's Customizer settings, its headers, footers and views, and its Additional CSS. A setting the other theme never changed keeps its current value.

{% content-ref url="child-theme-problems.md" %}
[child-theme-problems.md](child-theme-problems.md)
{% endcontent-ref %}

***

### Resetting to Default

<figure><img src="../.gitbook/assets/manage-options-3.jpg" alt="" width="336"><figcaption></figcaption></figure>

1. In **Manage Options**, find **Reset Options**.
2. Click **Reset Theme Options**.
3. Click **OK** in the prompt, which reads: "Are you sure you want to reset theme options? This action is irreversible!"

Every Kalium setting in the Customizer goes back to its default, every layout and panel returns to its default, and the headers, footers and views you added are deleted. **Kalium** -> **Settings**, your fonts and your content aren't touched.

{% hint style="danger" %}
**This can't be undone.** Export your settings before you reset, so you can import them if you need them again.
{% endhint %}

***

### Common questions

<details>

<summary>I imported a file and nothing changed</summary>

Check that the file is a Kalium Customizer export. Any other file is refused with *This is not a valid Kalium Theme Options file!* Then clear your caches, including your CDN, and reload the site.

</details>

<details>

<summary>My fonts look different after an import</summary>

The fonts weren't moved. Export them on the other site with **Export Fonts** and import them with **Import Fonts**.

</details>

<details>

<summary>My Google Map or performance settings didn't come across</summary>

They're in **Kalium** -> **Settings**, which an export doesn't carry. Set them again on this site.

</details>
