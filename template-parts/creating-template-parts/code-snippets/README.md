---
description: >-
  Add PHP, CSS or JavaScript to your site as named snippets you switch on and
  off from a list, with no theme file to edit.
---

# Code Snippets

A snippet is a template part that holds code: a few lines of PHP, a stylesheet or a script. It's stored outside the theme's files, so updates leave it alone, and you switch it on and off from a list. Use one whenever instructions say "add this to your functions.php file".

<figure><img src="../../../.gitbook/assets/code-snippets-list.png" alt="The Snippets tab of Kalium -> Template Parts listing PHP, CSS and JavaScript snippets with their Placement, Conditions and Shortcode, two of them Disabled"><figcaption><p>Kalium -> Template Parts -> Snippets</p></figcaption></figure>

### Create a snippet

{% stepper %}
{% step %}
#### Create it

1. Go to **Kalium** -> **Template Parts**.
2. Click the **Snippets** tab.
3. Click **Add New**. **Snippet** is already selected in the dialog.
4. Click **Create Snippet**.

The editor holds one code block and nothing else.

<figure><img src="../../../.gitbook/assets/snippet-1.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Name it

Enter a title that says what the code does, for example *Hide prices for logged-out visitors*. **Snippet Description**, under the code, takes a longer note for whoever opens the snippet next.
{% endstep %}

{% step %}
#### Choose the language

Click the Kalium icon at the top right of the editor. Under **Type**, set **Snippet Type**:

* **PHP** changes what your site does.
* **JavaScript** adds behavior in the browser.
* **CSS** changes how the site looks.

The badge on the code block switches the language too. Your code stays when you switch.

<figure><img src="../../../.gitbook/assets/snippet-2.jpg" alt=""><figcaption></figcaption></figure>

PHP and JavaScript need an administrator account. Other users who can edit template parts can write CSS only.
{% endstep %}

{% step %}
#### Paste the code

Type or paste the code into the block. For PHP, leave out `<?php`: the first line already shows it, and a pasted one is removed.

<figure><img src="../../../.gitbook/assets/snippet-3.jpg" alt=""><figcaption></figcaption></figure>

The bar under the code has three buttons: **Copy**, **Placeholders** and **Format code**, which tidies the code and shows a syntax error with its line number.
{% endstep %}

{% step %}
#### Set where it runs

This depends on the language:

* [PHP](php-snippets.md) usually needs nothing set.
* [CSS and JavaScript](css-and-javascript-snippets.md) need a **Placement**, and get one when you pick the language.
{% endstep %}

{% step %}
#### Publish

Click **Publish**. Kalium tests a PHP snippet first and keeps it off if the site doesn't load with it.
{% endstep %}
{% endstepper %}

### Run it on some pages only

**Execute Conditions** are a snippet's Display Conditions. With none, the snippet runs everywhere. Add one to limit it: a script for the checkout page, styles for blog posts only. They apply on the front end only.

{% hint style="warning" %}
Screenshot needed: a snippet in the editor with the Snippet Settings sidebar open and Execute Conditions holding one condition, WooCommerce -> Is -> Checkout Page. Show: Snippet Type, Execute Conditions and Placement. Crop out the code block. Caption: "Execute Conditions on a snippet".
{% endhint %}

[Display Conditions](../../../builder/display-conditions.md) lists every rule.

### Placeholders

A placeholder such as `{{HOME_URL}}` is replaced by its value on your site, which keeps addresses out of your code:

```css
.logo {
	background: url( "{{HOME_URL}}wp-content/uploads/logo.svg" );
}
```

Click **Placeholders** under the code for all 21, each with its current value, and click one to insert it. They cover the site's addresses and folders, its name and language, the year, and the snippet's own ID. Move the site to a new address and they follow.

<figure><img src="../../../.gitbook/assets/snippet-4.jpg" alt=""><figcaption></figcaption></figure>

### Run a snippet inside a page

```
[kalium_snippet id="123"]
```

The **Shortcode** column of the list shows each snippet's shortcode. Put it in a post or page and the snippet runs at that spot, with a PHP snippet's output printed in place. [Shortcodes](../../../other/shortcodes.md) covers passing values to the code.

### Snippets in the list

On the **Snippets** tab, the **Placement** column shows where each snippet runs. A PHP snippet with no placement shows its **Execution Scope** there.

* **Disable** switches a snippet off without deleting it, and **Enable** switches it back on. Enabling a PHP snippet tests it again.
* **Duplicate** makes a copy that starts **Disabled**. Use it before you experiment.
* A snippet whose code failed is marked **Error**. Hover the mark for the message and the line.

### Snippet files

Kalium saves each snippet as a file in `wp-content/uploads/kalium-snippets/` so servers and browsers can cache it. **Snippet Files**, in **Kalium** -> **Settings** -> **Template Parts**, turns that off: [What are Template Parts?](../../what-are-template-parts.md) has the three switches of that screen.

If a snippet ever breaks something, [When a Snippet Goes Wrong](troubleshooting-snippets.md) gets you back.
