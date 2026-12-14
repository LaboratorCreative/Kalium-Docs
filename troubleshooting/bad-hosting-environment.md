---
description: How to tell whether your host is the real cause, and what to ask for.
---

# Bad Hosting Environment

This page covers the hosting limits that cause most failed starter site installs, blank pages and settings that won't save: memory, PHP settings, and a server that can't reach Kalium's API. It shows where Kalium reports each one and what to ask your host for.

Many of the problems reported to us come from hosting that doesn't meet even the minimum requirements for a WordPress site. Low limits show up as failed imports, white screens and timeouts, and no theme setting can work around them.

***

### Where to check your limits

Kalium reports your server in two places:

* **Kalium** -> **Home**: the **System Status** card flags what needs attention, such as **Memory limit is too low** or **Theme API server is inaccessible**. When nothing does, it shows **No issues detected**.
* **Tools** -> **Site Health** -> **Info**: the **Server** section lists your PHP version and limits, such as the memory limit, time limit, upload size and input variables. The **Kalium Theme** section shows whether Kalium's **API server** can be reached, and your **Server IP address**.

{% content-ref url="../getting-started/dashboard.md" %}
[dashboard.md](../getting-started/dashboard.md)
{% endcontent-ref %}

***

### Memory limit

Memory is the limit that matters most, when installing a starter site and on every page your visitors load. Too little memory stops imports partway and causes blank pages.

Kalium uses two thresholds:

* **128 MB** is the minimum for running the theme. Below it, the **System Status** card shows **Memory limit is too low**. The card checks the limit your visitors' pages run with, not the higher limit WordPress gives the admin.
* **256 MB** is what a starter site install needs. Below it, the install shows a warning before it starts. You can continue, but the install may stop with *The server is low on memory*.

Set `memory_limit = 256M` if you plan to install a starter site.

***

### Other limits a starter site install checks

Before it starts, the starter site install checks your server:

* **PHP's Zip extension.** Without it, the install can't continue.
* **Free disk space** for the starter site's media, and for any plugins it installs.
* **A connection to Kalium's API server** (see below).
* **`max_execution_time`** of at least 30 seconds, or 0. Below that, the install warns you, since each download runs in one request.

An error stops the install before anything is written. A warning lets you continue.

{% content-ref url="starter-site-imports.md" %}
[starter-site-imports.md](starter-site-imports.md)
{% endcontent-ref %}

***

### PHP configuration editing

To raise the memory limit and the other [recommended PHP configuration settings](../getting-started/introduction/before-getting-started/server-requirements.md), edit `php.ini` through FTP or your hosting control panel, such as cPanel. Some hosts also accept PHP settings in the `.htaccess` file, on Apache servers:

```apache
#format
php_value setting_name setting_value

#example
php_value memory_limit 256M
```

WordPress also reads a memory limit from `wp-config.php`, above the line that says to stop editing:

```php
define( 'WP_MEMORY_LIMIT', '256M' );
```

Not every host lets you change these values, and some cap them below what you set. Check the **Server** section of Site Health afterwards to see the limit that applies.

***

### Restricted external URL access

Some hosts block outgoing requests, or a firewall blocks Kalium's API server, `api.kaliumtheme.com`. That stops license activation, theme updates, bundled plugin downloads and starter site installs.

**Check first:**

1. On **Kalium** -> **Home**, look for **Theme API server is inaccessible** on the **System Status** card.
2. In **Tools** -> **Site Health** -> **Info** -> **Kalium Theme**, check **API server**. **Not reachable** comes with the reason.
3. Note the **Server IP address** in the same section. It's the address your server's outgoing requests come from, which is the one a firewall would block.

Ask your host to allow outgoing requests from your server to `api.kaliumtheme.com`, and give them the reason and the IP address.

***

### What should I do?

Choosing the right [hosting provider](https://kaliumtheme.com/recommendations/) is the surest way to avoid these problems. If you're having issues, open a support ticket with your host and ask them to meet the requirements above. Sometimes you'll need to upgrade your hosting plan.

When you contact Kalium's support, go to **Tools** -> **Site Health** -> **Info**, click **Copy site info to clipboard**, and paste the result into your ticket.

{% hint style="info" %}
For the full list of recommended limits, and a message you can send to your host, see [Server Requirements](../getting-started/introduction/before-getting-started/server-requirements.md#how-to-upgrade-php-version-and-increase-server-limits).
{% endhint %}
