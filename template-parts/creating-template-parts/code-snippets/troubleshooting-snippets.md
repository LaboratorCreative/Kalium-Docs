---
description: >-
  What to do when a snippet misbehaves, including getting back into a locked
  admin.
---

# When a Snippet Goes Wrong

Snippets are built on the assumption that code sometimes breaks, and Kalium has several layers of protection against a bad snippet.

**Start here:** in almost every case, the fix is to open **Kalium** -> **Template Parts**, switch to the **Snippets** tab and click **Disable** under the offending snippet. Nothing is deleted and your site returns to normal immediately.

***

### The protection you get

You don't have to do anything to get these. They're always on.

**A syntax error is caught when you save.** The save is refused, the error names the line, and your code stays in the editor. Nothing reaches your site.

**Publishing is tested first.** Publishing a PHP snippet (or updating a published one, or enabling one from the list) loads a page of your site in the background with the code active. If it fails, the snippet stays off and you're shown the error.

**A failure switches the snippet off.** If a snippet fails while your site is running, Kalium disables it there and then. The page finishes loading, the list shows an **Error** status, and a notice appears in your admin. Hover the Error for the message and line number.

**Even the worst failures are handled.** For the rare kind PHP cannot recover from (running out of memory, for instance) visitors see a brief "please reload" page once, and the snippet is disabled the same way.

***

### Snippets Safe Mode

Sometimes a snippet doesn't crash the site but breaks something in a way you need to investigate, and you'd rather stop all snippets while you work out which one it is.

**Snippets Safe Mode**, at **Kalium** -> **Settings** -> **Template Parts**, stops **every** snippet from running, without disabling any of them. Your snippets stay exactly as they are; they simply don't run while it's on.

A yellow notice appears on the Template Parts screens to remind you, with an **Open settings** link.

<figure><img src="../../../.gitbook/assets/troubleshooting-snippets-safe-mode.png" alt="The Template Parts settings with Snippets Safe Mode switched on"><figcaption><p>Kalium -> Settings -> Template Parts</p></figcaption></figure>

Turn it on and confirm the problem goes away. Then disable your snippets in the list, turn Safe Mode off, and enable them one at a time until the problem returns. The last one you enabled is the culprit.

***

### If you can't reach your admin at all

Getting back in needs access to your site's files, through your hosting file manager or FTP.

1. Open the file `wp-config.php` in your site's main folder
2. Add this line **above** the line that says `/* That's all, stop editing! */`:

```php
define( 'KALIUM_SNIPPETS_SAFE_MODE', true );
```

3. Save the file

Every snippet stops running and your admin is reachable again. Fix or disable the snippet that caused it, then **remove the line** to bring your other snippets back.

{% hint style="warning" %}
While that line is in `wp-config.php`, the Safe Mode switch in **Kalium** -> **Settings** cannot turn snippets back on: the file wins, and the setting says it's forced on by the `KALIUM_SNIPPETS_SAFE_MODE` constant. Remember to take the line out once you're done.
{% endhint %}

{% content-ref url="../../../getting-started/installation/child-theme.md" %}
[child-theme.md](../../../getting-started/installation/child-theme.md)
{% endcontent-ref %}

***

### Working through a problem

<details>

<summary>A snippet switched itself to Disabled</summary>

It failed while running. Hover the **Error** status in the list for the message and the line number, fix the code, and publish again.

</details>

<details>

<summary>Publishing is refused</summary>

Read the message. It tells you which of two things happened. Either your code has a syntax error on the line named, or the safe activation check found your site doesn't load with the code active. Both point at the code.

</details>

<details>

<summary>A PHP snippet does nothing</summary>

Work down this list:

1. Is it **Published**, and not showing **Error**?
2. Is **Snippets Safe Mode** off?
3. Check **Execution Scope**, a _Frontend_ snippet never runs in the admin, and an _Admin_ one never runs on your public site.
4. If it has a **Placement**, try removing it. Locations that fire very early in the page never run snippets.

</details>

<details>

<summary>A CSS or JavaScript snippet does nothing</summary>

Almost always **Placement**. Styles and scripts need one. Set CSS to **Enqueue Scripts** from the **Head** group, and JavaScript to **WP Footer** from the **Footer** group. An empty placement means the code is never attached to the page.

</details>

<details>

<summary>The snippet runs twice</summary>

Two placements are firing on the same page. Turn on **Run Once** under Snippet Settings.

</details>

<details>

<summary>A path or address in my snippet is wrong after moving the site</summary>

Check whether the address is written out in full in your code. Placeholders like `{{HOME_URL}}` are filled in each time the snippet's code is written out, so they follow the site on their own; a hard-coded address does not. Replace it with the matching placeholder.

</details>

<details>

<summary>I don't see Enqueue as File</summary>

**Snippet Files** is off, or the folder `wp-content/uploads/kalium-snippets/` isn't writable. **Kalium** -> **Settings** -> **Template Parts** shows which: the line under the setting reports whether the folder is **Writable** or **Not writable**. Snippets still work either way; they just run from the database.

</details>

<details>

<summary>I can't choose PHP or JavaScript</summary>

Those require an administrator account. Users who can edit Template Parts but aren't administrators can write CSS snippets only.

</details>

***

### Good habits

* **Add one snippet at a time** and check your site after each. Then you always know what changed.
* **Use the Duplicate action before experimenting.** The copy is created Disabled with all its settings, so you can edit freely and keep the original as a fallback.
* **Name snippets by what they do.** When you're disabling things to find a problem, useful names save real time.
* **Disable rather than delete.** A disabled snippet costs nothing and can be turned back on.
