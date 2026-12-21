---
description: >-
  List, check, install, verify and remove starter sites from the command line,
  with every subcommand and option.
---

# Starter Sites

This page covers the `wp kalium starter-site` commands: listing the starter sites, checking a server, installing one in a single step or in parts, verifying an install and removing it.

The commands do what **Kalium** -> **Starter Sites** does in the admin. They're useful for automated deployments, staging pipelines and setting up a site without the dashboard.

### Namespace

All commands are under `wp kalium starter-site`. A starter site is named by its ID, which `list` shows.

***

### Commands

#### List Starter Sites

Lists the starter sites available to install.

```bash
wp kalium starter-site list [--builder=<builder>] [--installed]
```

**Options**

| Option                | Description                                                         |
| --------------------- | ------------------------------------------------------------------- |
| `--builder=<builder>` | Lists only the starter sites built with that builder: `gutenberg`, `elementor` or `wpb` (WPBakery) |
| `--installed`         | Lists only installed starter sites                                  |

**Example output**

The IDs, names and builders below are examples. Run the command to see the current list.

```
+---+-------------+-----------+----------------+
| # | id          | name      | builders       |
+---+-------------+-----------+----------------+
| 1 | agency      | Agency    | wpb            |
| 2 | * bookstore | Bookstore | gutenberg, wpb |
+---+-------------+-----------+----------------+
```

The installed starter site is marked with `*`. The **builders** column lists the builders the starter site comes in, in order. The first is the one the other commands use when you leave out `--builder`.

***

#### Check the Server

Checks whether the site meets what installing a starter site needs, as the admin's install dialog does before it starts.

```bash
wp kalium starter-site check <id> [--builder=<builder>]
```

**Arguments and options**

| Argument or option    | Description                                    |
| --------------------- | ---------------------------------------------- |
| `<id>`                | **Required.** ID of the starter site to check for |
| `--builder=<builder>` | Builder of the starter site                    |

It prints one row per check, with its `id`, `status` (`ok`, `warning` or `error`) and a message that names both numbers:

| Check    | Passes when                                                                 | Otherwise |
| -------- | --------------------------------------------------------------------------- | --------- |
| `memory` | PHP's memory limit is 256 MB or more, or unlimited                          | warning   |
| `zip`    | PHP's Zip extension is installed                                            | error     |
| `disk`   | The uploads folder has room for the starter site's media, and for its plugins when some aren't installed | error |
| `api`    | The site can reach Laborator's server                                       | error     |
| `time`   | PHP's time limit is 0 or at least 30 seconds                                | warning   |

The command ends with *This site can install the starter site.*, or fails with *This site cannot install the starter site.* when any check is an error. Warnings don't fail it.

**Example**

```bash
wp kalium starter-site check bookstore
```

***

#### Install a Starter Site

Installs a starter site in one step: its plugins, then its content.

```bash
wp kalium starter-site install <id> [--builder=<builder>] [--regenerate-thumbnails]
```

**Arguments and options**

| Argument or option        | Description                                     |
| ------------------------- | ----------------------------------------------- |
| `<id>`                    | **Required.** ID of the starter site to install |
| `--builder=<builder>`     | Builder to install it with                      |
| `--regenerate-thumbnails` | Regenerates the starter site's image sizes after the install |

`install` runs these steps, each as its own WP-CLI process:

1. `uninstall --all`, when a starter site is already installed. One starter site is installed at a time.
2. `install-plugins`, for the required plugins.
3. `import-content`, for the content.
4. `regenerate-thumbnails`, with `--regenerate-thumbnails`.

{% hint style="warning" %}
`install` removes the starter site that's already installed, with its content, before it starts. It asks no question.
{% endhint %}

**Example**

```bash
# Install the Bookstore starter site with its first listed builder
wp kalium starter-site install bookstore

# Install it with WPBakery and regenerate the image sizes
wp kalium starter-site install bookstore --builder=wpb --regenerate-thumbnails
```

***

#### Install Plugins Only

Installs and activates the plugins a starter site needs, without importing content. Plugins already installed are only activated.

```bash
wp kalium starter-site install-plugins <id> [--builder=<builder>]
```

**Arguments and options**

| Argument or option    | Description                          |
| --------------------- | ------------------------------------ |
| `<id>`                | **Required.** ID of the starter site |
| `--builder=<builder>` | Builder of the starter site          |

**Example**

```bash
wp kalium starter-site install-plugins bookstore --builder=wpb
```

***

#### Import Content Only

Imports a starter site's content. Install its plugins first.

```bash
wp kalium starter-site import-content <id> [--builder=<builder>]
```

**Arguments and options**

| Argument or option    | Description                          |
| --------------------- | ------------------------------------ |
| `<id>`                | **Required.** ID of the starter site |
| `--builder=<builder>` | Builder of the starter site          |

`import-content` doesn't remove a starter site that's already installed. Only `install` does. When the site already has content that keeps some of the starter site's posts from their own IDs, the command prints a warning and installs those posts beside it.

**Example**

```bash
wp kalium starter-site import-content bookstore --builder=wpb
```

***

#### Regenerate Thumbnails

Regenerates the image sizes of the images a starter site imported. Other images in the Media Library aren't touched.

```bash
wp kalium starter-site regenerate-thumbnails <id> [--builder=<builder>]
```

**Arguments and options**

| Argument or option    | Description                          |
| --------------------- | ------------------------------------ |
| `<id>`                | **Required.** ID of the starter site |
| `--builder=<builder>` | Builder of the starter site          |

**Example**

```bash
wp kalium starter-site regenerate-thumbnails bookstore --builder=wpb
```

***

#### Verify an Install

Compares an installed starter site with the starter site's own content, and reports what differs.

```bash
wp kalium starter-site verify <id> [--builder=<builder>]
```

**Arguments and options**

| Argument or option    | Description                                   |
| --------------------- | --------------------------------------------- |
| `<id>`                | **Required.** ID of the starter site to verify |
| `--builder=<builder>` | Builder of the starter site                   |

It prints one row per check, with the number of differences and the first five:

| Check        | Compares                                                                         |
| ------------ | -------------------------------------------------------------------------------- |
| `IDs`        | Each post and term is on the site under its own ID                               |
| `Origin`     | No content, meta or option still holds the demo's own address                    |
| `Media`      | Each imported image's files exist, and its data matches the starter site's       |
| `References` | Featured images, galleries, links and settings name the posts, terms and images they should |
| `Counts`     | The number of posts of each type and terms of each taxonomy                      |

The command ends with *The site matches the pack.*, or fails with the number of differences. When the content file was deleted after the install, `verify` downloads it again, so it needs the same connection and license as an install.

**Example**

```bash
wp kalium starter-site verify bookstore
```

***

#### Uninstall a Starter Site

Removes an installed starter site: the content, media and settings it added, and the settings it changed go back to what they were.

```bash
wp kalium starter-site uninstall [<id>] [--all]
```

**Arguments and options**

| Argument or option | Description                                                        |
| ------------------ | ------------------------------------------------------------------ |
| `<id>`             | ID of the starter site to uninstall. Required unless you use `--all` |
| `--all`            | Uninstalls every installed starter site, the last installed first  |

**Example**

```bash
wp kalium starter-site uninstall bookstore

# Remove whatever is installed
wp kalium starter-site uninstall --all
```

Unlike the admin's uninstall, the command doesn't install or activate the starter site's plugins first, and doesn't deactivate them afterwards. Content a plugin keeps in its own tables, such as Slider Revolution's sliders or a forms plugin's forms, is removed only while that plugin is active. The command prints a warning for what stays. To remove everything, run `install-plugins` for the same starter site first.

***

### Typical Workflow

{% tabs %}
{% tab title="Quick Installation" %}
```bash
# 1. List the starter sites
wp kalium starter-site list

# 2. Check the server
wp kalium starter-site check bookstore

# 3. Install the starter site
wp kalium starter-site install bookstore --regenerate-thumbnails
```
{% endtab %}

{% tab title="Step-by-Step Installation" %}
```bash
# 1. Install the required plugins
wp kalium starter-site install-plugins bookstore --builder=wpb

# 2. Import the content
wp kalium starter-site import-content bookstore --builder=wpb

# 3. Regenerate image sizes (optional)
wp kalium starter-site regenerate-thumbnails bookstore --builder=wpb

# 4. Compare the result with the starter site (optional)
wp kalium starter-site verify bookstore --builder=wpb
```
{% endtab %}

{% tab title="Cleanup" %}
```bash
# Activate the plugins so their content is removed too, then uninstall
wp kalium starter-site install-plugins bookstore
wp kalium starter-site uninstall bookstore
```
{% endtab %}
{% endtabs %}

***

### Error Handling

The command stops with an error when:

* The ID is missing: *ID is required.*
* No starter site has that ID, or none comes in the builder you named: *Starter site not found.*
* `list` finds nothing to show: *No starter sites found.*
* `uninstall` names a starter site that isn't installed: *Starter site is not installed.*
* A plugin can't be downloaded: *Error: Could not determine download URL for plugin: ...*
* A download is refused because the theme isn't registered: *Please register the theme in order to download starter site files!*
* An import step reports an error. Notices that don't stop an install print as warnings.

***

### Notes

* Leaving out `--builder` uses the starter site's first builder, the first entry in the **builders** column of `list`.
* The builders are `gutenberg`, `elementor` and `wpb`. `--builder` matters only when a starter site comes in more than one.
* `install` runs `install-plugins`, `import-content` and `regenerate-thumbnails` as separate processes.
* The command line has no time limit, so each import step runs to its end in one go.
* The Portfolio post type is registered while a starter site command runs, so portfolio items in a starter site are imported even when Portfolio is off.
* Starter site files download only for a registered theme. Activate the license first. See [License Management](license-management.md).
