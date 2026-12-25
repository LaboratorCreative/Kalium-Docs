---
description: What your hosting needs to run Kalium, how to check it, and how to raise a limit that's too low.
---

# Server Requirements

Kalium runs on any host that runs WordPress well. Many of the problems reported to us come from hosting below the numbers on this page.

### What Kalium needs

* WordPress 6.2 or later. The AI Assistant needs WordPress 7.2.
* PHP 7.4 or later. Use a PHP version that still gets security updates if your host offers one.
* A database and the other [requirements of WordPress itself](https://wordpress.org/about/requirements/).
* HTTPS.
* A PHP memory limit of 128 MB or more. Below it, Kalium's dashboard shows **Memory limit is too low**.
* A server that can reach `api.kaliumtheme.com`. License activation, theme updates, bundled plugins and starter sites all come from there.

Installing a starter site asks for more: 256 MB of memory, PHP's Zip extension, free disk space and a time limit of 30 seconds or more. The install checks each one before it starts. See [Installing a Starter Site](installation/importing-a-starter-site.md).

### Hosting

If you don't have hosting yet, you have two ways to go:

* [Kalium + Hosting](https://kaliumtheme.com/pricing/?hosting) is a hosting plan from the team behind Kalium. Your site comes with Kalium set up for you and a license included.
* For any other host, our [recommendations page](https://kaliumtheme.com/recommendations/) lists hosts we recommend.

Avoid the cheapest shared plans. They're where starter site installs stop halfway, plugins fail and pages come out blank.

### WordPress

Kalium is a theme for self-hosted WordPress, so WordPress has to be installed first. Many hosts install it for you. To do it yourself, follow [How to install WordPress](https://developer.wordpress.org/advanced-administration/before-install/howto-install/).

On WordPress.com, you need [a plan that allows custom themes and plugins](https://automattic.pxf.io/Y9moJq).

### Check what your server has

* **Tools** -> **Site Health** -> **Info**. WordPress's **Server** section lists your PHP version, memory limit, time limit, upload size and input variables. The **Kalium Theme** section shows whether Kalium's **API server** can be reached, and your **Server IP address**.
* **Kalium** -> **Dashboard**. The **System Status** card lists what needs attention, such as **Memory limit is too low** or **PHP version is too old**, and reads **No issues detected** when nothing does. See [Dashboard](dashboard.md).

<figure><img src="../.gitbook/assets/server-requirements-site-health.png" alt="The Kalium Theme section of Site Health Info, open, with the Previous versions, Subscription term, Database upgrades, API server and Server IP address rows"><figcaption><p>Tools -> Site Health -> Info -> Kalium Theme</p></figcaption></figure>

### How to upgrade PHP version and increase server limits

A white screen, a starter site that stops partway and settings that won't save usually mean a PHP limit is too low. These values suit a Kalium site with a page builder and a starter site:

```
memory_limit = 256M
max_execution_time = 180
post_max_size = 64M
upload_max_filesize = 64M
max_input_time = 60
max_input_vars = 3000
```

Kalium itself checks two of them: the memory limit (128 MB to run the theme, 256 MB to install a starter site) and the time limit (30 seconds for a starter site).

Most hosting control panels, such as cPanel, have a screen for the PHP version and one for these limits. That's the first place to look. If yours has none, try one of these:

{% tabs %}
{% tab title="php.ini" %}
Edit `php.ini` over FTP or in your host's file manager, and set the values above.
{% endtab %}

{% tab title=".htaccess" %}
On Apache servers, some hosts accept PHP settings in the `.htaccess` file:

```apache
php_value memory_limit 256M
php_value max_execution_time 180
```
{% endtab %}

{% tab title="wp-config.php" %}
WordPress reads a memory limit from `wp-config.php`. Add this above the line that says to stop editing:

```php
define( 'WP_MEMORY_LIMIT', '256M' );
```
{% endtab %}
{% endtabs %}

Some hosts ignore these files or cap the values below what you set. Check the **Server** section of Site Health afterward to see the limit that applies.

When you can't change the PHP version or a limit yourself, ask your host. It's a routine request:

<details>

<summary>A message you can send to your host</summary>

Dear Support Team,

My WordPress site uses the Kalium theme, which needs PHP 7.4 or later. Could you move my site to a PHP version that still receives security updates, and tell me how to change it myself in the future?

Please also enable PHP's Zip extension and raise these limits to at least:

```
memory_limit = 256M
max_execution_time = 180
post_max_size = 64M
upload_max_filesize = 64M
max_input_time = 60
max_input_vars = 3000
```

Thank you,\
\[Your Name]

</details>

#### When your server can't reach Kalium

Some hosts block outgoing requests, and some firewalls block `api.kaliumtheme.com`. The **System Status** card then shows **Theme API server is inaccessible**. Ask your host to allow outgoing requests from your server to `api.kaliumtheme.com`, and give them the **Server IP address** from Site Health.

If a limit keeps causing trouble after all this, [Hosting Problems](../troubleshooting/bad-hosting-environment.md) goes through the symptoms one by one. Otherwise, you're ready to [install Kalium](installation/README.md).
