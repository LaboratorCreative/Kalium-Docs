---
description: Get back into a site that shows a white screen or a critical error, and find what caused it.
---

# Critical Errors and Blank Pages

A white screen or "There has been a critical error on this website" means PHP stopped while building the page. The message doesn't say why, so the steps below narrow it down to a plugin, the theme or a snippet. None of them deletes anything.

### The site shows a critical error

A plugin, the theme or a code snippet failed, most often right after an update.

1. Check the inbox of the site's admin email address. WordPress sends a message there with a link that opens the admin in recovery mode, where the plugin or theme that failed is paused. Log in through it, then update or deactivate what it names.
2. If no email arrives, [rename the plugins folder](README.md#test-for-a-plugin-conflict) to deactivate every plugin at once. If the site comes back, a plugin is the cause.
3. If the site is still down, reinstall the theme:
   1. With FTP or your host's file manager, rename `wp-content/themes/kalium` to `kalium-old`.
   2. Download Kalium from your Kalium account.
   3. Upload it as `wp-content/themes/kalium`.
   4. Reload the site, then clear your caches.

Your settings are in the database, so they come back with the plugin or the theme.

### I can't tell what failed

WordPress hides the error from visitors. The debug log names the file and the line.

1. Open `wp-config.php` and add these lines above `/* That's all, stop editing! */`:

   ```php
   define( 'WP_DEBUG', true );
   define( 'WP_DEBUG_LOG', true );
   define( 'WP_DEBUG_DISPLAY', false );
   ```

2. Reload the page that fails.
3. Open `wp-content/debug.log` and read the last entries.
4. Remove the three lines when you're done.

The third line keeps errors off the page. Without it, visitors see them, and the **System Status** card on **Kalium** -> **Dashboard** flags **Error messages are shown to visitors**.

### The site works but I can't reach the admin

Something that loads only in the admin failed, or a code snippet did.

1. If you added or changed a snippet before it started, add this line to `wp-config.php`. Every snippet stops running, and the admin opens again:

   ```php
   define( 'KALIUM_SNIPPETS_SAFE_MODE', true );
   ```

2. Fix or disable the snippet, then remove the line. See [When a Snippet Goes Wrong](../template-parts/creating-template-parts/code-snippets/troubleshooting-snippets.md).
3. If no snippet is involved, follow the steps under [The site shows a critical error](#the-site-shows-a-critical-error).

### One page is blank and the rest of the site works

Something else is printing in that page's place, or its layout has nothing that prints the content.

1. Go to **Kalium** -> **Template Parts** and look for a Page part whose **Conditions** match the page. Narrow its conditions, or click **Disable** under its name.
2. Go to **Appearance** -> **Customize** -> **Pages** and check that the layout holds a **Post Content** element. If the page matches a view with its own conditions, check that view's layout too. See [Pages](../post-types/pages.md).
3. If the page was built with Elementor or WPBakery, check that the plugin is active. Without it the page's content can't print.

### The error mentions a PHP version, or a TypeError

Your host changed the PHP version, and an older theme or plugin doesn't run on it.

1. Read your PHP version in **Tools** -> **Site Health** -> **Info** -> **Server**. Kalium needs PHP 7.4 or newer, and the **System Status** card shows **PHP version is too old** when WordPress no longer supports yours.
2. Update Kalium and its bundled plugins.
3. If you can't reach the admin, ask your host to switch PHP back one version, then update.

### After the site is back

Find the cause before you carry on:

* A plugin: update it, or replace it.
* A snippet: the Template Parts list marks a failed snippet with **Error**. Hover it for the message.
* An update that didn't finish: check that the top bar of **Kalium** -> **Dashboard** shows the version you expect and that no **Database Upgrade Required** notice is waiting. See [Problems After Updating](after-an-update.md).
* A server limit: check the **System Status** card. See [Hosting Problems](bad-hosting-environment.md).
