---
description: >-
  Which pages load a font, the preload, placement and font display settings,
  Conditional Loading, and moving fonts to another site.
---

# Font Loading

An active font loads only on the pages that use it. **Kalium** -> **Settings** -> **Typography** sets how every font loads, and each font's **Advanced Options** can override that for one font.

### Where a font loads

* A font picked in **Styling** -> **Typography**, in a font family token, in a builder element's **Typography** or in Elementor loads on every page that setting or element styles.
* A font with a box ticked under **Apply Font**, or with any **Custom Selectors** row, loads on every page.
* A font with a **Conditional Loading** statement loads where the statement matches.

A font with none of these doesn't load at all, and an inactive font never loads. The Customizer preview and the block and classic editors load every active font, so a font you pick there shows at once.

### The loading settings

Go to **Kalium** -> **Settings** -> **Typography**. Settings on this screen save as soon as you change them.

<figure><img src="../../.gitbook/assets/typography-settings.png" alt="Kalium -> Settings -> Typography from Typography Extension down to Transfer Fonts"><figcaption><p>Kalium -> Settings -> Typography</p></figcaption></figure>

| Setting | What it does | Default | One font's override |
| --- | --- | --- | --- |
| **Font Preload** | Asks the browser to download font files at the start of the page, so text shows in its font sooner | On | **Font preload**: **Inherit from settings**, **Yes** or **No** |
| **Pull Google Fonts** | Downloads your Google fonts and serves them from your own server | Off | |
| **Font Import Placement** | Where the font code goes: **Before page renders (Inside &lt;head&gt;)** or **After page renders (Inside &lt;body&gt;)** | Inside &lt;head&gt; | **Import font** |
| **Font Face Rendering** | What the browser shows while a font downloads | **Swap (Default)** | A Self-Hosted variant's **Font Display** |

#### Preload

Google, Premium and Self-Hosted fonts can be preloaded, one file per variant. Adobe, External and System fonts have no files to preload.

With preload on, every such font a page uses is preloaded. A font named only by a builder element is preloaded from where that element sits in the page, which is later than the page's head. If one font matters most, such as your body font, name it in a **Styling** -> **Typography** setting or a font token.

#### Pull Google Fonts

Turning it on downloads every Google font you use right away, so the switch can take a moment to save. While it's on, **Reinstall Fonts** appears below it: click **Reinstall** to download the Google and Premium font files on your site again, including Google's latest versions.

#### Font Face Rendering

* **Auto**: the browser decides.
* **Swap (Default)**: text shows in a fallback font straight away, then swaps to your font once it loads.
* **Block**: text stays hidden for a short time while the font loads.
* **Fallback**: text is hidden very briefly, then shows in a fallback font. Your font is used only if it loads soon after.
* **Optional**: like **Fallback**, but the browser may skip your font on a slow connection.

It applies to Google, Premium and Self-Hosted fonts. Adobe and External fonts take theirs from the stylesheet they load. Fonts stored on your server are reinstalled with the new value when you change it.

### One font's Advanced Options

1. Go to **Kalium** -> **Typography**.
2. Click the font's name.
3. Click **Advanced Options**, below **Custom Selectors**.
4. Change what you need, then click **Save Changes**.

<figure><img src="../../.gitbook/assets/advanced-settings-options.png" alt="A font's Advanced Options with one Conditional Loading statement, Page Type is Front Page, and Font preload, Import font and Font status under Other Options"><figcaption><p>Advanced Options</p></figcaption></figure>

**Other Options**, on the right, holds the font's overrides from the table above (**Font preload** shows for Google, Premium and Self-Hosted fonts) and **Font status**: **Active** or **Inactive**. An inactive font stops loading everywhere and leaves the **Font Family** lists without being deleted, which makes it a quick test for whether a font causes a problem.

### Conditional Loading

A Conditional Loading statement adds pages where a font loads. It never removes any: a font that a setting, an element, **Apply Font** or a **Custom Selectors** row uses loads on those pages whatever its statements say. So statements are for a font you use only in your own CSS, such as a display font that a few pages need.

1. Under **Conditional Loading**, click **Add Conditional Statement**.
2. In **Include Font When**, choose what to check, for example **Page Type**.
3. In **Operator**, choose **is** or **is not**.
4. In **Criteria**, choose the value, for example **Front Page**.
5. Click **Save Changes**.

{% hint style="warning" %}
Screenshot needed: a font's Advanced Options with one statement added and its Include Font When list open. Show: the General, Single Post and Taxonomies groups in the list, with Operator and Criteria beside it; crop out Other Options. Caption: "Include Font When".
{% endhint %}

The font loads where any one statement matches. **is not** matches every page except the one it names, so **Page Type** **is not** **Front Page** loads the font on the whole site apart from the front page.

| Group | Entries | Matches |
| --- | --- | --- |
| **General** | **Post Type** | That post type's archive and its single pages |
| | **Page Type** | **Front Page**, **Blog Page**, **Search Page** or **404 Page** |
| | **Page Template** | Pages using that page template |
| | **Taxonomy** | Archives of that taxonomy, such as any category archive |
| **Single Post** | One entry per post type, such as **Post** or **Page** | That one item's own page. Up to 200 items are listed per post type |
| **Taxonomies** | One entry per taxonomy, such as **Categories** or **Tags** | That one term's archive. Only terms in use are listed |

### The rest of the settings screen

* **Typography Extension**: on by default. Turn it off and no font you added loads anywhere, fonts picked in the Customizer included, and text shows in a fallback font. The rest of the screen is hidden while it's off.
* **Adobe Fonts API Token**: see [Adding Adobe Fonts](how-to-add-a-font/adding-adobe-fonts.md).
* **Default Unit**: the unit new size fields start on in a font's **Custom Selectors**. **PX** (the default), **EM**, **REM**, **PT**, **VW** or **%**.
* **Font Preview Text** and **Font Preview Size**: the sample shown for each variant on the font screens, 16 pixels by default.
* **Fonts Directory**: where downloaded font files are stored, by default `~/wp-content/uploads/typolab-fonts/`. If it reads **Not writable**, Kalium can't save font files there, and a link below the field explains how to change the folder's permissions.

### Move fonts to another site

**Transfer Fonts**, at the bottom of the same screen, moves fonts with an export string.

1. Under **Export Fonts**, tick what to export. **Fonts**, your font list, is ticked already. **Font Settings** adds the settings on this screen.
2. Click **Export** and copy the string.
3. On the other site, go to **Kalium** -> **Settings** -> **Typography**.
4. Paste the string into **Import Fonts** and click **Import**.
5. Wait for "Import finished successfully".

{% hint style="warning" %}
Importing deactivates every font already on the site, then adds the imported ones as new fonts and downloads their files.
{% endhint %}

{% hint style="warning" %}
Screenshot needed: Kalium -> Settings -> Typography, scrolled to Transfer Fonts, after clicking Export. Show: Import Fonts with its field, and Export Fonts with the Fonts and Font Settings checkboxes and the export string; crop out the settings above Transfer Fonts. Caption: "Transfer Fonts".
{% endhint %}

The settings in **Styling** -> **Typography** aren't in this string. They travel with the Customizer's options export. See [Manage Options](../../getting-started/manage-options.md).

For the rest of what affects loading speed, see [Performance](../../other/performance.md).
