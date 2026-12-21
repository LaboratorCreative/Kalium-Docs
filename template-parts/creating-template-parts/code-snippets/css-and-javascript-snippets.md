---
description: Add styles and scripts to your site, with control over how they load.
---

# CSS and JavaScript Snippets

CSS snippets change how your site looks. JavaScript snippets add behavior in the browser. Both work the same way and share most of their settings, so this page covers them together.

Anyone who can edit Template Parts can write **CSS** snippets. **JavaScript** requires an administrator account.

***

### The one rule that catches everyone

**A CSS or JavaScript snippet with no Placement does not run at all.**

This is the opposite of PHP, where an empty placement is normal and usually correct. Styles and scripts have to be attached to the page, and the placement is what attaches them.

Kalium handles this for you: **when you switch a snippet to CSS or JavaScript and it has no placement, it's given one automatically**, **Enqueue Scripts** for CSS and **WP Footer** for JavaScript. Leave it alone and everything works. But if you clear the placement, or you're editing an older snippet, this is the first thing to check when nothing happens.

<figure><img src="../../../.gitbook/assets/custom-css.jpg" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Enqueue Scripts** is in the **Head** group of the location list, the standard spot where WordPress loads styles. **WP Footer** is in the **Footer** group and runs a script at the end of the page, where the theme's own JavaScript API, `kalium()`, is available.
{% endhint %}

***

### CSS vs. Additional CSS

WordPress already has a box for custom CSS at **Appearance** -> **Customize** -> **Additional CSS**.

**Use Additional CSS** for a handful of quick tweaks. It's fewer clicks and it previews live in the Customizer.

**Use a CSS snippet** when you want:

* **Conditions**: styles that only load on the shop, or only for logged-in visitors
* **Organization**: several named snippets instead of one long box
* **A separate file**: better for browser caching on a large stylesheet
* **Media targeting**: styles only for print, or only below a screen width

For three lines, use Additional CSS.

{% content-ref url="../../../other/custom-css.md" %}
[custom-css.md](../../../other/custom-css.md)
{% endcontent-ref %}

***

### JavaScript from the Customizer

**Appearance** -> **Customize** -> **General** -> **Custom JavaScript** opens with a **Code Snippets** button, which opens the **Snippets** tab of **Kalium** -> **Template Parts** in a new tab. New JavaScript belongs in a snippet. The **Header JavaScript** and **Footer JavaScript** boxes below the button are listed under **Legacy** and keep working for code you added there before. The button shows only while **Template Parts Extension** is on.

***

### Settings for CSS snippets

Under **Snippet Settings**:

**Enqueue as File**\
Loads your styles from their own file rather than printing them into the page. The browser can then cache the file across page views, which is worth doing for anything longer than a few lines. This option appears only while **Snippet Files** is on in **Kalium** -> **Settings** -> **Template Parts** and the snippets folder can be written to.

**Media**\
Limits the styles to a particular context, using the same values as a stylesheet's media attribute. Leave it empty to apply everywhere. Useful values:

| Value | Applies to |
| --- | --- |
| `print` | Only when the page is printed |
| `(max-width: 768px)` | Only on screens narrower than 768px |
| `(min-width: 1200px)` | Only on wide screens |
| `screen` | Screens but not print |

<figure><img src="../../../.gitbook/assets/custom-css-1.jpg" alt=""><figcaption></figcaption></figure>

***

### Settings for JavaScript snippets

**Enqueue as File**\
As above, loads the script from its own file instead of printing it inline, and appears under the same conditions. **Loading** and **Dependencies** appear only once this is on. **ES Module** is always available.

**ES Module**\
Lets your code use modern `import` and `export` syntax. Turn this on only if the code you're adding needs it. Most snippets don't.

**Loading**\
How the browser should handle the script. **Blocking** is the default.

* **Blocking**: the page waits for the script before continuing. Only for code that must run before anything renders.
* **Async**: the script loads alongside the page and runs as soon as it's ready. Order is not guaranteed.
* **Defer**: the script loads alongside the page and runs after it's built. This is the safest choice for most scripts.

Turning on **ES Module** switches _Blocking_ to _Defer_ automatically, because a module cannot block.

**Dependencies**\
Script handles that must load before yours, separated by commas. The one you'll most likely use is `jquery`: if your code starts with `jQuery(` or `$(`, put `jquery` here.

<figure><img src="../../../.gitbook/assets/js-snippet.jpg" alt=""><figcaption></figcaption></figure>

***

### Loading styles only where you need them

Unlike Additional CSS, a snippet doesn't have to load everywhere.

Say you have a long stylesheet that only applies to your shop. Add **Execute Conditions**:

* _WooCommerce_ -> _Shop Archive_, joined with **OR**
* _WooCommerce_ -> _Product Page_

Now those styles load on shop pages and nowhere else, and every other page on your site stays that bit lighter.

{% content-ref url="../../settings/display-conditions.md" %}
[display-conditions.md](../../settings/display-conditions.md)
{% endcontent-ref %}

***

### A worked example

Hiding the page title on one page, here a page called "Contact" whose layout shows the title:

{% stepper %}
{% step %}
#### Create the snippet

1. Go to **Kalium** -> **Template Parts**, open the **Snippets** tab and click **Add New**.
2. In the dialog, click **Create Snippet**.
3. Name it **Hide title on the contact page**.
{% endstep %}

{% step %}
#### Add the code

1. Set **Snippet Type** to **CSS**.
2. Add the code:

```css
.entry-title {
	display: none;
}
```
{% endstep %}

{% step %}
#### Load it on the Contact page only

1. Leave **Placement** as **Enqueue Scripts**. It's already set.
2. In **Execute Conditions**, add the condition **Singular Content**, **Is**, **Single Page**, and choose the Contact page.
{% endstep %}

{% step %}
#### Publish

Click **Publish**.
{% endstep %}
{% endstepper %}

The title is hidden on that page and nowhere else. `.entry-title` is the class of the **Post Title** element, so on that page the rule also hides any other post titles, such as those in a Blog Posts element.

***

### Common questions

<details>

<summary>My CSS snippet does nothing.</summary>

Check **Placement**. Empty means it never loads. Set it to **Enqueue Scripts**.

</details>

<details>

<summary>My JavaScript says <code>kalium</code> is not defined.</summary>

The snippet is placed at **Enqueue Scripts**, before the theme's API is available. Change its **Placement** to **WP Footer**.

</details>

<details>

<summary>My styles load but are ignored.</summary>

Something more specific is overriding them. This is normal CSS behavior rather than a snippet problem: a more specific selector wins.

</details>

<details>

<summary>My JavaScript throws an error about <code>$</code>.</summary>

Add `jquery` to **Dependencies**, or write `jQuery` in full instead of `$`.

</details>

<details>

<summary>The script runs before the page is ready.</summary>

Set **Loading** to **Defer**.

</details>

<details>

<summary>I can't choose JavaScript.</summary>

JavaScript and PHP require an administrator account. CSS is available to anyone who can edit Template Parts.

</details>

<details>

<summary>I don't see Enqueue as File.</summary>

**Snippet Files** is switched off, or the snippets folder isn't writable. Check **Kalium** -> **Settings** -> **Template Parts**: the line under the setting says whether the folder is **Writable** or **Not writable**.

</details>
