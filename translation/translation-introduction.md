---
description: How Kalium handles translation, and which tool suits your site.
---

# Translation introduction

This page covers the languages Kalium ships translations for, how to install them, and which tool to use to translate a single-language site or run a multilingual one.

Every text Kalium prints can be translated, and the theme works with any language WordPress supports.

### Available Languages

Kalium has translations for 30 languages, downloaded from Kalium's translation server:

| :flag\_de: German       | :flag\_at: German _(AT)_ | :flag\_ch: German _(CH)_     |
| ----------------------- | ------------------------ | ---------------------------- |
| :flag\_fr: French       | :flag\_es: Spanish       | :flag\_al: Albanian          |
| :flag\_it: Italian      | :flag\_nl: Dutch         | :flag\_be: Dutch _(BE)_      |
| :flag\_cn: Chinese (CN) | :flag\_jp: Japanese      | :flag\_kr: Korean            |
| :flag\_se: Swedish      | :flag\_gr: Greek         | :flag\_ru: Russian           |
| :flag\_pl: Polish       | :flag\_lt: Lithuanian    | :flag\_bg: Bulgarian         |
| :flag\_si: Slovenian    | :flag\_pt: Portuguese    | :flag\_br: Portuguese _(BR)_ |
| :flag\_no: Norwegian    | :flag\_tr: Turkish       | :flag\_cz: Czech             |
| :flag\_fi: Finnish      | :flag\_sk: Slovak        | :flag\_ro: Romanian          |
| :flag\_hu: Hungarian    | :flag\_dk: Danish        | :flag\_ua: Ukrainian         |

The current list, with how much of each language is translated, is on the [Kalium Translation Portal](https://translate.kaliumtheme.com/projects/kalium/). For any other language, translate the theme yourself with one of the tools below.

To switch to one of the available languages:

1. Go to **Settings** -> **General** in your WordPress dashboard.
2. Change the **Site Language** to the language you want, for example Deutsch for German.
3. Click **Save Changes**.
4. After a few minutes, go to **Dashboard** -> **Updates**.
5. Click **Update Translations**.

<figure><img src="../.gitbook/assets/update-translations.jpg" alt=""><figcaption></figcaption></figure>

The theme folder ships only the `kalium.pot` template, in `kalium/languages`. The translation for your site's language comes from Kalium's server, through the same **Update Translations** button WordPress uses for its own.

If you find a translation that doesn't seem accurate, report it to [Kalium support](https://kaliumtheme.com/go/kalium-support).

***

### Single Language Sites

If your site runs in one language, you only need to translate the theme's strings. Use one of these:

* **WordPress plugin**: [Loco Translate](https://wordpress.org/plugins/loco-translate/) translates the strings from your WordPress dashboard. See [translating-with-loco-translate.md](translating-with-loco-translate.md "mention").
* **App**: [Poedit](https://poedit.net/) edits the theme's `.po` files on your computer. See [translating-with-poedit.md](translating-with-poedit.md "mention").

***

### Multilingual Sites

A site in several languages needs a multilingual plugin. Kalium works with three:

* [**WPML**](https://kaliumtheme.com/go/wpml): a paid plugin that translates pages, posts, theme strings and more. See [translating-with-wpml.md](translating-with-wpml.md "mention").
* [**Polylang**](https://wordpress.org/plugins/polylang/): a free plugin, with paid add-ons for more features.
* [**TranslatePress**](https://wordpress.org/plugins/translatepress-multilingual/): translates each page as it's shown, from the page itself.

With any of the three, Kalium gives you:

* **The Language Switcher element**, which lists the site's languages in the header, the footer or a menu panel. See [adding-a-language-switcher.md](adding-a-language-switcher.md "mention").
* **Translatable builder text.** The text you type into the header, the footer and the builder layouts, such as a Text element's **Content** or a Button's **Label**, can be translated:
  * **WPML** lists it under **WPML** -> **String Translation**, in the `kalium` domain.
  * **Polylang** lists it under **Languages** -> **Translations**, in the `kalium` group.
  * **TranslatePress** translates it on the page, like the rest of the page's text.

With WPML and Polylang, builder text is listed only after you click **Publish** in the Customizer. See [Translating header, footer and layout text](translating-with-wpml.md#translating-header-footer-and-layout-text).

***

### Contributing to Translations

To translate Kalium into a language that isn't complete yet, or to suggest a better translation:

1. Visit the [Kalium Translation Portal](https://translate.kaliumtheme.com/projects/kalium/), powered by GlotPress.
2. Translate the theme's strings or propose changes to existing translations.

Your contributions are reviewed before they're published.
