---
description: >-
  Translate Kalium on your computer with the Poedit app, and upload the files
  yourself.
---

# Translating with Poedit

[Poedit](https://poedit.net/) is a free app for Windows, macOS and Linux that edits translation files on your computer. You translate Kalium's template file, save it under your language's code, and upload the result.

[Loco Translate](translating-with-loco-translate.md) does the same job from the WordPress dashboard and keeps your files where updates don't reach them. Use Poedit when you'd rather work offline or can't install a plugin.

<figure><img src="../.gitbook/assets/poedit.jpg" alt=""><figcaption></figcaption></figure>

### Translate into a new language

1. Copy `kalium.pot` from the theme's `languages` folder, `wp-content/themes/kalium/languages`, to your computer.
2. Open Poedit and click **Create new**.
3. Select `kalium.pot` and choose your language.
4. Select a line and type its translation in the **Translation** field. Translate only the texts your site shows.
5. Save the file as `kalium-` followed by your language's WordPress locale, for example `kalium-de_DE.po` for German. Poedit creates the `.mo` file beside it.
6. Upload both files to `wp-content/languages/themes` on your site.

Your language's locale is in the **WP Locale** column of [WordPress's translation teams list](https://make.wordpress.org/polyglots/teams/).

### Change an existing translation

A translation installed from Kalium's server is in `wp-content/languages/themes`, as `kalium-` and your locale, with a `.po` and a `.mo` file.

1. Download the `.po` file.
2. Open it in Poedit with **Browse files**.
3. Find the text with `Ctrl+F`, or `Cmd+F` on macOS.
4. Change its **Translation**.
5. Save, and upload both files back to the same folder.

{% hint style="warning" %}
`wp-content/languages/themes` is also where Kalium's translation updates are installed. When Kalium's server has a newer translation for your language, **Update Translations** replaces both files, your changes included. Keep a copy of your `.po` file, or make the change with Loco Translate in its **Custom** location, which updates leave alone.
{% endhint %}

A language Kalium has no translation for gets no such update. Don't upload to the theme's own `languages` folder either way: a theme update replaces it.

### What Poedit doesn't cover

The translation file holds Kalium's own wording. Text you typed into the builder, such as a header button's label, isn't in it: change it where you typed it. On a site in several languages, see [Translating Builder Text](translating-builder-text.md).
