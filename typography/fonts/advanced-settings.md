---
description: Where a font loads, Conditional Loading, and the font's preload, placement, status and font display settings.
---

# Advanced Settings

A font's **Advanced Options** decide where it loads and how. This page covers which pages load a font, **Conditional Loading**, the **Other Options** (**Font preload**, **Import font** and **Font status**), and how text shows while a font downloads.

***

### Open the advanced options

1. Go to **Kalium** -> **Typography**.
2. Click the font's name to open it.
3. Click **Advanced Options**, below **Custom Selectors**.

**Conditional Loading** opens on the left, and **Other Options** on the right. Change what you need, then click **Save Changes**.

<figure><img src="../../.gitbook/assets/advanced-settings-options.png" alt="A font's Advanced Options with one Conditional Loading statement, Page Type is Front Page, and Font preload, Import font and Font status under Other Options"><figcaption><p>Advanced Options</p></figcaption></figure>

***

### Where a font loads

An active font loads on a page for any of these reasons:

* **A setting or element uses it.** A font picked in **Appearance** -> **Customize** -> **Styling** -> **Typography**, in a font family token, in a builder element's **Typography**, or in Elementor, loads on every page that setting or element styles.
* **It applies itself.** A font with a box ticked under **Apply Font**, or with any **Custom Selectors** row, loads on every page.
* **A Conditional Loading statement matches.** See below.

A font with none of these doesn't load at all. An inactive font never loads.

The Customizer preview and the block and classic editors load every active font, so a font you pick there shows at once.

***

### Conditional Loading

Conditional Loading adds pages where a font loads. **It never removes any.** A font that applies itself through **Apply Font** or **Custom Selectors** loads on every page whatever its statements say.

So Conditional Loading is for a font that doesn't apply itself: one you use in your own CSS, for example a display font in **Appearance** -> **Customize** -> **Additional CSS**, that only a few pages need.

#### Add a statement

1. Under **Conditional Loading**, click **Add Conditional Statement**.
2. In **Include Font When**, choose what to check, for example **Page Type**.
3. In **Operator**, choose **is** or **is not**.
4. In **Criteria**, choose the value, for example **Front Page**.
5. Click **Save Changes**.

Statements are joined by **OR**: the font loads where any one of them matches. The remove icon at the end of a row deletes that statement.

#### What you can check

**Include Font When** lists three groups:

| Group | Entries | Matches |
| --- | --- | --- |
| **General** | **Post Type** | That post type's archive and its single pages. |
| | **Page Type** | **Front Page**, **Blog Page**, **Search Page** or **404 Page**. |
| | **Page Template** | Pages using that page template. |
| | **Taxonomy** | Archives of that taxonomy, such as any category archive. |
| **Single Post** | One entry per post type, such as **Post** or **Page** | That one item's own page. Up to 200 items are listed per post type. |
| **Taxonomies** | One entry per taxonomy, such as **Categories** or **Tags** | That one term's archive. Only terms in use are listed. |

#### "is not" adds every other page

**is not** matches every page except the one it names, and a match loads the font. So **Page Type** **is not** **Front Page** loads the font on the whole site apart from the front page. It doesn't keep the font off the front page if the font loads there for another reason.

{% hint style="warning" %}
**To keep a font off some pages, don't tick Apply Font and don't add Custom Selectors.** Use the font through your own CSS, and add statements for the pages that need it. A font that applies itself loads everywhere, and the note "No conditional statements. Font will be loaded on all pages." describes only that case.
{% endhint %}

***

### Other Options

#### Font preload

Tells the browser to download the font's files at the start of the page, before it finds the text that uses them. **Inherit from settings** follows **Font Preload** in **Kalium** -> **Settings** -> **Typography**. **Yes** preloads this font even when the setting is off, and **No** never preloads it.

* The row shows for **Google**, **Premium** and **Self-Hosted** fonts. Adobe, External and System fonts have nothing to preload.
* Kalium preloads one file per variant, the one that covers Latin text, and picks the files when you save the font.
* Only a font that applies itself (**Apply Font** or **Custom Selectors**) or matches a Conditional Loading statement is preloaded. **A font used only through the Customizer or the builder loads, but isn't preloaded.**

Preload the one or two fonts visitors see first, such as your body text font. Preloading every font means none of them comes first.

#### Import font

Where the font's loading code goes in the page:

* **Inherit from settings** follows **Font Import Placement** in **Kalium** -> **Settings** -> **Typography**.
* **Before page renders (Inside &lt;head&gt;)** loads the font with the page's head.
* **After page renders (Inside &lt;body&gt;)** loads the font, and prints its selectors, at the end of the page.

#### Font status

**Active** or **Inactive**. An inactive font stops loading everywhere and leaves the **Font Family** lists, without being deleted. Set it back to **Active** to restore it.

{% hint style="info" %}
To test whether a font causes a problem, set it to **Inactive** and reload the page. The **Activate** and **Deactivate** actions in the font list do the same.
{% endhint %}

***

### Font display

**Font Face Rendering**, in **Kalium** -> **Settings** -> **Typography**, decides how text shows while a font downloads: **Auto**, **Swap (Default)**, **Block**, **Fallback** or **Optional**. **Swap** shows the text in a fallback font at once and switches when the font arrives.

* It applies to **Google**, **Premium** and **Self-Hosted** fonts.
* A Self-Hosted variant can override it with its own **Font Display**, under **Show more options**. See [Adding Self-Hosted Fonts](how-to-add-a-font/adding-self-hosted-fonts.md#more-variant-options).
* Adobe and External fonts take theirs from the stylesheet they load.

A Premium font, or a Google font while **Pull Google Fonts** is on, keeps the value it had when its files were installed. After changing **Font Face Rendering**, click **Reinstall** on those fonts in the font list.

***

### Getting fonts to load faster

* **Load fewer variants.** Each weight and style is a separate download. Most sites need Regular and Bold.
* **Preload the font seen first**, and make sure it applies itself or matches a statement, so it can be preloaded.
* **Turn on Pull Google Fonts** in **Kalium** -> **Settings** -> **Typography** to serve Google fonts from your own server.
* **Consider System Fonts** for body text. Nothing downloads.

{% content-ref url="../typography-settings.md" %}
[typography-settings.md](../typography-settings.md)
{% endcontent-ref %}

***

### Common questions

<details>

<summary>My font doesn't appear anywhere</summary>

Check that it's **Active**, and that a Customizer setting, an element, **Apply Font** or **Custom Selectors** uses it. A font nothing uses loads nowhere. Then clear your caches.

</details>

<details>

<summary>My font still loads on pages I excluded</summary>

Conditional Loading can't exclude. See ["is not" adds every other page](#is-not-adds-every-other-page).

</details>

<details>

<summary>Preload makes no difference</summary>

Check the font's source first: Adobe, External and System fonts aren't preloaded. A font used only through the Customizer or the builder isn't preloaded either.

</details>

{% content-ref url="../../troubleshooting/settings-not-applying.md" %}
[settings-not-applying.md](../../troubleshooting/settings-not-applying.md)
{% endcontent-ref %}
