---
description: Upgrade a Kalium 4 site to Kalium 5, run the database upgrade, and go back to Kalium 4 if you need to.
---

# Migrating from Kalium 4 to 5

This page takes a Kalium 4 site to Kalium 5: a staging copy and a backup, the theme update, and the database upgrade that converts your settings. It also covers failed steps and the way back to Kalium 4.

Kalium 5 lays out the header, footer, blog, shop and search page with the builder, so the upgrade rebuilds them from your Kalium 4 settings. [What Changes in Kalium 5](what-changes.md) lists what it converts.

### 1. Create a Staging Site

Run the upgrade on a staging copy of your site first, and move to the live site once the copy looks right. There are several ways to create a staging site:

{% tabs %}
{% tab title="Using WP Toolkit" %}
{% embed url="https://www.youtube.com/watch?v=bKrNZENgils" fullWidth="false" %}

WP Toolkit clones your WordPress installation, files and database, into a separate staging site.

1. Log in to **cPanel** and open **WP Toolkit**.
2. Select the WordPress installation you want to copy.
3. In the **Dashboard** tab, click the **Clone** link below the tabs.
4. Clone the site to a **staging** subdomain.
{% endtab %}

{% tab title="Using WordPress Plugins" %}
{% embed url="https://www.youtube.com/watch?v=_YLHGuWf80k" %}

A plugin can copy your site into a staging site. Popular choices:

* **All-in-One WP Migration:** exports your site and imports it on the staging site.
* **UpdraftPlus:** offers staging in its premium version.

{% hint style="info" %}
When you create a staging site from the WordPress dashboard, raise the PHP **memory limit**, **max execution time** and **upload size** first, so the copy doesn't stop halfway.
{% endhint %}
{% endtab %}

{% tab title="Using WP-CLI" %}
{% embed url="https://www.youtube.com/watch?t=0&v=Mgsg1LdbiCw" %}

[WP-CLI](https://wp-cli.org) copies the site from the command line. These steps assume a blank database `my_staging_db`, the live site in `/path/to/live-site/` and the staging site in `/path/to/staging-site/`.

1.  Go to the live site's directory:

    ```sh
    cd /path/to/live-site/
    ```
2.  Copy the files to the staging directory:

    ```sh
    cp -r . /path/to/staging-site/
    ```
3.  Export the live site's database:

    ```sh
    wp db export /path/to/staging-site/my-exported-db.sql
    ```
4.  Go to the staging directory:

    ```sh
    cd /path/to/staging-site/
    ```
5.  Remove `.htaccess` to avoid redirects to the live site:

    ```sh
    rm .htaccess
    ```
6.  Set the staging database details:

    ```sh
    wp config set DB_NAME my_staging_db
    wp config set DB_USER my_user
    wp config set DB_PASSWORD my_pass
    wp config set DB_HOST localhost
    ```
7.  Import the database:

    ```sh
    wp db import my-exported-db.sql
    ```
8.  Replace the live URL with the staging URL:

    ```sh
    wp search-replace 'my-live-site.com' 'staging.my-live-site.com'
    ```
{% endtab %}
{% endtabs %}

A staging domain doesn't count toward your license's activation limit. See [Activation Scope](../license/activation-scope.md) for the domains that count as staging.

### 2. Back Up Your Site

1. Back up the site's files.
2. Back up the site's database.
3. Store both copies outside the site.

{% hint style="warning" %}
Kalium 5 doesn't back up the theme before an update, as Kalium 4's Theme Backups did. The upgrade keeps a copy of your Kalium 4 settings (see [The Kalium 4 settings backup](#the-kalium-4-settings-backup)), but that copy doesn't cover your content, uploads or files.
{% endhint %}

### 3. Update to Kalium 5

1. Make sure your license is activated on the site. See [License Activation](../installation/license-activation.md).
2. Go to **Dashboard** -> **Updates**.
3. Select **Kalium** and click **Update Themes**.

If you use a child theme, keep it active. [Updating Kalium](../installation/updating-kalium.md) covers the other ways to update.

{% hint style="warning" %}
Run the database upgrade right after the update. Until it runs, parts of the site don't look as they did: like counts read zero, for example, and the blog shows the default post card.
{% endhint %}

### 4. Run the Database Upgrade

After the update, the admin shows a **Database Upgrade Required** notice.

1. Log in as an administrator.
2. On the **Database Upgrade Required** notice, click **Run Upgrade**.
3. Keep the page open while the button shows **Upgrade in process...** and its progress.
4. Wait until the button reads **Upgrade completed!**.
5. Check the site's front end: the header, footer, blog, shop and search page.

The notice's **Review Upgrade Instructions** button opens this page.

The notice appears only on a site that ran Kalium 4 (or Kalium 3) before, and only while the theme is activated with your license. A new Kalium 5 install never shows it.

{% hint style="info" %}
**Coming from Kalium 3?** The notice shows the upgrades one at a time. It offers the Kalium 4 upgrade first, then runs Kalium 4's automatic upgrades, then offers the Kalium 5 upgrade. Read [Migrating from Kalium 3 to 4](../migrating-from-kalium-3-to-4/README.md) before you start.
{% endhint %}

<details>

<summary>What each step converts</summary>

The upgrade runs in 13 steps, each a request of its own. The notice and Site Health name them:

| Step | What it converts |
| --- | --- |
| `backup` | Copies your Kalium 4 settings before anything changes |
| `settings` | Performance, the Google Maps API key, Full Width Container, the Image Placeholder gradient, the Scroll to Top icon and the list product card |
| `colors` | Theme Colors into Style Tokens |
| `header` | The header, with its transparent and sticky header and each page's header settings |
| `footer` | The footer and its colors |
| `cards` | The blog card, the search result card and the product cards' font sizes |
| `typography` | Font Sizes |
| `layouts` | Blog Page, Post Page, the search page and pages into layouts, with each page's own heading |
| `portfolio` | Likes |
| `woocommerce` | The Product Catalog, Product Page, Cart, Checkout and My Account layouts, and the Category Card |
| `template-parts` | Template parts at locations Kalium 5 removed, and headings on pages that show no layout |
| `blog-posts` | The cards of the Blog Posts block, Elementor widget and WPBakery element |
| `finish` | Marks the theme as converted |

Nothing converts before `backup` succeeds, and `finish` runs only after every other step has.

</details>

### If a Step Fails

When a step doesn't finish, the notice stays. It reads "Some steps did not finish. Run the upgrade again to retry them." and lists each step by name with its message. The button goes back to **Run Upgrade**.

1. Note the steps the notice lists.
2. Click **Run Upgrade** again.
3. Repeat until the button reads **Upgrade completed!**.

A new run skips the steps that succeeded and runs only the rest. It never changes what an earlier run wrote, so running it again is safe.

* **"Waits for ..."** means the step needs another one that hasn't succeeded yet. It runs once that one does.
* **The `header`, `layouts` and `template-parts` steps** name each custom header, view or heading they couldn't make, after making the rest. The next run makes only the missing ones.
* **A closed tab, a timeout or a fatal error** ends the run early. Run it again: it ends with the same result. A step that ended this way isn't listed after a reload, but the notice stays and runs it again.

If the same step keeps failing with a timeout or a fatal error, raise your server's limits. See [How to upgrade PHP version and increase server limits](../introduction/before-getting-started/server-requirements.md#how-to-upgrade-php-version-and-increase-server-limits).

#### Check the upgrade in Site Health

1. Go to **Tools** -> **Site Health**.
2. Open the **Info** tab.
3. Expand the **Kalium Theme** section.
4. Find **Database upgrades**, and its `[5.0] v5-upgrade` line.

The line reads one of:

* **Applied on** and a date: every step succeeded.
* **N of 13 steps succeeded**: the upgrade ran, and some steps are still due. Run it again from the notice.
* **Not run yet**: no step has run.

With White Label on, the section takes your agency name, and **Hide Site Health Section** removes it.

### Switching Themes After the Upgrade

The upgrade converts the settings of the theme that's active when it runs. If you then activate a child theme or its parent that still holds Kalium 4 settings, the notice appears again, and the upgrade runs on that theme. A theme you first customize under Kalium 5 is never offered the upgrade.

### The Kalium 4 Settings Backup

The `backup` step copies your Kalium 4 settings before any other step runs:

* Every Customizer setting
* Your fonts and Font Sizes
* The Additional CSS
* The page settings the upgrade rewrites: container width, logo width, and template part placement and display conditions

The copy is kept in the database, once for each theme the upgrade runs on, and the admin doesn't show it. Running the upgrade again keeps the first copy. Kalium 4.8.2 and later use it to restore your settings (see below).

### Going Back to Kalium 4

Version Control installs a Kalium 4 version, and Kalium 4 then restores the settings from the backup.

{% stepper %}
{% step %}
#### Pick a Kalium 4 version

1. In Kalium 5, go to **Kalium** -> **Settings** -> **Version Control**.
2. Select **4.8.2** or a later Kalium 4 version.
{% endstep %}

{% step %}
#### Revert the theme

1. Click **Revert**.
2. In the dialog, click **Revert** followed by the version number.
3. Wait until the screen reports that the theme was updated.
{% endstep %}

{% step %}
#### Restore your settings

1. Open any admin page. Kalium 4 shows the **Restore Kalium 4 Settings** notice.
2. Click **Restore Settings**.
3. Wait until the button reads **Settings restored!**.
{% endstep %}
{% endstepper %}

TODO(verify): that Version Control's list offers 4.8.2, and which released Kalium 4 package first ships Restore Kalium 4 Settings.

Version Control replaces only the theme files, so Kalium 4 starts on the converted settings, which it can't read. Restore them before you check the site. The restore puts back what the backup holds. Changes you made in Kalium 5 aren't kept.

If you update to Kalium 5 again later, the upgrade runs again from the restored settings and takes a new backup.

{% hint style="warning" %}
Kalium 4 versions before 4.8.2 have no **Restore Kalium 4 Settings**. Don't revert to one of them from an upgraded site.
{% endhint %}

* **Version Control needs** an active license, and the theme's folder must be named `kalium`. See [Version Control](../theme-settings/version-control.md).
* **The restore covers the active theme.** If the upgrade ran on a child theme and on its parent, activate each in turn and restore it.

### What Changes

The upgrade carries your Kalium 4 site into Kalium 5's builder layouts and settings:

* The header and footer become the Global Header and Global Footer.
* Blog Page, Post Page, the shop's pages and the search results become layouts in the Customizer.
* Font Sizes moves into **Styling** -> **Typography** and the elements it sized.
* Theme Colors become Style Tokens.
* Performance and the Google Maps API key move to **Kalium** -> **Settings**.
* The breadcrumb bar isn't carried over.

{% content-ref url="what-changes.md" %}
[what-changes.md](what-changes.md)
{% endcontent-ref %}

New to how Kalium 5 works? [A Tour of Kalium 5](../a-tour-of-kalium-5.md) walks you through it.
