---
description: Activate the license, install bundled plugins and set up a starter site from a terminal, for deploy scripts and staging sites.
---

# WP-CLI

Kalium adds two command groups to WP-CLI, `wp kalium license` and `wp kalium starter-site`, and lets `wp plugin install` fetch its bundled plugins. They're for deploy scripts, staging pipelines and anyone who sets up several sites. Everything here can also be done in the admin.

### What you need

* WP-CLI on the server. `wp --version` prints a version number when it's there. Most managed WordPress hosts have it, and [wp-cli.org](https://wp-cli.org/) covers installing it.
* Kalium as the active theme. The commands come from the theme, so on any other site WP-CLI answers that `kalium` is not a registered command.
* A terminal in the site's root folder.

`wp help kalium` lists the commands, and `wp help kalium starter-site install` explains one.

{% hint style="warning" %}
A command acts at once and asks no question. `starter-site install` first removes the starter site that's already installed, with its content. Take a backup before a command that changes content, and try it on a staging site first.
{% endhint %}

### License

```bash
wp kalium license activate <license-key>
wp kalium license deactivate
```

| Command | On success | Stops with |
| --- | --- | --- |
| `activate` | `License activated successfully.` | `License is already activated.` when the site has a license, or the license server's own message for a wrong key or one with no activations left |
| `deactivate` | `License deactivated successfully.` | `There is no active license to deactivate.` |

Put the key in single quotes so the shell leaves it alone, or pass it from an environment variable in double quotes:

```bash
wp kalium license activate 'sk_abc123def456ghi789'
wp kalium license activate "$KALIUM_LICENSE_KEY"
```

A site holds one license. Deactivate it on a site you take down or move to another domain, and the activation is free for the next one. See [License](../getting-started/license/README.md).

### Bundled plugins

With an active license, WP-CLI's own command installs a bundled plugin by its slug:

```bash
wp plugin install advanced-custom-fields-pro --activate
```

| Plugin | Slug |
| --- | --- |
| ACF Pro | `advanced-custom-fields-pro` |
| WPB Page Builder | `js_composer` |
| Slider Revolution | `revslider` |
| Layer Slider | `LayerSlider` |

The theme answers for these slugs, so `--skip-themes` makes the command fail. WP-CLI prints the download address, which contains your license key: keep that output out of public build logs. See [Bundled Plugins](../getting-started/installation/bundled-plugins.md).

### Starter sites

`wp kalium starter-site` lists, checks, installs, verifies and removes starter sites. Its commands are on [their own page](starter-sites.md).

### A site in one script

This sets up a licensed site with a starter site, and stops at the first command that fails. `bookstore` stands for an ID from `wp kalium starter-site list`.

```bash
#!/bin/sh
set -e

# Kalium is installed and active, and the key is in the environment
wp kalium license activate "$KALIUM_LICENSE_KEY"

# Can this server install the starter site?
wp kalium starter-site check bookstore

# Its plugins, then its content, then the image sizes
wp kalium starter-site install bookstore --regenerate-thumbnails

# Does the site match the starter site?
wp kalium starter-site verify bookstore

# A bundled plugin the starter site didn't bring
wp plugin install advanced-custom-fields-pro --activate
```

To take a staging site down again:

```bash
wp kalium starter-site uninstall --all
wp kalium license deactivate
```

{% content-ref url="starter-sites.md" %}
[starter-sites.md](starter-sites.md)
{% endcontent-ref %}
