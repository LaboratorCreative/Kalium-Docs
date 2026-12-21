---
description: How fonts load, and the defaults that apply to all of them.
---

# Typography Settings

These settings decide whether Kalium's fonts load, how they load, and how you move them between sites. They're in **Kalium** -> **Settings** -> **Typography**.

Settings on this screen save as soon as you change them. There is no Save button.

Font sizes, and which font your body text, headings, buttons and forms use, are set in the Customizer instead:

{% content-ref url="../styling/typography.md" %}
[typography.md](../styling/typography.md)
{% endcontent-ref %}

<figure><img src="../.gitbook/assets/typography-settings.png" alt="Kalium -> Settings -> Typography from Typography Extension down to Transfer Fonts"><figcaption><p>Kalium -> Settings -> Typography</p></figcaption></figure>

***

### Typography Extension

Turns Kalium's fonts on or off. It's on by default.

When it's off, no font you've added in **Kalium** -> **Typography** loads on your site, including fonts picked in **Appearance** -> **Customize** -> **Styling** -> **Typography**. Text falls back to other fonts. The rest of this screen is hidden, and the **Typography** screen shows a notice that fonts are disabled, with a link back here.

***

### Font Loading

#### Font Preload

Asks the browser to download font files early, so text shows in its font sooner. It's on by default.

Preloading applies to Google, Premium and Self-Hosted fonts. Adobe, External and System fonts have no files to preload. Each font can override this switch in its own **Advanced Options** area.

{% hint style="info" %}
Only fonts applied with **Apply Font**, custom selectors or Conditional Loading are preloaded. A font used only by a Customizer setting or a builder element still loads, but isn't preloaded.
{% endhint %}

#### Pull Google Fonts

Downloads your Google fonts and serves them from your own server, instead of from Google. It's off by default.

When you turn it on, Kalium downloads every Google font you use straight away, so the change can take a moment to save.

#### Reinstall Fonts

Shown while **Pull Google Fonts** is on. Click **Reinstall** to download the Google and Premium font files on your site again, including Google's latest versions.

#### Font Import Placement

Where the font code goes in your pages. Each font can override it.

* **Before page renders (Inside &lt;head&gt;)**: the default. Fonts load before the page shows.
* **After page renders (Inside &lt;body&gt;)**: fonts load after the page content.

#### Font Face Rendering

What the browser shows while a font is still loading:

* **Auto**: the browser decides.
* **Swap (Default)**: text shows in a fallback font straight away, then swaps to your font once it loads.
* **Block**: text stays hidden for a short time while the font loads.
* **Fallback**: text is hidden very briefly, then shows in a fallback font. Your font is used only if it loads soon after.
* **Optional**: like **Fallback**, but the browser may skip your font on a slow connection.

***

### Adobe Fonts

#### Adobe Fonts API Token

Your Adobe Fonts API token. Kalium uses it to fetch your Adobe Fonts projects, so you can add their fonts. Use the **Get your Adobe Fonts API token** link below the field to create one.

{% content-ref url="fonts/how-to-add-a-font/adding-adobe-fonts.md" %}
[adding-adobe-fonts.md](fonts/how-to-add-a-font/adding-adobe-fonts.md)
{% endcontent-ref %}

***

### Font Editor

These settings change the screens where you add and edit fonts. They don't change your site.

#### Default Unit

The unit that new size, line height and letter spacing fields start on in a font's **Custom Selectors**: **PX** (the default), **EM**, **REM**, **PT**, **VW** or **%**.

#### Font Preview Text

The sample text shown for each font variant. The default is "Almost before we knew it, we had left the ground."

#### Font Preview Size

The size of that sample text, in pixels. The default is 16.

***

### Storage

#### Fonts Directory

Where downloaded font files are stored, by default `~/wp-content/uploads/typolab-fonts/`. The field shows **Writable** or **Not writable**. If it's not writable, Kalium can't save font files there, and a link below the field explains how to change the folder's permissions.

***

### Transfer Fonts

Move your fonts from one site to another with an export string.

#### Export Fonts

1. Under **Export Fonts**, tick what to export: **Fonts**, **Font Settings**, or both.
2. Click **Export**.
3. Copy the export string. Kalium also copies it to your clipboard.

**Fonts** is your font list. **Font Settings** is the settings on this screen.

#### Import Fonts

1. On the other site, go to **Kalium** -> **Settings** -> **Typography**.
2. Paste the string into the **Import Fonts** field.
3. Click **Import**.
4. Wait for **Import finished successfully**.

{% hint style="warning" %}
Importing fonts deactivates every font already on the site, then adds the imported ones as new fonts. Kalium downloads their files on the new site.
{% endhint %}

The settings in **Appearance** -> **Customize** -> **Styling** -> **Typography** aren't part of this string. They travel with your Customizer settings instead. A Kalium 4 export string still imports, without its Font Sizes.

{% content-ref url="../troubleshooting/manage-options-in-customizer.md" %}
[manage-options-in-customizer.md](../troubleshooting/manage-options-in-customizer.md)
{% endcontent-ref %}
