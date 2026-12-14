---
description: What your server needs, and how to ask your host for it.
---

# Server Requirements

This page lists what your hosting needs to run Kalium, how to check your current limits, and what to ask your host to change. To get the most out of Kalium and have a smooth experience with WordPress, make sure your hosting meets the following requirements:

* Using the latest version of [WordPress](https://wordpress.org/).
* [PHP](https://www.php.net/) version 7.4 or greater. _(Note: Kalium is compatible with PHP 8.2)_ TODO(verify): PHP 8.2 compatibility.
* [MySQL](https://www.mysql.com/) version 8.0 or greater OR [MariaDB](https://mariadb.org/) version 10.5 or greater. TODO(verify): MySQL and MariaDB minimums.
* [HTTPS](https://wordpress.org/news/2016/12/moving-toward-ssl/) support
* The minimum [requirements](https://wordpress.org/about/requirements/) to run WordPress.

To install [starter sites](../../installation/importing-a-starter-site.md), your server also needs:

* A PHP memory limit of 256 MB or more. Under that, the install warns you before it starts.
* PHP's Zip extension. Without it, the install can't continue.
* Enough free disk space for the starter site's media, and a connection to Laborator's server. The install checks both before it starts.

### Recommended PHP configuration limits <a href="#recommended-php-configuration-limits" id="recommended-php-configuration-limits"></a>

If you're experiencing issues like a white screen, problems with installing starter sites, blank pages, or issues with saving settings, it's likely due to low PHP configuration limits. The best fix is to increase these limits.

You can either adjust these settings yourself or ask your web host to increase them for you. We recommend setting the limits to at least the following:

```
max_execution_time = 120
```

```
memory_limit = 128M
```

```
post_max_size = 32M
```

```
upload_max_filesize = 32M
```

```
max_input_time = 60
```

```
max_input_vars = 3000
```

Kalium uses two memory thresholds:

* **128 MB** is the minimum for running the theme. Below it, the **System Status** card flags **Memory limit is too low**.
* **256 MB** is what a starter site install needs. Below it, the install shows a warning before it starts. Set `memory_limit = 256M` if you plan to install a starter site.

### How to Check Your Current PHP Limits

Kalium reports your server environment in two places:

* **Tools** -> **Site Health** -> **Info**. WordPress's **Server** section lists your PHP version and limits, such as the memory limit, time limit, upload size and input variables. The **Kalium Theme** section shows whether Laborator's server can be reached (**API server**) and your **Server IP address**, along with your license and **Database upgrades**.
* **Kalium** -> **Home**. The **System Status** card flags problems: a memory limit under 128 MB, a PHP version WordPress considers too old, error messages shown to visitors, an unreachable theme server and an outdated theme. When nothing needs attention, it shows **No issues detected**.

If you need help, you can also contact your hosting provider to find out your current settings and ask them to make adjustments if needed. Remember, you're paying for your hosting service, so make sure you're getting the full value.

{% hint style="warning" %}
Screenshot needed: Tools -> Site Health -> Info with the Kalium Theme section open, or the System Status card on Kalium -> Home.
{% endhint %}

### How to upgrade PHP version and increase server limits

In cases where you cannot update the PHP version yourself, you need to contact your host about this. The upgrade process is an easy process and should be something your host can do for you without impacting your website or charging you a fee. Here's a letter you can send to your hosting company:

<details>

<summary>Emailing your hosting provider</summary>

Dear Support Team,

I hope this message finds you well. I am currently using the Kalium theme on my WordPress site, which recommends using PHP 7.4 or higher and MySQL 8.0 or MariaDB 10.5. WordPress also lists PHP 7.4 as the recommended version: https://wordpress.org/about/requirements/

Could you please confirm if my hosting supports PHP 7.4 or higher and provide instructions on how to upgrade? Additionally, I would appreciate it if you could enable PHP's Zip extension and increase the server limits to the following minimum values:

```
max_execution_time = 180
memory_limit = 256M
post_max_size = 64M
upload_max_filesize = 64M
max_input_time = 60
max_input_vars = 3000
```

Thank you for your assistance.

Best regards,\
\[Your Name]

</details>
