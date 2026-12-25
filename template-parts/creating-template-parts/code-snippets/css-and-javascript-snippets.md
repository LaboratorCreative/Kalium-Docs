---
description: >-
  Add styles and scripts as snippets: the Placement they need, loading them on
  chosen pages, and the file, media and loading settings.
---

# CSS and JavaScript Snippets

A CSS snippet adds styles and a JavaScript snippet adds a script, on every page or on the ones you choose. Anyone who can edit template parts can write CSS. JavaScript needs an administrator account.

### A CSS or JavaScript snippet needs a Placement

Styles and scripts have to be attached to the page, and **Placement** is what attaches them. With no placement, the snippet doesn't load at all.

When you set **Snippet Type** to **CSS** or **JavaScript**, Kalium fills it in:

| Snippet Type | Placement | Where that is |
| --- | --- | --- |
| **CSS** | **Enqueue Scripts**, in the **Head** group | Where WordPress loads stylesheets |
| **JavaScript** | **WP Footer**, in the **Footer** group | The end of the page |

Leave it as it is. If a snippet does nothing, an emptied **Placement** is the first thing to check.

<figure><img src="../../../.gitbook/assets/custom-css.jpg" alt=""><figcaption></figcaption></figure>

A script that calls the theme's JavaScript API, `kalium()`, has to stay at **WP Footer**. Earlier on the page, `kalium` isn't defined yet.

### Try one

This snippet hides the title on a page called "Contact".

1. Go to **Kalium** -> **Template Parts**, click the **Snippets** tab, then **Add New** and **Create Snippet**.
2. Name it *Hide title on the contact page*.
3. Set **Snippet Type** to **CSS** and paste:

```css
.entry-title {
	display: none;
}
```

4. Under **Execute Conditions**, click **Add Condition** and set it to **Singular Content** -> **Is** -> **Single Page**, then pick the Contact page.
5. Click **Publish** and open the page.

The styles load on that page only. `.entry-title` is the class of every post title, so the rule also hides the titles of posts listed on that page.

A JavaScript snippet takes JavaScript only. A tag a service gave you, such as `<script src="...">` or `<meta>`, is an error there: [Adding Custom Code](../../../other/custom-code.md) says where those go.

### CSS settings

Under **Snippet Settings**:

* **Enqueue as File**: loads the styles from their own file, which browsers cache, in place of printing them into each page. Worth it for more than a few lines.
* **Media**: limits the styles the way a stylesheet's media attribute does. Empty applies everywhere.

| Media | Applies |
| --- | --- |
| `print` | When the page is printed |
| `screen` | On screens, not in print |
| `(max-width: 768px)` | On screens up to 768px wide |
| `(min-width: 1200px)` | On screens 1200px wide and up |

<figure><img src="../../../.gitbook/assets/custom-css-1.jpg" alt=""><figcaption></figcaption></figure>

### JavaScript settings

* **Enqueue as File**: loads the script from its own file. Turning it on shows **Loading** and **Dependencies**.
* **ES Module**: lets the code use `import` and `export`. Leave it off unless the code needs it.
* **Loading**: **Blocking** (default) makes the page wait for the script. **Async** runs it as soon as it has loaded, in no set order. **Defer** runs it once the page is built, which suits most scripts. With **ES Module** on, **Blocking** isn't offered.
* **Dependencies**: the handles of scripts that must load before yours, separated by commas. If your code starts with `jQuery(` or `$(`, enter `jquery`.

<figure><img src="../../../.gitbook/assets/js-snippet.jpg" alt=""><figcaption></figcaption></figure>

**Enqueue as File** shows while **Snippet Files** is on in **Kalium** -> **Settings** -> **Template Parts** and the line under that switch reads **Writable**.

If a snippet doesn't behave, see [When a Snippet Goes Wrong](troubleshooting-snippets.md).
