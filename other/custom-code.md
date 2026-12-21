---
description: >-
  Where custom PHP, CSS and JavaScript belongs, and why it should never go in a
  theme file.
---

# Adding Custom Code

Sooner or later you'll be handed a piece of code (from a support reply, a plugin's documentation, a tutorial) with instructions to add it to your site. This page covers the places Kalium gives you for it and which one to pick.

***

### The one rule

{% hint style="danger" %}
**Never edit the theme's files directly.**

Files in the Kalium theme folder are replaced every time the theme updates, taking your changes with them.
{% endhint %}

Everything below is a way of adding code that survives updates.

***

### Where to put what

| What you have | Where it goes |
| --- | --- |
| A few lines of CSS | **Appearance** -> **Customize** -> **Additional CSS** |
| CSS for one page only | The **Custom CSS** panel of that page's **Kalium** sidebar |
| More CSS, or CSS that should only load on some pages | A **CSS Snippet** |
| PHP, the "add this to functions.php" kind | A **PHP Snippet** |
| JavaScript | A **JavaScript Snippet** |
| A tracking or verification tag from another service | A **JavaScript Snippet**, or **Appearance** -> **Customize** -> **General** -> **Custom JavaScript** |
| Template file changes, or a large amount of code | A **child theme** |

***

### A few lines of CSS

**Appearance** -> **Customize** -> **Additional CSS** is the quickest route. You see the result live as you type, and it's saved with your theme settings.

Best for small, site-wide visual tweaks.

{% content-ref url="custom-css.md" %}
[custom-css.md](custom-css.md)
{% endcontent-ref %}

***

### CSS for one page only

1. Open the post or page in the block editor.
2. Click the **Kalium** icon in the editor's top bar.
3. Open the **Custom CSS** panel.
4. Enter the CSS, without `<style>` tags.
5. Save the post or page.

The styles apply to that page and nowhere else. Posts, pages and portfolio items have the panel. TODO(verify): whether products show it, since WooCommerce edits them in the classic editor (conflict C4). Write `{{ID}}` where you need the page's ID.

{% content-ref url="kalium-sidebar.md" %}
[kalium-sidebar.md](kalium-sidebar.md)
{% endcontent-ref %}

***

### PHP, JavaScript, or anything larger: use Snippets

**Snippets** are Kalium's home for custom code. A snippet is a template part that holds code instead of a layout. It lives in your database rather than a theme file, which means updates can't touch it, you can switch it off from a list, and, for PHP, **it switches itself off if it breaks**, so a bad snippet can't take your site down.

Use one whenever someone tells you to "add this to your functions.php file". The result is the same, without the risk.

1. Go to **Kalium** -> **Template Parts**.
2. Switch to the **Snippets** tab.
3. Click **Add New**.

Snippets need **Template Parts Extension** switched on at **Kalium** -> **Settings** -> **Template Parts**.

{% content-ref url="../template-parts/creating-template-parts/code-snippets/" %}
[code-snippets](../template-parts/creating-template-parts/code-snippets/)
{% endcontent-ref %}

Snippets also do things Additional CSS can't:

* **Run only on some pages**: styles for the shop, a script for the checkout
* **Load from a file**, so browsers can cache them
* **Stay organized** as named, separate pieces rather than one long box

***

### Tracking codes and verification tags

Analytics, a chat widget or a site verification meta tag usually come as a snippet of code to paste into your site's head or footer. A **JavaScript Snippet** is the best home for them: it can load only where it's needed and be switched off from the list.

**Appearance** -> **Customize** -> **General** -> **Custom JavaScript** still has two boxes for them. While Template Parts is on, the section opens with a **Code Snippets** button, and the two boxes sit below it under **Legacy**.

**Header JavaScript**\
Goes inside the page's `<head>`. Most services that give you a snippet ask for it here, and anything that must load before the page renders belongs here.

**Footer JavaScript**\
Goes just before the end of the page. Better for anything that doesn't need to run immediately, because it doesn't hold up the page.

Both accept JavaScript and HTML, so you can paste a complete `<script>` tag exactly as the service gives it to you.

<figure><img src="../.gitbook/assets/custom-code-custom-javascript.png" alt="The Custom JavaScript section with the Code Snippets button and its list at the top, and the Header JavaScript and Footer JavaScript boxes under Legacy"><figcaption><p>General -> Custom JavaScript</p></figcaption></figure>

{% hint style="info" %}
**Use the footer box unless the service tells you otherwise.** Scripts in the head delay your page from appearing; scripts in the footer don't.

**Shortcodes don't work in these boxes.** They take script and markup, not shortcodes.
{% endhint %}

***

### When you need a child theme

Snippets cover most needs. A child theme is worth the extra setup when:

* You need to **change a template file**, the actual HTML structure of a page
* You have **a lot** of custom code and want it in real files, in version control
* You're a developer, and you'd rather work in an editor than a browser

{% content-ref url="../getting-started/installation/child-theme.md" %}
[child-theme.md](../getting-started/installation/child-theme.md)
{% endcontent-ref %}

{% hint style="info" %}
You don't need a child theme just to add a few lines of code. For small additions a snippet is simpler and safer.
{% endhint %}

***

### Before you paste code from the internet

**Add one piece at a time**, and check your site after each. If something breaks, you'll know exactly what caused it.

**Be careful where the code comes from.** Code from Kalium's documentation or a support reply is fine. Code from an unfamiliar forum thread deserves a closer look. It runs with full access to your site.

**Use PHP snippets rather than editing files.** Kalium checks a PHP snippet before publishing it, and disables it if it fails later. A file edit has neither safeguard.

**Keep a backup.** Kalium doesn't back up your site before your own changes. Use a backup plugin or your host's backup tool. **Version Control** can reinstall the theme's files, but it doesn't touch your settings, content or code you added.

{% content-ref url="../getting-started/theme-settings/version-control.md" %}
[version-control.md](../getting-started/theme-settings/version-control.md)
{% endcontent-ref %}

***

### If custom code isn't doing anything

<details>

<summary>CSS is ignored.</summary>

Something more specific is overriding it, normal CSS behavior. A caching plugin can also serve an old stylesheet; clear your caches.

</details>

<details>

<summary>A PHP snippet does nothing.</summary>

Check it's published and not showing an **Error** status, and check its **Execution Scope**.

</details>

<details>

<summary>A CSS or JavaScript snippet does nothing.</summary>

It needs a **Placement**. Set CSS to **Enqueue Scripts** and JavaScript to **WP Footer**.

</details>

{% content-ref url="../template-parts/creating-template-parts/code-snippets/troubleshooting-snippets.md" %}
[troubleshooting-snippets.md](../template-parts/creating-template-parts/code-snippets/troubleshooting-snippets.md)
{% endcontent-ref %}
