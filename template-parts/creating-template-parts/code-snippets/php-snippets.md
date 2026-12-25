---
description: >-
  Run your own PHP without editing functions.php: where a PHP snippet runs,
  Execution Scope, Run Once, and the checks before it goes live.
---

# PHP Snippets

A PHP snippet does what "add this to your functions.php file" asks for, in a place updates don't touch. Kalium tests it before it goes live and switches it off if it fails later. Writing one needs an administrator account.

### Try one

This snippet changes the product page's "Add to cart" button to "Add to bag".

1. Go to **Kalium** -> **Template Parts**, click the **Snippets** tab, then **Add New** and **Create Snippet**.
2. Name it *Change add to cart button text*.
3. Paste the code. **Snippet Type** is already **PHP**, and `<?php` is already there:

```php
add_filter( 'woocommerce_product_single_add_to_cart_text', function () {
	return 'Add to bag';
} );
```

4. Leave **Placement** empty and **Execution Scope** on **Frontend**.
5. Click **Publish** and open a product.

To get the old text back, click **Disable** under the snippet in the list.

### Where it runs

With no **Placement**, a PHP snippet runs as the theme loads, before the page is built. That's the moment for code that registers something: a hook or filter, a shortcode, an image size. Most code you're given belongs here, so leave **Placement** empty when unsure.

With a **Placement**, the code runs at that spot on the page each time the page reaches it. Use one when the snippet prints something: a notice above the checkout button, a line after every post. [Placement](../../settings/placement.md) lists the locations.

A snippet with no placement and with **Execute Conditions** runs later, once WordPress knows which page is being shown. That's too late to register a post type or a taxonomy, so leave the conditions off such a snippet.

### Execution Scope

**Execution Scope** sits under **Snippet Type** while the snippet has no placement.

| Choice | The snippet runs |
| --- | --- |
| **Frontend** (default) | On your public site |
| **Admin** | In the WordPress admin |
| **Everywhere** | In both |

Two kinds of request aren't where you'd expect:

* Background requests the admin's AJAX address serves (`admin-ajax.php`) count as **Admin**, even when a visitor's page sends them. Code that handles one, such as a `wp_ajax_` action, needs **Admin** or **Everywhere**.
* REST API calls, scheduled tasks and the command line count as **Frontend**.

{% hint style="warning" %}
Screenshot needed: a PHP snippet with no placement in the editor, Snippet Settings sidebar open. Show: Type, Snippet Type set to PHP and Execution Scope open on its three choices. Crop out the code block. Caption: "Execution Scope".
{% endhint %}

### Run Once

**Run Once**, under **Snippet Settings**, shows **Run Once Mode**:

* **Once per page load**: with several placements on one page, the code still runs once.
* **Once, then disable**: the code runs a single time and the snippet switches to **Disabled**. For a one-off job, such as a bulk change to some posts. Enable it to run it again.

### What Kalium checks

When you save, the code is checked for syntax errors. With one, the save is refused, the message names the line, and your code stays in the editor.

When you publish, update a published snippet, or enable one from the list, Kalium loads a page of your site in the background with the new code running. If the page loads, the snippet goes live. If it doesn't, the snippet stays off and you see the error with its line.

Some servers don't let a site request its own pages. There the test can't run, the snippet goes live anyway, and a notice says the check was skipped. Look at your site yourself after publishing.

A snippet that passes can still fail later, on a page you didn't test. Kalium then switches it to **Disabled** at once, the page carries on loading, and the list marks the snippet **Error**. [When a Snippet Goes Wrong](troubleshooting-snippets.md) covers what to do next.

{% hint style="warning" %}
Screenshot needed: the Snippets tab of Kalium -> Template Parts with one PHP snippet in the Error state and the pointer on the mark, so the message and line show. Show: that row and the tooltip. Crop out the admin menu. Caption: "A snippet that failed and was switched off".
{% endhint %}
