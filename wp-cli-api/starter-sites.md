---
description: List, check, install, verify and remove starter sites with wp kalium starter-site.
---

# Starter Sites

`wp kalium starter-site` does from a terminal what **Kalium** -> **Starter Sites** does in the admin. Starter site files download only with an activated license, so run `wp kalium license activate` first. See [WP-CLI](README.md).

```bash
wp kalium starter-site list
wp kalium starter-site check bookstore
wp kalium starter-site install bookstore --regenerate-thumbnails
```

### What every command takes

| Argument or option | Meaning |
| --- | --- |
| `<id>` | The starter site's ID, as `list` shows it. Required everywhere but in `list` and `uninstall --all` |
| `--builder=<builder>` | The page builder the starter site is made with: `gutenberg`, `elementor` or `wpb` (WPBakery). It matters only when a starter site comes in more than one. Left out, the first in the starter site's **builders** column is used |

### list

```bash
wp kalium starter-site list [--builder=<builder>] [--installed]
```

`--builder` lists only the starter sites that come in that builder, and `--installed` only the installed one. It's marked with `*`:

```
+---+-------------+-----------+----------------+
| # | id          | name      | builders       |
+---+-------------+-----------+----------------+
| 1 | agency      | Agency    | wpb            |
| 2 | * bookstore | Bookstore | gutenberg, wpb |
+---+-------------+-----------+----------------+
```

The IDs and names above are examples. Run the command for the current list.

### check

```bash
wp kalium starter-site check <id> [--builder=<builder>]
```

Runs the checks the admin's install dialog runs before it starts, one row each with `ok`, `warning` or `error`:

| Check | Passes when | Otherwise |
| --- | --- | --- |
| `memory` | PHP's memory limit is 256 MB or more, or unlimited | warning |
| `zip` | PHP's Zip extension is installed | error |
| `disk` | The uploads folder has room for the starter site's media, and for its plugins when some aren't installed | error |
| `api` | The site can reach Laborator's server | error |
| `time` | PHP's time limit is 0 or at least 30 seconds | warning |

It ends with *This site can install the starter site.*, or fails with *This site cannot install the starter site.* when a check is an error. Warnings don't fail it.

### install

```bash
wp kalium starter-site install <id> [--builder=<builder>] [--regenerate-thumbnails]
```

Installs a starter site in one go. It runs these as separate WP-CLI processes:

1. `uninstall --all`, when a starter site is already installed. Only one is installed at a time.
2. `install-plugins`
3. `import-content`
4. `regenerate-thumbnails`, with `--regenerate-thumbnails`

{% hint style="warning" %}
`install` removes the starter site that's already installed, with its content, and asks no question.
{% endhint %}

```bash
# With WPBakery, and with the image sizes regenerated
wp kalium starter-site install bookstore --builder=wpb --regenerate-thumbnails
```

### The steps one at a time

```bash
wp kalium starter-site install-plugins <id> [--builder=<builder>]
wp kalium starter-site import-content <id> [--builder=<builder>]
wp kalium starter-site regenerate-thumbnails <id> [--builder=<builder>]
```

| Command | What it does |
| --- | --- |
| `install-plugins` | Installs and activates the plugins the starter site needs. A plugin that's already installed is only activated |
| `import-content` | Imports the content. Run `install-plugins` first. It doesn't remove a starter site that's already installed. When content on the site keeps some of the starter site's posts from their own IDs, it prints a warning and imports those posts beside what's there |
| `regenerate-thumbnails` | Regenerates the image sizes of the images the starter site imported. Other images in the Media Library aren't touched |

The command line has no time limit, so each step runs to its end in one go. The Portfolio post type is registered while a command runs, so a starter site's portfolio items are imported even with Portfolio off.

### verify

```bash
wp kalium starter-site verify <id> [--builder=<builder>]
```

Compares an installed starter site with the starter site's own content. Each row gives the number of differences and the first five:

| Check | Compares |
| --- | --- |
| `IDs` | Each post and term is on the site under its own ID |
| `Origin` | No content, meta or option still holds the demo's own address |
| `Media` | Each imported image's files exist, and its data matches the starter site's |
| `References` | Featured images, galleries, links and settings name the posts, terms and images they should |
| `Counts` | The number of posts of each type and terms of each taxonomy |

It ends with *The site matches the pack.*, or fails with the number of differences. If the content file was deleted after the install, `verify` downloads it again, which needs the same connection and license as an install.

### uninstall

```bash
wp kalium starter-site uninstall [<id>] [--all]
```

Removes the content, media and settings an installed starter site added, and puts the settings it changed back as they were. `--all` removes every installed starter site, the last installed first.

The admin's uninstall installs and activates the starter site's plugins first, and deactivates them afterward. The command does neither, and content a plugin keeps in its own tables, such as Slider Revolution's sliders or a forms plugin's forms, is removed only while that plugin is active. It prints a warning for what stays. To remove everything:

```bash
wp kalium starter-site install-plugins bookstore
wp kalium starter-site uninstall bookstore
```

### Errors

| Message | Cause |
| --- | --- |
| *ID is required.* | `uninstall` was run with neither an ID nor `--all` |
| *Starter site not found.* | No starter site has that ID, or it doesn't come in the builder you named |
| *No starter sites found.* | `list` has nothing to show |
| *Starter site is not installed.* | `uninstall` named a starter site that isn't installed |
| *Error: Could not determine download URL for plugin: ...* | A plugin can't be downloaded |
| *Please register the theme in order to download starter site files!* | The license isn't activated on this site |

An import step that reports an error stops the command too. Notices that don't stop an install print as warnings.
