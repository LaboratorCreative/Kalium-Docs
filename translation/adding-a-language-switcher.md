---
description: >-
  Add the Language Switcher element to the header, footer or a menu panel, pick
  one of its seven Designs and set how it lists the site's languages.
---

# Adding a Language Switcher

The **Language Switcher** is a builder element that links to the current page in each of the site's languages. This page covers adding it to the header and other places, its seven Designs, and its settings.

It works with **WPML**, **Polylang** and **TranslatePress**, and reads the languages from whichever one is active. Set up the languages in the plugin first. See [Translation introduction](translation-introduction.md#multilingual-sites).

***

### Add it to the header

1. Go to **Appearance** -> **Customize** -> **Header**.
2. Click **Global Header**, or the custom header you want to edit.
3. In the dock, click the **+** at the top of the column where the switcher should go, for example the column that holds the **Menu**.
4. Click **Language Switcher**, in the **Site** group.
5. In **Design**, pick one of the seven designs.
6. Change any other settings.
7. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: the add list open in a Main Row column of the Global Header, with Language Switcher in the Site group.
{% endhint %}

Adding, moving and removing elements work the same way in every layout. See [How the Builder Works](../builder/README.md#add-an-element).

{% hint style="info" %}
**Language Switcher** is grayed out in the add list until WPML, Polylang or TranslatePress is active. Its warning reads *No multilingual plugin is active.*
{% endhint %}

#### Other places it can go

The element is offered wherever the header's elements are:

* **The header**, in any of its three rows. A **Top Row** is a common place. See [Header Layout](../general/header/header-layout/README.md).
* **The footer**, in its **Footer Layout**. See [Footer](../general/footer/README.md).
* **The Mobile Menu**, inside one of its groups. See [Mobile Menu](../general/header/mobile-menu.md).
* **The Fullscreen Menu, Off-Canvas Side Menu and Off-Canvas Top Menu** panels. See [Menu Panels](../general/header/menu-panels.md).

In the **Mobile Menu** and the **Off-Canvas Side Menu**, the element starts on the **List** design, since they stack their content.

***

### Designs

**Design**, the first setting on the **Content** tab, picks a look from seven wireframes. A design sets the starting values of the other options. You can change any of them afterwards.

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
Screenshot needed: the Design wireframes on the Language Switcher's Content tab, all seven visible.
{% endhint %}

{% hint style="info" %}
Switching **Design** moves only the settings you haven't changed. A setting you changed yourself keeps your value.
{% endhint %}

***

### Content tab

* **Direction**: **Horizontal** or **Vertical**. Shown for the designs that list every language.
* **Label**: how each language is named. **Native Name** (the default, for example *Français*), **Translated Name** (in the current page's language, for example *French*), **Code** (for example *FR*), **Native Name (Translated Name)**, **Translated Name (Native Name)**, **None** or **Custom**. With **None**, the name is still read out by screen readers.
* **Custom Label**: shown with **Custom**. Type the label with placeholders, such as `{name} ({CODE})`. The placeholders are `{name}` (the native name), `{translated}` (the translated name), `{code}` and `{locale}`. A placeholder written in capitals prints in capitals.
* **Flag**: shows each language's flag. On by default.
* **Hide Current Language**: leaves the current language out of the list. In a dropdown design, the current language still shows as the item that opens it.
* **Opens On**: **Hover** or **Click**, for the dropdown designs. Hover becomes a click on mobile.
* **Alignment**: **Start**, **Center** or **End**, where the dropdown sits under the current language.
* **Missing Translations**: what to do with a language the page has no translation in. See [Missing translations](#missing-translations).

The **Caret** section, for the dropdown designs, sets the arrow beside the current language: **Caret** (**None**, **Arrow**, **Caret** or **Plus**) and **Turns when Open**.

***

### Style tab

* **Links**: **Display** (**Plain**, **Animated** or **Buttons**), **Animation in Dropdown**, the **Link** colors for **Normal**, **Hover** and **Active**, **Size** (from **Extra small** to **Extra large**, or **Custom** with a **Custom Size**), **Gap**, and **Separator** (**None**, **Slash**, **Dot** or **Line**) between languages in a horizontal line.
* **Flag**: **Flag Size**, **Flag Shape** (**Rectangle** or **Circle**), **Fade Other Flags** and **Ring on Current Flag**. Shown while **Flag** is on.
* **Current Language**: **Check Mark** and **Bold**. Shown while **Hide Current Language** is off.
* **Items**: each language's **Padding** and **Radius**, and its **Border** for **Normal**, **Hover** and **Active**. With **Buttons**, also each state's **Background** and **Text**.
* **Frame**: a box around all the languages, with **Background**, **Border**, **Radius** and **Padding**.
* **Dropdown**: for the dropdown designs, the panel's **Background**, **Link** colors, **Border**, **Radius**, **Shadow**, **Padding**, **Min Width** and **Distance**, and each row's **Item Spacing**, **Item Padding**, **Item Radius**, **Item Background** and **Item Border**.
* **Sticky Header** and **Transparent Header**: the **Link** colors while the header is stuck or transparent. Shown while the header has those features on.

The **Content** tab's **Responsive** section holds **Visible On**, and the **Advanced** tab the settings every element shares, such as **Layout**, **Border** and **Custom CSS**. See [Element Settings](../builder/element-settings.md).

In the header, a row's **Menu Links** colors also color the Language Switcher, unless you set its own **Link** colors. See [Header Layout](../general/header/header-layout/README.md#row-settings).

***

### Missing translations

A page that isn't translated into every language can still link to those languages. **Missing Translations** decides how:

* **Plugin Setting** (the default): follows the multilingual plugin's own choice. In WPML, that's the language switcher options under **WPML** -> **Languages**.
* **Link to Home Page**: lists the language and links it to that language's home page.
* **Skip**: leaves the language out on that page.

TranslatePress translates every page, so with it no language is ever missing.

***

### Other ways to add a switcher

WPML has its own switchers too, outside Kalium's builder:

* The **WPML Language Switcher** widget, in **Appearance** -> **Widgets**. Show its widget area in the footer or a menu panel with the **Widget Area** element.
* The `[wpml_language_switcher]` shortcode, in a post or page. See [WPML's documentation](https://wpml.org/documentation/getting-started-guide/language-setup/language-switcher-options/adding-language-switchers-using-php-and-shortcodes/) for its options.

Polylang and TranslatePress have switchers of their own as well. The **Language Switcher** element is the one that takes Kalium's header colors, sticky and transparent states.

***

### When the switcher doesn't behave

<details>

<summary>The element is grayed out</summary>

No multilingual plugin is active. Activate WPML, Polylang or TranslatePress.

</details>

<details>

<summary>The element shows nothing on the site</summary>

The plugin returned no languages for that page. Check that the plugin has more than one language set up. With **Missing Translations** on **Skip**, a page translated into no other language lists only the current one. In a design that lists every language, **Hide Current Language** then leaves nothing to show.

</details>

<details>

<summary>A language links to the home page instead of the page</summary>

The page has no translation in that language. Translate the page, or set **Missing Translations** to **Skip**.

</details>

<details>

<summary>My changes aren't on the site</summary>

Click **Publish**. The preview updates as you work, but nothing is saved until you publish.

</details>
