---
description: >-
  Find and switch off a snippet that misbehaves, stop every snippet with Safe
  Mode, and get back into an admin a snippet locked you out of.
---

# When a Snippet Goes Wrong

In almost every case the fix starts the same way: go to **Kalium** -> **Template Parts**, click the **Snippets** tab and click **Disable** under the snippet. Nothing is deleted, and the site is back as it was.

### A snippet is marked Error and switched off

The code failed while the site was running, and Kalium disabled it so the page could finish loading.

1. Hover the **Error** mark in the list for the message and the line.
2. Edit the snippet and fix that line.
3. Click **Publish**.

A failure PHP can't recover from, such as running out of memory, shows the visitor a "Please reload the page" screen once. The snippet is disabled the same way.

### Publishing is refused

The message says which of two things happened: a syntax error on the line it names, or the site didn't load when Kalium tested it with the code running. Fix the code and publish again. Your code stays in the editor meanwhile.

### A PHP snippet does nothing

Check, in this order:

1. The snippet is published, and not **Disabled** or marked **Error**.
2. **Snippets Safe Mode** is off in **Kalium** -> **Settings** -> **Template Parts**.
3. **Execution Scope** fits. A **Frontend** snippet doesn't run in the admin, and an **Admin** one doesn't run on the site.
4. If it has a **Placement**, the page reaches that location. Remove the placement to run the code as the theme loads.

[PHP Snippets](php-snippets.md) explains scope and placement.

### A CSS or JavaScript snippet does nothing

Its **Placement** is empty, so it's never attached to the page. Set CSS to **Enqueue Scripts** and JavaScript to **WP Footer**.

If the styles load and still change nothing, a more specific rule elsewhere wins over yours. Make your selector more specific.

### A script fails with "kalium is not defined" or an error about $

* `kalium` is not defined: the snippet is placed before the theme's scripts. Set its **Placement** to **WP Footer**.
* An error about `$`: turn on **Enqueue as File** and enter `jquery` in **Dependencies**, or write `jQuery` in place of `$`.

### A snippet runs twice

It has two placements and the page reaches both. Turn on **Run Once** under **Snippet Settings**.

### Something broke and you don't know which snippet did it

**Snippets Safe Mode** stops every snippet at once without disabling any of them.

1. Go to **Kalium** -> **Settings** -> **Template Parts** and turn on **Snippets Safe Mode**.
2. Check that the problem is gone. If it isn't, no snippet is the cause.
3. In the Template Parts list, disable your snippets.
4. Turn **Snippets Safe Mode** off.
5. Enable the snippets one at a time, checking the site after each. The one that brings the problem back is the cause.

<figure><img src="../../../.gitbook/assets/troubleshooting-snippets-safe-mode.png" alt="The Template Parts settings with Snippets Safe Mode switched on"><figcaption><p>Kalium -> Settings -> Template Parts</p></figcaption></figure>

While it's on, a notice on the Template Parts screens reads *Snippets Safe Mode is on: no snippet runs until it is turned off.*, with an **Open settings** link.

{% hint style="warning" %}
Screenshot needed: Kalium -> Template Parts with Snippets Safe Mode on. Show: the yellow notice with its Open settings link above the list. Crop out the admin menu and the rows below the first two. Caption: "The Safe Mode notice".
{% endhint %}

### You can't reach the admin at all

You need access to the site's files, through your host's file manager or FTP.

1. Open `wp-config.php` in the site's main folder.
2. Add this line above the one that reads `/* That's all, stop editing! */`:

```php
define( 'KALIUM_SNIPPETS_SAFE_MODE', true );
```

3. Save the file. Every snippet stops running and the admin opens again.
4. Fix or disable the snippet that caused it.
5. Remove the line from `wp-config.php`.

While the line is there, the switch in **Kalium** -> **Settings** can't turn snippets back on, and says Safe Mode is forced on by the constant.

### PHP or JavaScript can't be chosen

Both need an administrator account. A user who can edit template parts without being an administrator can write CSS only.

### Enqueue as File is missing

**Snippet Files** is off, or the snippets folder can't be written to. Go to **Kalium** -> **Settings** -> **Template Parts**: the line under **Snippet Files** reads **Writable** or **Not writable**. Snippets work either way. Without files they run from the database.
