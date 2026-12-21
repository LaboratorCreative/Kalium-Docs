---
description: Where to start when something isn't working.
---

# Where to Start

Most problems with a WordPress site come from a small number of causes. Working through them in order resolves most issues before you need to contact anyone.

{% hint style="info" %}
**Just updated from Kalium 4?** Start with [Problems After Updating](after-an-update.md#after-updating-from-kalium-4-to-5). It covers the database upgrade and what can look different afterwards.
{% endhint %}

***

### Start here: the four checks

Do these first, in this order. They fix more problems than everything else on this page combined.

{% stepper %}
{% step %}
#### Clear every cache

Your caching plugin, your host's own cache, and any CDN such as Cloudflare. Then reload the page with a hard refresh (**Ctrl+Shift+R**, or **Cmd+Shift+R** on a Mac).

A surprising number of "the theme is broken" reports are a browser or a CDN showing yesterday's files.
{% endstep %}

{% step %}
#### Update your plugins

Open **Kalium** -> **Plugins** and update anything with a newer version available. A theme update often expects newer plugins than you have installed.
{% endstep %}

{% step %}
#### Check the System Status card

Go to **Kalium** -> **Home** and look at the **System Status** card. It lists anything on your server that needs attention, such as **Memory limit is too low** or **Theme API server is inaccessible**, or reads **No issues detected**. Each issue links to where you can fix it.

For the full picture, go to **Tools** -> **Site Health** -> **Info** and open the **Kalium Theme** section. It shows your license, the theme's **Database upgrades**, whether Laborator's server is reachable (**API server**), and any **Child theme templates not used**. WordPress's own **Server** section on the same screen lists your PHP version and limits.

Kalium needs **PHP 7.4 or newer** and **at least 128 MB of memory**. Many problems are a server below those numbers.

{% hint style="warning" %}
Screenshot needed: the System Status card on Kalium -> Home, listing one issue.
{% endhint %}

{% content-ref url="../getting-started/dashboard.md" %}
[dashboard.md](../getting-started/dashboard.md)
{% endcontent-ref %}
{% endstep %}

{% step %}
#### Turn off CSS and JavaScript optimization

In WP Rocket, Autoptimize, LiteSpeed Cache or similar, temporarily switch off **minify**, **combine** and **delay JavaScript**, then reload.

If the problem disappears, turn the settings back on one at a time until it returns. You've found the cause.

{% hint style="info" %}
These optimization features work by rewriting your site's code, and sometimes they rewrite it wrongly. They're the most common cause of "it worked yesterday" problems that aren't caching.
{% endhint %}
{% endstep %}
{% endstepper %}

***

### Find your problem

{% content-ref url="after-an-update.md" %}
[after-an-update.md](after-an-update.md)
{% endcontent-ref %}

{% content-ref url="critical-errors.md" %}
[critical-errors.md](critical-errors.md)
{% endcontent-ref %}

{% content-ref url="starter-site-imports.md" %}
[starter-site-imports.md](starter-site-imports.md)
{% endcontent-ref %}

{% content-ref url="settings-not-applying.md" %}
[settings-not-applying.md](settings-not-applying.md)
{% endcontent-ref %}

{% content-ref url="header-and-menus.md" %}
[header-and-menus.md](header-and-menus.md)
{% endcontent-ref %}

{% content-ref url="mobile-problems.md" %}
[mobile-problems.md](mobile-problems.md)
{% endcontent-ref %}

{% content-ref url="image-problems.md" %}
[image-problems.md](image-problems.md)
{% endcontent-ref %}

{% content-ref url="shop-problems.md" %}
[shop-problems.md](shop-problems.md)
{% endcontent-ref %}

{% content-ref url="plugin-conflicts.md" %}
[plugin-conflicts.md](plugin-conflicts.md)
{% endcontent-ref %}

{% content-ref url="license-and-activation.md" %}
[license-and-activation.md](license-and-activation.md)
{% endcontent-ref %}

{% content-ref url="child-theme-problems.md" %}
[child-theme-problems.md](child-theme-problems.md)
{% endcontent-ref %}

{% content-ref url="manage-options-in-customizer.md" %}
[manage-options-in-customizer.md](manage-options-in-customizer.md)
{% endcontent-ref %}

{% content-ref url="bad-hosting-environment.md" %}
[bad-hosting-environment.md](bad-hosting-environment.md)
{% endcontent-ref %}

***

### The two-minute conflict test

When you can't tell what's causing something, this finds it quickly:

1. **Switch off all plugins** except the ones Kalium needs. Does the problem stop?
2. If yes, turn them back on **one at a time**, checking after each. The one that brings the problem back is your answer.
3. If no, switch to a default WordPress theme like Twenty Twenty-Four. If the problem persists there too, it isn't the theme.

{% hint style="warning" %}
Do this on a staging copy if you have one. If you don't, do it at a quiet time: visitors will see the site change while you work.
{% endhint %}

***

### Before contacting support

Having these ready will get you a useful answer much faster:

* **What you see**, and on which page (a link helps)
* **What you expected instead**
* **When it started**, and what changed around then: an update, a new plugin, a migration
* **Your site info**: in **Tools** -> **Site Health** -> **Info**, click **Copy site info to clipboard** and paste the result into your ticket
* **Whether the four checks above changed anything**

{% hint style="info" %}
If your site is completely down and you can't reach your admin at all, go straight to [Critical Errors](critical-errors.md). It covers getting back in.
{% endhint %}
