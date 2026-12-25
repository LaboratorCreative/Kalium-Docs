---
description: >-
  Where your own CSS, PHP, JavaScript and third-party tags go so they survive
  theme updates.
---

# Adding Custom Code

An update replaces every file in the Kalium theme folder, so code you add to a theme file is gone after the next one. The places below keep your code through updates.

### Which place for which code

| What you have | Where it goes |
| --- | --- |
| A few lines of CSS for the whole site | [Additional CSS](#additional-css) |
| CSS for one page | The **Custom CSS** panel of that page's [Kalium sidebar](kalium-sidebar.md) |
| More CSS, or CSS for some pages only | A [CSS snippet](../template-parts/creating-template-parts/code-snippets/css-and-javascript-snippets.md) |
| PHP, the "add this to functions.php" kind | A [PHP snippet](../template-parts/creating-template-parts/code-snippets/php-snippets.md) |
| JavaScript | A [JavaScript snippet](../template-parts/creating-template-parts/code-snippets/css-and-javascript-snippets.md) |
| A tag from another service, such as `<script src="...">` or `<meta>` | [Header JavaScript or Footer JavaScript](#tags-from-other-services) |
| Changes to a template file, or code you keep in version control | A [child theme](../getting-started/installation/child-theme.md) |

Snippets are where most code belongs. Each one has a name and an on/off switch, can run on chosen pages only, and a PHP snippet that breaks switches itself off. [Code Snippets](../template-parts/creating-template-parts/code-snippets/README.md) starts from zero.

Whatever you add, add one piece at a time and look at the site after each.

### Additional CSS

1. Go to **Appearance** -> **Customize** -> **Additional CSS**, in the **WordPress Core** group.
2. Type your CSS. The preview follows as you type.
3. Click **Publish**.

<figure><img src="../.gitbook/assets/custom-css-additional-css.png" alt="The WordPress Core group of the Customizer's main panel, with Additional CSS outlined and marked 2"><figcaption><p>WordPress Core -> Additional CSS</p></figcaption></figure>

WordPress keeps Additional CSS with the active theme. If you activate another theme, the Kalium child theme included, the box starts empty there, so copy your CSS across first.

### Tags from other services

Analytics, chat widgets and site verification usually come as a tag to paste into the page's head or footer. Where it goes depends on what you were given:

* JavaScript alone, with no `<script>` around it: a JavaScript snippet.
* A whole tag, such as `<script async src="..."></script>`, `<meta ...>` or `<noscript>`: **Header JavaScript** or **Footer JavaScript**, in **Appearance** -> **Customize** -> **General** -> **Custom JavaScript**. Both boxes take tags as the service gives them. A JavaScript snippet takes JavaScript only, and a pasted tag is an error there.

<figure><img src="../.gitbook/assets/custom-code-custom-javascript.png" alt="The Custom JavaScript section with the Code Snippets button and its list at the top, and the Header JavaScript and Footer JavaScript boxes under Legacy"><figcaption><p>General -> Custom JavaScript</p></figcaption></figure>

**Header JavaScript** prints in the page's `<head>` and **Footer JavaScript** before the end of the page. Use the footer box unless the service asks for the head, because a script in the head holds up the page.

The two boxes sit under **Legacy**, below a **Code Snippets** button that opens your snippets.

### A child theme

A child theme is worth its setup when you change a template file, or when you have enough code to want it in files and version control. For a few lines of PHP, a snippet is less work and safer: [Child Theme](../getting-started/installation/child-theme.md).
