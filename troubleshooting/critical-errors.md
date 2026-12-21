---
description: White screens, PHP errors, and getting back into a site you can't reach.
---

# Critical Errors and Blank Pages

This page covers a white screen, the message "There has been a critical error on this website", and pages that come up empty. A critical error means PHP stopped running. The message alone almost never says why, so the job is to narrow it down quickly.

{% hint style="success" %}
**None of this deletes anything.** Everything below is reversible.
{% endhint %}

***

### First: find out what the error actually says

WordPress hides the details from visitors by default. Turning the log on takes a minute and usually names the exact file and line.

Add these two lines to `wp-config.php`, above the line that says `/* That's all, stop editing! */`:

```php
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
```

Reload the page that fails, then open `wp-content/debug.log`. The last entries name the cause.

{% hint style="warning" %}
**Remove these lines when you're done.** Leaving debugging on can expose information about your site to visitors. While errors show on the page, the **System Status** card on **Kalium** -> **Home** flags **Error messages are shown to visitors**.
{% endhint %}

If you can reach your admin, also check the **System Status** card on **Kalium** -> **Home**. It flags a memory limit under 128 MB and a PHP version that WordPress considers too old. Kalium needs **PHP 7.4 or newer** and **at least 128 MB of memory**.

{% content-ref url="../getting-started/dashboard.md" %}
[dashboard.md](../getting-started/dashboard.md)
{% endcontent-ref %}

***

### The whole site is down

You'll need FTP access or your host's file manager for this.

{% stepper %}
{% step %}
#### Rule out plugins

1. Rename the folder `wp-content/plugins` to `plugins-off`
2. Reload your site

**If the site comes back**, a plugin is the cause. Rename the folder back to `plugins`, then go to **Plugins** in your admin and disable them one at a time until the problem returns.
{% endstep %}

{% step %}
#### Rule out the theme

If the site is still down:

1. Rename `wp-content/themes/kalium` to `kalium-old`
2. Download a fresh copy of the theme from your Laborator account
3. Upload it as `kalium`
4. Reload
{% endstep %}
{% endstepper %}

{% hint style="info" %}
Renaming the plugins folder disables everything at once. It's the fastest way to answer "is it a plugin?" Nothing is lost; your settings are all in the database and come back when you rename the folder.
{% endhint %}

***

### The site works but I can't reach the admin

1. Disable all plugins by renaming `wp-content/plugins` over FTP
2. Log in
3. Rename the folder back and reactivate plugins one at a time

**If that doesn't work**, rename the Kalium folder so WordPress falls back to a default theme, log in, then reinstall Kalium from your account.

{% hint style="info" %}
**If a code snippet is the cause**, there's a faster way in. Add this to `wp-config.php`:

```php
define( 'KALIUM_SNIPPETS_SAFE_MODE', true );
```

Every snippet stops running and your admin is reachable again. Remove the line once you've fixed the snippet.
{% endhint %}

{% content-ref url="../template-parts/creating-template-parts/code-snippets/troubleshooting-snippets.md" %}
[troubleshooting-snippets.md](../template-parts/creating-template-parts/code-snippets/troubleshooting-snippets.md)
{% endcontent-ref %}

***

### One page is blank but the rest of the site works

This is rarely a real error. Usually something is replacing that page, or its layout has nothing that prints the content.

**Check first:**

1. **Is a Template Part replacing it?** Open **Kalium** -> **Template Parts** and look for a *Page* type whose display conditions match that page.
2. **Does the page's layout print its content?** Pages are laid out in **Appearance** -> **Customize** -> **Pages**. The page's text shows where the layout holds a **Post Content** element. If a page view with Display Conditions matches the page, check that view's layout too. See [Pages](../post-types/pages.md) and [Views](../builder/views.md).
3. **Was the page built with a page builder that's now inactive?** A page built in WPBakery or Elementor shows nothing if the plugin is disabled.

Disable the matching template part, add the missing element, or reactivate the builder plugin, and reload.

{% content-ref url="settings-not-applying.md" %}
[settings-not-applying.md](settings-not-applying.md)
{% endcontent-ref %}

***

### Only the portfolio breaks

A missing Advanced Custom Fields Pro doesn't cause a critical error on portfolio pages: the theme reads saved portfolio settings without it. It does hide the portfolio item settings in the editor. Install and activate it from **Kalium** -> **Plugins**, then look for another cause in the error message.

{% content-ref url="plugin-conflicts.md" %}
[plugin-conflicts.md](plugin-conflicts.md)
{% endcontent-ref %}

***

### PHP version errors

An error mentioning a PHP version, or a `TypeError`, usually means your host upgraded PHP underneath you.

1. Check your PHP version in **Tools** -> **Site Health** -> **Info** -> **Server**. The **System Status** card shows **PHP version is too old** when WordPress reports that your version no longer receives security updates.
2. Update Kalium and all its bundled plugins: the latest versions carry the compatibility fixes
3. If the site is down and you can't reach the admin, ask your host to move PHP back one version temporarily, then update

***

### If you get the site back

Once it's running again, work out what caused it before carrying on:

* **A plugin**: check whether it has an update, or find an alternative
* **A code snippet**: check the Template Parts list for one showing an **Error** status
* **The update didn't finish**: check that the top bar of **Kalium** -> **Home** shows the version you expect, and that no **Database Upgrade Required** notice is waiting. See [Problems After Updating](after-an-update.md)
* **Server limits**: ask your host to raise the memory limit to 256 MB

{% content-ref url="bad-hosting-environment.md" %}
[bad-hosting-environment.md](bad-hosting-environment.md)
{% endcontent-ref %}
