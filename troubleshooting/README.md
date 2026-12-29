---
description: Four checks that fix most problems, a list that sends each symptom to its page, and the plugin conflict test.
---

# Where to Start

Most problems on a WordPress site come from a stale cache, an outdated plugin, a server limit, or an optimization plugin rewriting the theme's code. Run the four checks first, then find your symptom in the list below them.

If the site is down and you can't reach the admin, go straight to [Critical Errors and Blank Pages](critical-errors.md).

### The four checks

{% stepper %}
{% step %}
#### Clear every cache

Clear your caching plugin's cache, your host's cache and any CDN such as Cloudflare. Then reload the page with a hard refresh: **Ctrl+Shift+R**, or **Cmd+Shift+R** on a Mac.

To see the page as a visitor does, open it in a private browser window. The Customizer preview and a logged-in admin often skip the cache, so a change can look right to you and old to everyone else.
{% endstep %}

{% step %}
#### Update Kalium and your plugins

The top bar of **Kalium** -> **Dashboard** shows the theme's version, and the screen reads **New update available** when a newer one is out. **Kalium** -> **Changelog** lists what each release fixed.

Update the four bundled plugins in **Kalium** -> **Plugins**, and every other plugin in **Dashboard** -> **Updates**. A theme update often expects newer plugins than the ones installed.
{% endstep %}

{% step %}
#### Read the System Status card

Go to **Kalium** -> **Dashboard**. The **System Status** card lists what needs attention, such as **Memory limit is too low** or **Theme API server is inaccessible**, with a link to where you fix it. With nothing to report it reads **No issues detected**.

{% hint style="warning" %}
Screenshot needed: go to Kalium -> Dashboard on a site whose PHP memory limit is under 128 MB. Show: the System Status card with the Memory limit is too low row and its link; crop out the quick links and the license card. Caption: "The System Status card lists what your server needs".
{% endhint %}

**Tools** -> **Site Health** -> **Info** -> **Kalium Theme** has the detail: your license, the database upgrades, whether Kalium's API server answers, and child theme templates that aren't used. See [Dashboard](../getting-started/dashboard.md).

Both can be hidden. White Label's **Hide Extras** removes the card and **Hide Site Health Section** removes the section, and on a multisite network only network administrators can open Site Health.
{% endstep %}

{% step %}
#### Turn off CSS and JavaScript optimization

In WP Rocket, Autoptimize, LiteSpeed Cache or a similar plugin, switch off minify, combine and delay JavaScript, clear its cache, and reload.

If the problem is gone, turn the settings back on one at a time until it returns. To keep the one that caused it, exclude the theme's scripts in `wp-content/themes/kalium/assets/js/` from it.
{% endstep %}
{% endstepper %}

### Find your problem

| What you see | Where to look |
| --- | --- |
| A white screen, or "There has been a critical error on this website" | [Critical Errors and Blank Pages](critical-errors.md) |
| Something broke right after a theme update, or a **Database Upgrade Required** notice shows | [Problems After Updating](after-an-update.md) |
| A failed install, a timeout, or a warning about memory | [Hosting Problems](bad-hosting-environment.md) |
| You changed a setting and the site didn't change | [A Setting Isn't Working](settings-not-applying.md) |
| The wrong header, a missing menu, the mobile menu, a sticky or transparent header | [Header and Menu Problems](header-and-menus.md) |
| The footer, a sidebar or its widgets | [Footer and Sidebar Problems](footer-and-sidebar-problems.md) |
| It looks right on a computer and wrong on a phone | [Mobile and Responsive Problems](mobile-problems.md) |
| Blurry, cropped, slow or missing images | [Image Problems](image-problems.md) |
| A font that doesn't show, or a size that's ignored | [Font Problems](font-problems.md) |
| In dark mode, text that's hard to read, a part that stays light, or a logo you can't see | [Dark Mode](../styling/dark-mode.md#what-changes-and-what-stays) |
| Add to cart, the mini cart, a store page, the wishlist, swatches, filters | [Shop Problems](shop-problems.md) |
| A section, popup or header template part that doesn't appear | [Template Part Problems](template-part-problems.md) |
| A snippet that broke the site or does nothing | [When a Snippet Goes Wrong](../template-parts/creating-template-parts/code-snippets/troubleshooting-snippets.md) |
| A starter site that won't install, or installed without its images | [Starter Site Import Problems](starter-site-imports.md) |
| The license key, activations, or updates that don't arrive | [License and Activation Problems](license-and-activation.md) |
| A bundled plugin that won't update, two lightboxes, a page builder, a gray map | [Plugin Problems and Conflicts](plugin-conflicts.md) |
| A child theme that looks broken, or a template copy that's ignored | [Child Theme Problems](child-theme-problems.md) |
| Visitors see a holding page | **Maintenance Mode** is on. See [Maintenance Mode](../other/maintenance-mode.md) |
| The AI Assistant is missing, or an AI app won't connect | [AI Assistant and MCP Problems](ai-problems.md) |

### Test for a plugin conflict

When the four checks change nothing, this finds whether a plugin or the theme is the cause. Use a staging copy if you have one, since visitors see the site change while you test.

1. Go to **Plugins** -> **Installed Plugins** and deactivate every plugin except the ones the problem needs, such as WooCommerce for a store problem.
2. Reload the page. If the problem is gone, activate the plugins one at a time and reload after each. The one that brings it back is the cause.
3. If the problem is still there, activate a default WordPress theme such as Twenty Twenty-Five. If it shows there too, the theme isn't the cause.

If you can't reach the admin, deactivate every plugin at once with FTP or your host's file manager:

1. Rename the folder `wp-content/plugins` to `plugins-off`.
2. Reload the site. If it comes back, a plugin is the cause.
3. Log in and open **Plugins** -> **Installed Plugins**. WordPress deactivates the plugins it can't find.
4. Rename the folder back to `plugins`, then activate the plugins one at a time. Their settings are still in the database.

### Before you contact support

Send these with your ticket:

* What you see, and a link to the page.
* What you expected to see.
* When it started and what changed then: an update, a new plugin, a move to another host.
* Your site info. Go to **Tools** -> **Site Health** -> **Info**, click **Copy site info to clipboard** and paste it.
* Which of the four checks changed anything.
