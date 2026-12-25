---
description: What to check when something breaks after a theme update, including the database upgrade from Kalium 4 to Kalium 5.
---

# Problems After Updating

A problem that starts right after an update is usually a cache serving old files, a plugin that needs updating with the theme, or a database upgrade that hasn't run. Run [the four checks](README.md#the-four-checks) first: they settle most of what follows.

### A Database Upgrade Required notice shows

The update needs to convert your saved settings, and it waits for you to start it.

1. Log in as an administrator. Other users see the notice, but every step they run is refused.
2. Click **Run Upgrade**. On the Kalium 5 upgrade, **Review Upgrade Instructions** opens the migration guide first.
3. Keep the page open while the button reads **Upgrade in process...**.
4. When it reads **Upgrade completed!**, clear your caches and check the site.

Until the upgrade runs, parts of the site look different: like counts read zero and the blog shows the default post card, for example. Nothing is lost. See [Migrating from Kalium 4 to 5](../getting-started/migrating-from-kalium-4-to-5/README.md).

{% hint style="warning" %}
Screenshot needed: update a Kalium 4 site to Kalium 5 and open any admin screen before running the upgrade. Show: the Database Upgrade Required notice with the Run Upgrade and Review Upgrade Instructions buttons; crop out the rest of the screen. Caption: "The notice waits until you click Run Upgrade".
{% endhint %}

### The upgrade notice doesn't appear

After an update from Kalium 4, the notice shows only on a licensed site that still has Kalium 4 settings to convert.

1. Check the license. The notice appears only while the theme is activated. Activate it, then reload any admin screen. See [License and Activation Problems](license-and-activation.md).
2. Check whether the upgrade already ran. In **Tools** -> **Site Health** -> **Info** -> **Kalium Theme**, **Database upgrades** shows a `[5.0] v5-upgrade` line with **Applied on** and a date when it's done.

A site that never ran Kalium 4 has nothing to convert and is never offered the upgrade.

### The notice says some steps did not finish

The notice reads "Some steps did not finish. Run the upgrade again to retry them." and lists each step with its message.

1. Click **Run Upgrade** again. A new run skips the steps that succeeded, so repeating it is safe.
2. Repeat until the button reads **Upgrade completed!**. A step that reads **Waits for** another step runs once that one succeeds.
3. If the same step fails each time with a timeout or an empty error, your server is stopping the request. Raise the memory limit and the time limit, then run it again. See [How to upgrade PHP version and increase server limits](../getting-started/server-requirements.md#how-to-upgrade-php-version-and-increase-server-limits).

### The upgrade notice came back after I switched themes

The upgrade converts the settings of the theme that's active when it runs. A child theme and its parent each keep their own, so activating the one that still holds Kalium 4 settings brings the notice back for it.

Run the upgrade again if you plan to use that theme's settings. If you'd rather copy the converted settings across, use **Transfer Options** instead. See [Manage Options](../getting-started/manage-options.md).

### The site looks different after the Kalium 5 upgrade

The upgrade rebuilds the header, footer, blog, shop and search page from your Kalium 4 settings, and a few things work differently afterward:

* The breadcrumb bar is gone. Add a **Breadcrumb** element to the header. See [Breadcrumbs](../other/breadcrumbs.md).
* A header shows on other pages than before. Check the **Display Conditions** of the transparent header and of each custom header. See [Header and Menu Problems](header-and-menus.md).
* Content you added beside WooCommerce's shortcode on the Cart, Checkout or My Account page doesn't show while that page's **Layout Builder** is on. See [Shop Problems](shop-problems.md).
* Widgets from the off-canvas panels are in the **Off-Canvas Top (Legacy)** and **Off-Canvas Side (Legacy)** widget areas.
* Your own CSS no longer matches. CSS written for Kalium 4's markup may not apply to layouts built in Kalium 5.
* Editing a style token doesn't move a converted layout, because the upgrade wrote pixel values. See [Style Tokens](../styling/style-tokens/README.md).

[What Changes in Kalium 5](../getting-started/migrating-from-kalium-4-to-5/what-changes.md) lists everything the upgrade converts, and where each Kalium 4 screen and setting went.

### Text sizes changed, or Font Sizes is missing

Kalium 5 has no **Font Sizes** screen. The upgrade moves each size to the Customizer setting or the element it styled, and puts sizes with no setting left in **Additional CSS**.

A size you set with your own CSS, such as a rule on `h2`, can stop applying because the theme's sizes now print after Additional CSS. Set the size in **Appearance** -> **Customize** -> **Styling** -> **Typography** and remove the rule.

See [Where Font Sizes Went](../getting-started/migrating-from-kalium-4-to-5/font-sizes.md).

### My child theme's changes stopped working

Kalium 5 lays out the header, footer, blog, search and store pages in the builder, and a layout prints in place of the child theme's copy of that template.

Make the change in the layout, or with Custom CSS. [Child Theme Problems](child-theme-problems.md) lists which copies still load.

### The site shows a critical error right after the update

The update didn't finish, or a plugin doesn't work with the new version.

1. Reinstall the theme: [Critical Errors and Blank Pages](critical-errors.md) has the steps.
2. If the error stays, [test for a plugin conflict](README.md#test-for-a-plugin-conflict).

### The update times out, or returns a 503 error

The update ran past your server's memory or time limit.

1. Check the **System Status** card on **Kalium** -> **Dashboard**. It flags a memory limit under 128 MB.
2. Ask your host to raise the memory limit to 256 MB and the time limit. See [Hosting Problems](bad-hosting-environment.md).
3. Update again.
4. If it still fails, download the theme from your Kalium account and upload it by FTP. See [Install and Activate Kalium](../getting-started/installation/README.md).

### WPBakery elements are missing after an update

Kalium's WPBakery elements come from the theme, so an outdated theme can lose them while WPBakery itself is current.

1. Update Kalium.
2. Update WPBakery in **Kalium** -> **Plugins**.

### My theme settings are gone after I moved the site

Customizer settings are stored in the database, per theme. They don't travel with the files, and a child theme and its parent each have their own.

1. Check which theme is active on the new site. If the settings belong to the other one, activate it, or copy them with **Transfer Options**.
2. If the database wasn't copied, export the settings on the old site in **Appearance** -> **Customize** -> **Manage Options**, and import the file on the new one.

See [Manage Options](../getting-started/manage-options.md) for what the file carries.

### I want to go back to the version I had

Version Control reinstalls any earlier release. It replaces the theme's files and leaves your settings and content alone.

1. Go to **Kalium** -> **Settings** -> **Version Control**.
2. Pick the version.
3. Click **Revert** and confirm.

Going back from Kalium 5 to Kalium 4 also means restoring your Kalium 4 settings, which the migration guide covers. See [Version Control](../getting-started/theme-settings/version-control.md) and [Migrating from Kalium 4 to 5](../getting-started/migrating-from-kalium-4-to-5/README.md).

### I updated from Kalium 3

The notice offers the Kalium 4 upgrade first, then the Kalium 5 upgrade. Run them in the order they appear.

If fonts fall back to a default afterward, check that they're listed and active in **Kalium** -> **Typography**. See [Upgrading from Kalium 3](../getting-started/migrating-from-kalium-3-to-4/README.md).
