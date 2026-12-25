---
description: >-
  Add the Language Switcher element to the header, footer or a menu panel, pick
  one of its seven Designs and set how it lists the site's languages.
---

# Adding a Language Switcher

The **Language Switcher** is a builder element that links to the current page in each of your site's languages. It works with WPML, Polylang and TranslatePress, and reads the languages from whichever one is active, so set them up in the plugin first. See [Translating Your Site](translation-introduction.md#sites-in-several-languages).

### Add it to the header

1. Go to **Appearance** -> **Customize** -> **Header**.
2. Click **Global Header**, or the custom header you want to edit.
3. In the dock, click the **+** at the top of the column where the switcher should go, for example the column that holds the **Menu**.
4. Click **Language Switcher**, in the **Site** group.
5. In **Design**, pick one of the seven designs.
6. Change any other settings.
7. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: on a site with a multilingual plugin active, open Appearance -> Customize -> Header -> Global Header and click the + of a Main Row column. Show: the add list with Language Switcher enabled in the Site group, and the dock column it belongs to. Crop out the site preview. Caption: "Language Switcher in the add list".
{% endhint %}

Until WPML, Polylang or TranslatePress is active, **Language Switcher** is grayed out in the add list, with the note *No multilingual plugin is active.* Adding and moving elements works the same in every layout, as [Building a Layout](../builder/building-a-layout.md) shows.

#### Other places it can go

The element is offered wherever the header's elements are:

* The header, in any of its three rows. A **Top Row** is a common place. See [Header Layout](../general/header/header-layout/README.md).
* The footer, in its **Footer Layout**. See [Footer Layout](../general/footer/footer-layout.md).
* The **Mobile Menu**, inside one of its groups. See [Mobile Menu](../general/header/mobile-menu.md).
* The **Fullscreen Menu**, **Off-Canvas Side Menu** and **Off-Canvas Top Menu** panels. See [Menu Panels](../general/header/menu-panels.md).

In the **Mobile Menu** and the **Off-Canvas Side Menu**, the element starts on the **List** design, since they stack their content.

### Designs

**Design**, the first setting on the **Content** tab, picks a look from seven wireframes.

| Design | What it shows |
| --- | --- |
| **Menu Panel** | The current language, with a dropdown of the others. This is the default. |
| **Light Card** | The current language, with a light dropdown card that lists every language, the current one bold and checked. |
| **Codes** | The language codes in a line, small, separated by a slash, with the current one bold. |
| **Flags** | Round flags in a line, with no names. The other flags fade until hovered, and the current one has a ring. |
| **Segmented** | The codes as buttons in a thin frame, the current one filled. |
| **Flag and Name** | Each language's flag and name, in a line. |
| **List** | The languages stacked, one per line, the current one bold and checked. |

**Menu Panel** and **Light Card** open as a dropdown. The other five list every language at once.

{% hint style="warning" %}
Screenshot needed: select a Language Switcher element in the header builder and open its Content tab. Show: the Design setting with all seven wireframes, Menu Panel selected. Crop out the site preview and the settings below Design. Caption: "The seven designs to pick from".
{% endhint %}

{% hint style="warning" %}
Screenshot needed: a header on a site with three languages, captured once per design and composed into one image, top to bottom in the table's order. Show: the switcher alone in each strip, with a dropdown design open. Crop out the rest of the header. Caption: "The seven designs on a site".
{% endhint %}

A design sets the starting values of the other options, and you can change any of them afterwards. Switching **Design** later moves only the settings you haven't changed yourself.

### Content tab

* **Direction**: **Horizontal** or **Vertical**. Shown for the designs that list every language.
* **Label**: how each language is named. **Native Name** (the default, for example *Français*), **Translated Name** (in the current page's language, for example *French*), **Code** (for example *FR*), **Native Name (Translated Name)**, **Translated Name (Native Name)**, **None** or **Custom**. With **None**, screen readers still read the name.
* **Custom Label** (shown with **Custom**): the label, written with placeholders, such as `{name} ({CODE})`. The placeholders are `{name}` (the native name), `{translated}` (the translated name), `{code}` and `{locale}`. A placeholder written in capitals prints in capitals.
* **Flag**: shows each language's flag. On by default.
* **Hide Current Language**: leaves the current language out of the list. In a dropdown design, it still shows as the item that opens the dropdown.
* **Opens On**: **Hover** or **Click**, for the dropdown designs. Hover becomes a click on mobile.
* **Alignment**: **Start**, **Center** or **End**, where the dropdown sits under the current language.
* **Missing Translations**: what to do with a language the page has no translation in. See [Missing translations](#missing-translations).

The **Caret** section, for the dropdown designs, sets the arrow beside the current language: **Caret** (**None**, **Arrow**, **Caret** or **Plus**) and **Turns when Open**.

### Style tab

* **Links**: **Display** (**Plain**, **Animated** or **Buttons**), **Animation in Dropdown**, the **Link** colors for **Normal**, **Hover** and **Active**, **Size** (from **Extra small** to **Extra large**, or **Custom** with a **Custom Size**), **Gap**, and **Separator** (**None**, **Slash**, **Dot** or **Line**) between languages in a horizontal line.
* **Flag** (shown while **Flag** is on): **Flag Size**, **Flag Shape** (**Rectangle** or **Circle**), **Fade Other Flags** and **Ring on Current Flag**.
* **Current Language** (shown while **Hide Current Language** is off): **Check Mark** and **Bold**.
* **Items**: each language's **Padding** and **Radius**, and its **Border** for **Normal**, **Hover** and **Active**. With **Buttons**, also each state's **Background** and **Text**.
* **Frame**: a box around all the languages, with **Background**, **Border**, **Radius** and **Padding**.
* **Dropdown**: for the dropdown designs, the panel's **Background**, **Link** colors, **Border**, **Radius**, **Shadow**, **Padding**, **Min Width** and **Distance**, and each row's **Item Spacing**, **Item Padding**, **Item Radius**, **Item Background** and **Item Border**.
* **Sticky Header** and **Transparent Header** (shown while the header has those features on): the **Link** colors while the header is stuck or transparent.

**Visible On** is in the **Content** tab's **Responsive** section, and the **Advanced** tab holds the settings every element shares, covered in [Element Settings](../builder/element-settings.md).

In the header, a row's **Menu Links** colors also color the Language Switcher, unless you set its own **Link** colors. See [Header Layout](../general/header/header-layout/README.md).

### Missing translations

A page that isn't translated into every language can still link to those languages. **Missing Translations** decides how:

* **Plugin Setting** (the default): follows the multilingual plugin's own choice. In WPML, that's the language switcher options under **WPML** -> **Languages**.
* **Link to Home Page**: lists the language and links it to that language's home page.
* **Skip**: leaves the language out on that page.

TranslatePress translates every page, so with it no language is ever missing.

### Other ways to add a switcher

The three plugins have switchers of their own, outside Kalium's builder. WPML's, for example:

* The **WPML Language Switcher** widget, in **Appearance** -> **Widgets**. Show its widget area in the footer or a menu panel with the **Widget Area** element.
* The `[wpml_language_switcher]` shortcode, in a post or page. See [WPML's documentation](https://wpml.org/documentation/getting-started-guide/language-setup/language-switcher-options/adding-language-switchers-using-php-and-shortcodes/) for its options.

The **Language Switcher** element is the one that takes Kalium's header colors and its sticky and transparent states.

A **Custom Label** is translated like the rest of your header's text. See [Translating Builder Text](translating-builder-text.md).
