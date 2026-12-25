---
description: Fix a font that doesn't show or won't install, Adobe fonts that don't appear, sizes that are ignored, and text that shows late while a font loads.
---

# Font Problems

Fonts are added in **Kalium** -> **Typography** and used in the Customizer, in the builder or on the font's own edit screen. Adding a font changes no text until something uses it. See [Fonts](../typography/fonts/README.md).

### A font isn't in the Font Family list

The list's **Theme Fonts** group holds only the fonts you've added that are active.

1. Go to **Kalium** -> **Typography**.
2. If the font isn't listed, click **Add Font** and add it.
3. If its **Status** is inactive, hover its name and click **Activate**.
4. Reload the Customizer and open **Font Family** again.

**Base Font** is different: its **Font Family** follows the **Primary** font token, so the field lists tokens. Click **Use a value** beside it to pick a font, or set the font on the token. See [Typography](../styling/typography.md).

In Elementor, your fonts are in the **Theme Fonts** group of its font picker. Only active fonts are listed, and only while **Typography Extension** is on. Reload the editor after changing either.

### A font doesn't show on the site

1. Go to **Kalium** -> **Settings** -> **Typography** and check that **Typography Extension** is on. While it's off, no font you added loads, and **Kalium** -> **Typography** shows a notice that fonts are disabled.
2. In **Kalium** -> **Typography**, check that the font is active.
3. Check that something uses it: a Customizer setting, an element's **Typography**, or **Apply Font** or **Custom Selectors** on the font's edit screen. A font nothing uses loads nowhere.
4. In **Custom Selectors**, check that the row's **Font Variant** isn't **- Inherit -**.
5. [Clear every cache](README.md#the-four-checks).

### A font won't install

Google fonts pulled to your server and Premium fonts are saved as files, and the folder isn't writable or the license isn't active.

1. Go to **Kalium** -> **Settings** -> **Typography** and read **Fonts Directory**, under **Storage**. If it says **Not writable**, ask your host to make the folder writable.
2. For a Premium font, check the license. Without an active one, the font list shows a lock beside the font's name. See [License and Activation Problems](license-and-activation.md).

### Adobe fonts don't appear

Kalium reads your Adobe web projects with your API token, and keeps the list for a month.

1. Go to **Kalium** -> **Settings** -> **Typography** and check **Adobe Fonts API Token**. With a missing or wrong token, the font's edit screen shows Adobe's error and **Select Font** stays empty.
2. In your Adobe account, check that the font is in a web project.
3. On the font's edit screen, click the **Reload Adobe Fonts** icon to read the projects again.

See [Adding Adobe Fonts](../typography/fonts/how-to-add-a-font/adding-adobe-fonts.md).

### A size or weight I set on a font is ignored

Something that prints later styles the same text. The Customizer's typography settings and an element's own **Typography** both print after your fonts' styles.

1. Go to **Appearance** -> **Customize** -> **Styling** -> **Typography** and check the setting for that text, such as **Headings Font** or **H2**. Once it holds a value, it wins over the font.
2. Check the element's **Typography** in the builder, if the text is in a layout.
3. Set the size there instead. For one element, its own **Typography** is the place to change it.

The first change to a Customizer setting saves all of it, its default weight and line height included, and those then print over the font's. See [Apply Font and Custom Selectors](../typography/fonts/custom-selectors.md).

### Sizes don't apply on phones

Sizes hold one value per device, and an empty field takes the larger device's.

On the font's edit screen, click **Mobile** in the device buttons above **Custom Selectors** and set the value. In the Customizer, click the mobile icon in the setting's label. See [Mobile and Responsive Problems](mobile-problems.md).

### Text shows late, or flashes as the font arrives

The font is still downloading when the page shows.

1. Load fewer variants. Each weight and style is its own download.
2. In **Kalium** -> **Settings** -> **Typography**, turn on **Pull Google Fonts** to serve Google fonts from your server, and **Font Preload**.
3. Check **Font Face Rendering**. **Swap (Default)** shows the text in a fallback font and switches when the font arrives.
4. After changing **Font Face Rendering**, click **Reinstall** on your Premium fonts and pulled Google fonts in the font list. Their files keep the old value until then.

See [Font Loading](../typography/fonts/font-loading.md).

### A font still loads on pages I excluded

A **Conditional Loading** statement adds pages and never removes any, and **is not** matches every other page. A font that a setting, an element, **Apply Font** or a **Custom Selectors** row uses loads on those pages whatever its statements say. See [Font Loading](../typography/fonts/font-loading.md).

### Fonts are different after an import or a move

Fonts aren't part of the Customizer's export. The settings name them, and the fonts stay on the old site.

1. On the old site, go to **Kalium** -> **Settings** -> **Typography**. Under **Export Fonts**, click **Export**. The export string is copied to your clipboard.
2. On the new site, paste it under **Import Fonts** on the same screen and import.

Import the fonts before the Customizer settings, so the settings find them. See [Manage Options](../getting-started/manage-options.md).

### Font Sizes is missing

Kalium 5 has no **Font Sizes** screen. See [Problems After Updating](after-an-update.md).
