---
description: Add PHP, CSS or JavaScript to your site without touching a single theme file.
---

# Code Snippets

This page covers what snippets are, how to create one, and the settings that apply to every snippet: Execute Conditions, placeholders, the shortcode, the list screen, and the **Snippet Files** and **Snippets Safe Mode** settings.

A common piece of advice is to "add this to your functions.php file." Theme files are replaced when the theme updates, taking your changes with them, and one typo in that file can take the whole site offline.

A **Snippet** is a Template Part that holds code instead of layout: a few lines of PHP, a stylesheet, or a script. It lives in your database rather than a theme file, which means:

* **Updates don't touch it.** Update Kalium as often as you like.
* **You can switch it off** from a list, without editing anything.
* **It switches itself off if it breaks**, so a bad snippet cannot take your site down.
* **You don't need a child theme** for small additions.

<figure><img src="../../../.gitbook/assets/code-snippets-list.png" alt="The Snippets tab of Kalium -> Template Parts listing PHP, CSS and JavaScript snippets with their Placement, Conditions and Shortcode, two of them Disabled"><figcaption><p>Kalium -> Template Parts -> Snippets</p></figcaption></figure>

***

### Before you start

Snippets run real code on your site, so a few habits help:

* **Only add code you understand or trust.** Code from a support reply or the Kalium documentation is fine. Code from a random forum thread deserves more caution.
* **Add one snippet at a time** and check your site after each. If something breaks, you know which one did it.
* **Writing PHP and JavaScript requires an administrator account** (the `manage_options` capability). Other users who can edit Template Parts see those options grayed out by design and can write CSS only.

{% hint style="info" %}
Snippets are part of the Template Parts system, so they need **Template Parts Extension** switched on at **Kalium** -> **Settings** -> **Template Parts**. If the **Kalium** -> **Template Parts** menu is missing entirely, that's the place to look.
{% endhint %}

***

### Creating a snippet

{% stepper %}
{% step %}
### Go to Template Parts

1. In your WordPress dashboard, go to **Kalium** -> **Template Parts**.
2. Switch to the **Snippets** tab.
3. Click **Add New**.
4. In the **Add New Template Part** dialog, **Snippet** is already selected. Click **Create Snippet**.

The editor opens differently from other Template Parts: instead of a blank canvas, you get a single code block with a header that names the language, such as **PHP Snippet**, and a language badge on the right. Nothing else can be added.

<figure><img src="../../../.gitbook/assets/snippet-1.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Name it

Give it a name that describes what the code does. **Hide prices for logged-out visitors** will still make sense in a year; **Snippet 3** will not.
{% endstep %}

{% step %}
### Choose the language

Open the Template Part Settings panel with the **Kalium icon** in the top-right corner. Directly under **Type** you'll find **Snippet Type**, offering:

* **PHP**: changes how WordPress behaves
* **JavaScript**: adds behavior in the browser
* **CSS**: changes how the site looks

You can also click the badge on the code block itself to switch. Your code is kept when you change language.

As a rule of thumb, if it changes how something _looks_, it's CSS. If it changes what your site _does_, it's PHP.

<figure><img src="../../../.gitbook/assets/snippet-2.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Write or paste the code

Type or paste your code into the block. The editor highlights it for the language you chose, and the line numbers are the same ones any error message will refer to.

**For PHP, do not type `<?php`.** The opening tag is shown for you on the first line. If you paste code that begins with it, Kalium removes it for you.

The bar under the editor shows the snippet's file name, built from its slug and ID, such as `hide-prices-for-logged-out-visitors-123.php`. It also has three buttons:

* **Copy** copies the code.
* **Placeholders** lists the values you can insert (see [Placeholders](#placeholders)).
* **Format code** tidies your code to WordPress coding standards. It's optional, and it downloads on first use, so it needs an internet connection. If your code has a syntax error, the message appears next to this button with the line number.

<figure><img src="../../../.gitbook/assets/snippet-3.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Set where it runs

This step depends on the language, and it's the part that most often goes wrong. Each language has its own page:

{% content-ref url="php-snippets.md" %}
[php-snippets.md](php-snippets.md)
{% endcontent-ref %}

{% content-ref url="css-and-javascript-snippets.md" %}
[css-and-javascript-snippets.md](css-and-javascript-snippets.md)
{% endcontent-ref %}
{% endstep %}

{% step %}
### Publish

Click **Publish**.

For PHP snippets, Kalium runs a safety check first: it loads a page of your site in the background with the new code active. If the site loads, the snippet is published. **If it doesn't, the snippet stays switched off and you're shown the error and the line number.** Your site is never left broken.
{% endstep %}
{% endstepper %}

***

### Execute Conditions

Every Template Part has Display Conditions. On a Snippet they're called **Execute Conditions**, and they work the same way with one difference:

**An empty condition list means "no restriction", not "never".** A Section with no conditions never shows. A Snippet with no conditions runs everywhere it's allowed to.

Add conditions when a snippet should only run in some places: a script that belongs on the checkout page, styles that only apply to blog posts. As the panel says, conditions apply on the front end only.

{% content-ref url="../../settings/display-conditions.md" %}
[display-conditions.md](../../settings/display-conditions.md)
{% endcontent-ref %}

***

### Placeholders

Snippets can include placeholders written as `{{NAME}}`, which are swapped for real values every time the code is written out. This keeps site addresses and paths out of your code:

```css
.logo {
	background: url( "{{HOME_URL}}wp-content/uploads/logo.svg" );
}
```

Click **Placeholders** in the snippet's footer to see all 21 with their value on your site, and click one to insert it. They cover your site's addresses (`HOME_URL`, `SITE_URL`, `ADMIN_URL`, `AJAX_URL`, `REST_URL`, `LOGIN_URL`), its folders (`THEME_URL`, `CHILD_THEME_URL`, `CONTENT_URL`, `UPLOADS_URL`, `PLUGINS_URL`), details about the site (`SITE_NAME`, `SITE_DESCRIPTION`, `LOCALE`, `CHARSET`, `WP_VERSION`, `THEME_VERSION`, `YEAR`) and about the snippet itself (`SNIPPET_ID`, `SNIPPET_SLUG`, `RANDOM_ID`).

<figure><img src="../../../.gitbook/assets/snippet-4.jpg" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Your code keeps the `{{NAME}}` tokens; only the output has them filled in. **Moving your site to a new address updates them on its own**, because Kalium rebuilds the snippet whenever what it would write no longer matches what is on disk.
{% endhint %}

***

### Using a snippet inside a page

Every snippet has a shortcode, shown in the **Shortcode** column of the list:

```
[kalium_snippet id="123"]
```

Drop it into any post or page to run the snippet at that spot. PHP output is printed in place.

***

### Managing snippets

The Template Parts list is where you work day to day. On the **Snippets** tab, the **Placement** column shows where each snippet runs. A PHP snippet with no placement shows its **Execution Scope** there instead, such as **Frontend**.

* **Enable / Disable**: switch a snippet off without deleting it. The first thing to try when something goes wrong. Enabling a PHP snippet runs the same safety check as publishing.
* **Duplicate**: copy a snippet before experimenting. The copy is created as Disabled with "(Copy)" in the title, keeping all its settings.
* **State**: a switched-off snippet is labeled **Disabled** next to its title, and one whose code failed is labeled **Error**. Hover an Error for the message and line number.

On the **All** tab, the Type column shows the snippet's language next to its type, for example **Snippet** **PHP**.

***

### Snippet settings in Kalium -> Settings

Two settings at **Kalium** -> **Settings** -> **Template Parts** apply to every snippet. Both appear only while **Template Parts Extension** is on.

**Snippet Files**\
On by default. Kalium stores each snippet as a file in `wp-content/uploads/kalium-snippets/` instead of running it from the database. PHP caches the files, and a failing snippet doesn't put the theme into WordPress's Recovery Mode. Under the switch, the folder is shown with **Writable** or **Not writable**. CSS and JavaScript snippets need it, and a writable folder, for **Enqueue as File**. With it off, or with the folder not writable, snippets still run, from the database.

**Snippets Safe Mode**\
Off by default. Turn it on to stop every snippet from running without disabling any of them, for example while you track down a snippet that breaks the site. A notice on the Template Parts screens reminds you while it's on. If you can't reach your admin, the `KALIUM_SNIPPETS_SAFE_MODE` constant in `wp-config.php` turns it on from outside, and the setting then says it's forced on by that constant.

<figure><img src="../../../.gitbook/assets/code-snippets-settings.png" alt="The Template Parts settings with the Template Parts Extension, Snippet Files and Snippets Safe Mode switches"><figcaption><p>Kalium -> Settings -> Template Parts</p></figcaption></figure>

***

### If something goes wrong

Snippets are built so a mistake is recoverable. If your site is misbehaving after adding one, or you can't reach your admin at all, there is a way back:

{% content-ref url="troubleshooting-snippets.md" %}
[troubleshooting-snippets.md](troubleshooting-snippets.md)
{% endcontent-ref %}
