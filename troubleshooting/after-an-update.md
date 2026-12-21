---
description: >-
  Broken layouts, missing images, lost settings and failed updates, and what
  to check after updating from Kalium 4 to Kalium 5.
---

# Problems After Updating

This page covers problems that start right after a theme update, and the ones particular to the move from Kalium 4 to Kalium 5. Almost all of them come down to a few causes: a cache still serving old files, a plugin that needs updating alongside the theme, a database upgrade that hasn't finished, or an optimization plugin rewriting the theme's code.

***

### Check these first, in order

Most problems on this page are solved before you reach the specific sections below.

1. **Clear every cache**: your caching plugin, your host's cache, and any CDN such as Cloudflare. Then hard refresh (**Ctrl+Shift+R** / **Cmd+Shift+R**).
2. **Update the plugins too.** Go to **Kalium** -> **Plugins** and update anything with a newer version. A theme update often expects newer plugins.
3. **Check the update finished.** The top bar of **Kalium** -> **Home** shows the theme version. Does it match what you expected? A failed update can leave a half-written theme folder.
4. **Look for a Database Upgrade Required notice** in the admin. If you see one, run it before you check anything else (see below).
5. **Turn off CSS/JS optimization** temporarily: minify, combine and delay JavaScript. Reload. If that fixes it, re-enable one setting at a time to find which.

***

### After updating from Kalium 4 to 5

Kalium 5 lays out the header, footer, blog, shop and search page with the builder, so the update converts your Kalium 4 settings in a database upgrade. Most problems after this update are an upgrade that hasn't run or hasn't finished, or a change Kalium 5 made on purpose.

The full procedure, with staging, backups and the way back, is on its own page:

{% content-ref url="../getting-started/migrating-from-kalium-4-to-5/README.md" %}
[README.md](../getting-started/migrating-from-kalium-4-to-5/README.md)
{% endcontent-ref %}

#### The Database Upgrade Required notice

After the update, the admin shows a **Database Upgrade Required** notice with a **Run Upgrade** button.

1. Log in as an administrator.
2. Click **Run Upgrade** on the notice.
3. Keep the page open while the button shows **Upgrade in process...**.
4. Wait until the button reads **Upgrade completed!**.
5. Clear your caches and check the front end.

{% hint style="success" %}
**Until the upgrade runs, parts of the site don't look as they did.** Like counts read zero, for example, and the blog shows the default post card. That's not data loss: the upgrade converts them.
{% endhint %}

{% hint style="warning" %}
Run the upgrade as an administrator. Other users can see the notice, but every step they run is refused and listed as failed.
{% endhint %}

<details>

<summary>The notice doesn't appear</summary>

* **Your license isn't active.** The notice appears only while the theme is activated with your license. Activate it, then reload any admin page. See [License and Activation](license-and-activation.md).
* **The upgrade already finished.** Check **Tools** -> **Site Health** -> **Info** -> **Kalium Theme** -> **Database upgrades**. A `[5.0] v5-upgrade` line reading **Applied on** and a date means it's done.
* **The site never ran Kalium 4.** A new Kalium 5 install has nothing to convert, so it's never offered the upgrade.

</details>

<details>

<summary>The notice says some steps did not finish</summary>

The notice reads "Some steps did not finish. Run the upgrade again to retry them." and lists each step with its message.

1. Click **Run Upgrade** again.
2. Repeat until the button reads **Upgrade completed!**.

A new run skips the steps that succeeded and runs only the rest, so running it again is safe. A step that reads **Waits for** another runs once that one succeeds.

**If the same step keeps failing** with a timeout or a blank error, your server is stopping the request. Raise the memory limit and the time limit, then run it again. See [How to upgrade PHP version and increase server limits](../getting-started/introduction/before-getting-started/server-requirements.md#how-to-upgrade-php-version-and-increase-server-limits).

How to check the result in Site Health is in [If a Step Fails](../getting-started/migrating-from-kalium-4-to-5/README.md#if-a-step-fails).

</details>

<details>

<summary>The notice came back after I switched themes</summary>

The upgrade converts the settings of the theme that's active when it runs. Activate a child theme, or its parent, that still holds Kalium 4 settings, and the notice appears again for that theme. Run it again. A theme you first customized under Kalium 5 is never offered it.

</details>

#### The site looks different after the upgrade

The upgrade rebuilds your site from your Kalium 4 settings, but a few things have no Kalium 5 equivalent or work differently. The most common:

* **The breadcrumb bar is gone.** Add the **Breadcrumb** element to your header to show the trail. See [Breadcrumbs](../other/breadcrumbs.md).
* **A page's own full width header or fixed footer** has no replacement.
* **A header shows on pages it didn't before**, or stops showing. The transparent header's **Day of Month**, **Month** and **Year** rules were dropped. Check its conditions and those of your custom headers. See [Header and Menu Problems](header-and-menus.md#the-wrong-header-shows).
* **Content you added beside the WooCommerce shortcode** on the Cart, Checkout or My Account page no longer shows while that page's **Layout Builder** is on.
* **Your own CSS stopped matching.** Custom CSS written against Kalium 4's markup, theme icons or `!important` overrides may no longer apply. Converted elements keep Kalium 4's class names; new layouts don't.
* **Editing a style token doesn't move a converted layout.** The layouts the upgrade built hold pixel values. See [Settings That Follow a Token](../styling/style-tokens/settings-that-follow-a-token.md).

Everything the upgrade converts, and what it doesn't, is listed by area:

{% content-ref url="../getting-started/migrating-from-kalium-4-to-5/what-changes.md" %}
[what-changes.md](../getting-started/migrating-from-kalium-4-to-5/what-changes.md)
{% endcontent-ref %}

#### Text sizes changed, or Font Sizes is missing

**Kalium** -> **Typography** -> **Font Sizes** is gone in Kalium 5. The upgrade moves your sizes:

* **Body, heading and button sizes** to **Appearance** -> **Customize** -> **Styling** -> **Typography**.
* **Sidebar widget sizes** to **Sidebars**, and the header, footer, blog, shop and portfolio sizes to the elements and settings they styled.
* **Sizes with no setting left** to **Appearance** -> **Customize** -> **Additional CSS**, in a block marked `/* Kalium 4 Font Sizes */`.

**If a size you set with your own CSS stopped applying**, such as a rule on `h2`, that's because sizes now print after Additional CSS. Set the size in **Styling** -> **Typography** instead, and remove the rule.

{% content-ref url="../styling/typography.md" %}
[typography.md](../styling/typography.md)
{% endcontent-ref %}

#### My child theme changes stopped working

A child theme's copies of the header, footer, blog, search and store templates no longer load in Kalium 5. The builder layouts print those parts instead.

**Check first:** go to **Tools** -> **Site Health** -> **Info** and open **Kalium Theme**. **Child theme templates not used** lists each WooCommerce template copy your child theme holds that the store's layouts print in place of. The **System Status** card on **Kalium** -> **Home** flags the same thing as **Child theme templates are not used**.

**The fix:** make the change in the builder layout, or with Custom CSS, instead of a template copy. Copies of the header, footer, blog and search templates are listed in [What Changes in Kalium 5](../getting-started/migrating-from-kalium-4-to-5/what-changes.md#child-themes). Site Health doesn't list those.

{% content-ref url="child-theme-problems.md" %}
[child-theme-problems.md](child-theme-problems.md)
{% endcontent-ref %}

#### I can't find a screen or setting

Some Kalium 4 screens moved:

| Kalium 4 | Kalium 5 |
| --- | --- |
| **Kalium** -> **Status** | The **System Status** card on **Kalium** -> **Home**, and **Tools** -> **Site Health** -> **Info** -> **Kalium Theme** |
| **Theme Backups** | **Kalium** -> **Settings** -> **Version Control** |
| **Performance**, in the Customizer | **Kalium** -> **Settings** -> **Performance** |
| **Google Maps API Key** | **Kalium** -> **Settings** -> **Integrations** |
| **Font Sizes** | **Appearance** -> **Customize** -> **Styling** -> **Typography**, and the elements they sized |
| **Theme Colors** | **Appearance** -> **Customize** -> **Styling** -> **Style Tokens** |
| **Parameters and Options** -> **Page Options** | The **Kalium** sidebar in the block editor. See [Kalium Sidebar](../other/kalium-sidebar.md) |

#### I want to go back to Kalium 4

Version Control reinstalls a Kalium 4 version, and Kalium 4.8.2 and later restore your Kalium 4 settings from the backup the upgrade took. Follow the steps in [Going Back to Kalium 4](../getting-started/migrating-from-kalium-4-to-5/README.md#going-back-to-kalium-4). Changes you made in Kalium 5 aren't kept.

***

### A critical error right after updating

The update didn't complete, or a plugin is now incompatible.

**To reinstall the theme cleanly:**

1. Connect by FTP or open your host's file manager
2. Rename `wp-content/themes/kalium` to `kalium-old`
3. Download a fresh copy of the theme from your Laborator account
4. Upload it as `kalium`
5. Reload the site, then clear all caches

**If that doesn't work**, the cause is a plugin. Rename `wp-content/plugins` to `plugins-off` to disable everything at once. If the site comes back, rename the folder back and disable plugins one at a time until you find it.

{% content-ref url="critical-errors.md" %}
[critical-errors.md](critical-errors.md)
{% endcontent-ref %}

***

### Going back to an earlier version

If an update breaks something you can't fix right away, you can reinstall an earlier release.

1. Go to **Kalium** -> **Settings** -> **Version Control**.
2. Pick the version to go back to.
3. Click **Revert**, and confirm.

Version Control needs an active license. It replaces the theme files only, not your settings or content.

{% content-ref url="../getting-started/theme-settings/version-control.md" %}
[version-control.md](../getting-started/theme-settings/version-control.md)
{% endcontent-ref %}

***

### Images disappeared or show as broken

Usually a cache serving old markup, or a site move that left image addresses pointing at the old domain.

**Check first:** open a broken image in a new tab and look at its address. If it contains an old or staging domain, the problem is the address, not the theme.

**If the addresses are wrong**, run a search-and-replace across the database for the old domain. Your host can do this, or a migration plugin.

**If the addresses are right** but images still fail, regenerate your thumbnails.

{% content-ref url="image-problems.md" %}
[image-problems.md](image-problems.md)
{% endcontent-ref %}

***

### My theme settings are gone after moving the site

Theme settings are stored in the database, per site and per theme. Two things lose them:

* **Only the files were copied.** The settings stay in the old site's database.
* **A different theme is active.** A child theme and its parent each keep their own Customizer settings. If you activated the other one on the new site, its settings are the ones you see.

**To move the Customizer settings:**

1. On the original site, go to **Appearance** -> **Customize** -> **Manage Options** and export.
2. On the new site, open the same screen and import the file you downloaded.

The export carries your Customizer settings, with your custom headers, footers and views, and the Additional CSS. It doesn't carry what's set in **Kalium** -> **Settings**, such as Performance and Integrations, or your fonts. Fonts have their own **Export Fonts** in **Kalium** -> **Settings** -> **Typography**.

{% content-ref url="manage-options-in-customizer.md" %}
[manage-options-in-customizer.md](manage-options-in-customizer.md)
{% endcontent-ref %}

***

### Coming from Kalium 3

The database upgrade notice offers the Kalium 4 upgrade first, then the Kalium 5 upgrade. Run them in the order they appear.

* **Fonts reverted to a default.** Fonts are managed in **Kalium** -> **Typography**. Check your fonts are listed and active, re-add any that are missing, then clear your caches. See [Fonts](../typography/fonts/README.md).
* **Layout or spacing changed.** Kalium 3 custom CSS written against the old class names, especially rules with `!important`, can fight the new defaults. Check **Appearance** -> **Customize** -> **Additional CSS** and your child theme's stylesheet, remove those rules, and set the same value through the Customizer instead.

{% content-ref url="../getting-started/migrating-from-kalium-3-to-4/README.md" %}
[README.md](../getting-started/migrating-from-kalium-3-to-4/README.md)
{% endcontent-ref %}

***

### The mobile menu stopped working

Almost always an optimization plugin deferring or combining the theme's JavaScript.

1. In your optimization plugin, switch off **delay JavaScript execution** and **combine JavaScript**
2. Clear caches and test on a real phone, not just a narrow browser window
3. Re-enable the settings one at a time, testing the menu after each

{% content-ref url="header-and-menus.md" %}
[header-and-menus.md](header-and-menus.md)
{% endcontent-ref %}

***

### The update times out, or returns a 503 error

The update is exceeding your server's limits.

**Check first:** the **System Status** card on **Kalium** -> **Home** flags a memory limit under **128 MB**. **Tools** -> **Site Health** -> **Info** -> **Server** shows the memory limit and the time limit. Kalium needs **PHP 7.4** or newer.

**The fix:**

1. Ask your host to raise the memory limit to 256 MB and max execution time to 120 seconds
2. Try the update again
3. If it still fails, update by FTP instead: download the theme from your account and upload it manually

{% content-ref url="../getting-started/installation/installing-theme-via-ftp.md" %}
[installing-theme-via-ftp.md](../getting-started/installation/installing-theme-via-ftp.md)
{% endcontent-ref %}

***

### WPBakery elements are missing after an update

Kalium's elements are registered by the theme, so an outdated theme can lose them even when WPBakery itself is up to date.

**Update Kalium first**, then WPBakery from **Kalium** -> **Plugins**.

***

### Spacing or margins changed after updating WPBakery

Clear every cache first. This is usually all it takes.

If it persists, check whether your custom CSS targets WPBakery's own class names. Those change between major versions, so a rule that worked before may now be pointing at nothing.
