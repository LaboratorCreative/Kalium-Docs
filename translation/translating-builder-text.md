---
description: >-
  Translate the text you type into the header, footer and builder layouts with
  WPML, Polylang or TranslatePress, and translate template parts.
---

# Translating Builder Text

The text you type into Kalium's builder is saved with your Customizer settings, outside any page, so a multilingual plugin can't find it by itself. Kalium hands it to WPML and Polylang each time you publish the Customizer. TranslatePress needs nothing from Kalium: it translates the page as visitors see it.

On a site in one language there's nothing to translate here. Type the text in your language.

### What you can translate

Every builder field that holds wording, in the header, the footer, the menu panels, the mega menus, the page, blog and store layouts, their cards and your social icons. For example:

* A Text element's **Content**, a Heading's **Text**, a Button's **Label** and the Logo's **Text**
* A Search's **Placeholder**, a Menu Trigger's **Text** and **Text when Open**, and My Account's **Guest Label** and **Customer Label**
* A social icon's **Label**, a Breadcrumb's **Home Label**, the titles and labels of a Post Navigation, and a product tab's **Title**
* The **Link** of a Button, a Heading, the Logo or a social icon, so each language can point to its own address

A label left at its default, such as a Menu Trigger's *Menu* and *Close* or My Account's *Login or Register*, isn't handed over. It prints from Kalium's own translation in each language. Type your own wording into the field to translate it yourself.

### With WPML

You need the **WPML String Translation** add-on.

1. Go to **Appearance** -> **Customize**.
2. Add or change the text in the builder.
3. Click **Publish**.

Each **Publish** registers the text of every builder layout with WPML, in the `kalium` domain. WPML lists registered texts in **WPML** -> **String Translation**, where you can filter by that domain and translate them.

{% hint style="warning" %}
Screenshot needed: on a site with WPML and WPML String Translation, publish the Customizer once, then open WPML -> String Translation and filter by the kalium domain. Show: the domain filter set to kalium and a few rows of builder text, one of them translated. Crop out the WordPress admin menu. Caption: "Builder text in WPML -> String Translation".
{% endhint %}

Text that reached your site another way, with a starter site or an upgrade, is registered at your next **Publish**. Change anything in the Customizer and publish once.

### With Polylang

Kalium hands Polylang the same text, at each **Publish**. Translate it in **Languages** -> **Translations**, in the `kalium` group.

{% hint style="warning" %}
Screenshot needed: on a site with Polylang, publish the Customizer once, then open Languages -> Translations and filter by the kalium group. Show: the group filter set to kalium and a few rows of builder text with a translation field per language. Crop out the WordPress admin menu. Caption: "Builder text in Languages -> Translations".
{% endhint %}

Polylang ties a translation to the text itself. When you change a text in the builder, the new text keeps the old one's translation until you update it there.

### With TranslatePress

Open the page in TranslatePress's editor and translate builder text like the rest of the page. A Text element's **Content** that holds formatting can come up in several pieces.

### Template parts

A header, footer, section or popup built as a [template part](../template-parts/what-are-template-parts.md) is a post, so it isn't in the lists above.

* With WPML, **Template Parts** is a translatable post type. Translate a part as you would a page. Kalium shows the translation in its language, and the original where a language has none. The part's type, placement and display conditions are copied to each translation.
* With TranslatePress, a part's text is translated on the page, like everything else.

Next, give visitors a way to change language: [Adding a Language Switcher](adding-a-language-switcher.md).
