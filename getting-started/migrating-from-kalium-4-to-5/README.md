---
description: Upgrade a Kalium 4 site to Kalium 5, run the database upgrade, and go back to Kalium 4 if you need to.
---

# Migrating from Kalium 4 to 5

Kalium 5 lays out the header, footer, blog, shop and search page with the builder, so the update comes with a database upgrade that rebuilds them from your Kalium 4 settings. Do it on a copy of your site first, and repeat the same steps on the live site once the copy looks right.

[What Changes in Kalium 5](what-changes.md) lists what the upgrade converts and what doesn't carry over. Read it before you start if you use a child theme or custom CSS.

### 1. Create a staging site

A staging site is a private copy of your site. It doesn't count toward your license's activation limit (see [License](../license/README.md)). Many hosts create one for you from their control panel. Otherwise, pick one of these:

{% tabs %}
{% tab title="WP Toolkit" %}
{% embed url="https://www.youtube.com/watch?v=bKrNZENgils" fullWidth="false" %}

WP Toolkit clones your WordPress installation, files and database, into a separate site.

1. Log in to **cPanel** and open **WP Toolkit**.
2. Select the WordPress installation you want to copy.
3. In the **Dashboard** tab, click the **Clone** link below the tabs.
4. Clone the site to a **staging** subdomain.
{% endtab %}

{% tab title="A plugin" %}
{% embed url="https://www.youtube.com/watch?v=_YLHGuWf80k" %}

A plugin can copy your site into a staging site. **All-in-One WP Migration** exports your site and imports it on the staging site. **UpdraftPlus** offers staging in its premium version.

Raise the PHP memory limit, time limit and upload size first, so the copy doesn't stop halfway. See [Server Requirements](../server-requirements.md).
{% endtab %}

{% tab title="WP-CLI" %}
{% embed url="https://www.youtube.com/watch?t=0&v=Mgsg1LdbiCw" %}

[WP-CLI](https://wp-cli.org) copies the site from the command line. These steps assume a blank database `my_staging_db`, the live site in `/path/to/live-site/` and the staging site in `/path/to/staging-site/`.

1.  Copy the files and export the database:

    ```sh
    cd /path/to/live-site/
    cp -r . /path/to/staging-site/
    wp db export /path/to/staging-site/my-exported-db.sql
    ```
2.  In the staging directory, remove `.htaccess` to avoid redirects to the live site:

    ```sh
    cd /path/to/staging-site/
    rm .htaccess
    ```
3.  Set the staging database details:

    ```sh
    wp config set DB_NAME my_staging_db
    wp config set DB_USER my_user
    wp config set DB_PASSWORD my_pass
    wp config set DB_HOST localhost
    ```
4.  Import the database and replace the live address with the staging one:

    ```sh
    wp db import my-exported-db.sql
    wp search-replace 'my-live-site.com' 'staging.my-live-site.com'
    ```
{% endtab %}
{% endtabs %}

### 2. Back up your site

Back up the site's files and its database, and store both copies outside the site.

Kalium 5 doesn't back up the theme before an update, as Kalium 4's Theme Backups did. The upgrade keeps a copy of your Kalium 4 settings (see [The Kalium 4 settings backup](#the-kalium-4-settings-backup)), which doesn't cover your content, uploads or files.

### 3. Update to Kalium 5

1. Make sure your license is activated on the site. See [Install and Activate Kalium](../installation/README.md).
2. Go to **Dashboard** -> **Updates**.
3. Select **Kalium** and click **Update Themes**.

If you use a child theme, keep it active. [Updating Kalium](../installation/updating-kalium.md) has the other ways to update.

{% hint style="warning" %}
Run the database upgrade right after the update. Until it runs, parts of the site don't look as they did: like counts read zero, for example, and the blog shows the default post card.
{% endhint %}

### 4. Run the database upgrade

After the update, the admin shows a **Database Upgrade Required** notice.

1. Log in as an administrator. Other roles can't run the upgrade.
2. On the notice, click **Run Upgrade**.
3. Keep the page open while the button shows **Upgrade in process...** and its progress.
4. Wait until the button reads **Upgrade completed!**
5. Check the site's front end: the header, footer, blog, shop and search page.

{% hint style="warning" %}
Screenshot needed: a Kalium 4 site right after updating to Kalium 5, logged in as an administrator. Show: the "Database Upgrade Required" notice three times, stacked in one image: before ("Run Upgrade" and "Review Upgrade Instructions"), while running ("Upgrade in process..." with its percentage) and finished ("Upgrade completed!"). Caption: "The database upgrade, before, running and done".
{% endhint %}

The notice appears on a site that ran Kalium 4 or Kalium 3 before, and only while the theme is activated with your license. Its **Review Upgrade Instructions** button opens this page.

Coming from Kalium 3? The notice offers the Kalium 4 upgrade first. See [Upgrading from Kalium 3](../migrating-from-kalium-3-to-4/README.md).

<details>

<summary>What each step converts</summary>

The upgrade runs in 14 steps, each a request of its own. The notice and Site Health name them:

| Step | What it converts |
| --- | --- |
| `backup` | Copies your Kalium 4 settings before anything changes |
| `fonts` | Fonts and Font Sizes still stored in Kalium 3's format, on a site that came from Kalium 3 |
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
| `finish` | The Kalium 4 widget areas the site keeps, and marks the theme as converted |

Nothing converts before `backup` succeeds, and `finish` runs only after every other step has.

</details>

### If a step fails

When a step doesn't finish, the notice stays. It reads "Some steps did not finish. Run the upgrade again to retry them." and lists each step by name with its message. Click **Run Upgrade** again, and repeat until the button reads **Upgrade completed!**

A new run skips the steps that succeeded and runs only the rest. It never changes what an earlier run wrote, so running it again is safe.

* "Waits for ..." means the step needs another one that hasn't succeeded yet. It runs once that one does.
* The `header`, `layouts` and `template-parts` steps name each custom header, view or heading they couldn't make, after making the rest. The next run makes only the missing ones.
* A closed tab, a timeout or a fatal error ends the run early. A step that ended this way isn't listed after a reload, but the notice stays and runs it again.

{% hint style="warning" %}
Screenshot needed: a database upgrade that ended with two steps unfinished. Show: the notice with "Some steps did not finish. Run the upgrade again to retry them.", the two steps listed by name with their messages, one of them reading "Waits for ...", and the "Run Upgrade" button. Caption: "Steps that didn't finish are listed by name".
{% endhint %}

If the same step keeps failing with a timeout or a fatal error, raise your server's limits. See [How to upgrade PHP version and increase server limits](../server-requirements.md#how-to-upgrade-php-version-and-increase-server-limits). [Problems After Updating](../../troubleshooting/after-an-update.md) covers what can go wrong after the upgrade has run.

#### Check the upgrade in Site Health

Go to **Tools** -> **Site Health** -> **Info**, expand **Kalium Theme**, and find the `[5.0] v5-upgrade` line under **Database upgrades**. It reads one of:

* **Applied on** and a date: every step succeeded.
* **N of 14 steps succeeded**: some steps are still due. Run the upgrade again from the notice.
* **Not run yet**: no step has run.

With White Label on, the section takes your agency name, and **Hide Site Health Section** removes it.

### Switching themes after the upgrade

The upgrade converts the settings of the theme that's active when it runs. If you then activate a child theme, or its parent, that still holds Kalium 4 settings, the notice appears again and the upgrade runs on that theme. A theme you first customize under Kalium 5 is never offered the upgrade.

### The Kalium 4 settings backup

The `backup` step copies your Kalium 4 settings before any other step runs:

* Every Customizer setting
* Your fonts and Font Sizes
* The Additional CSS
* The page settings the upgrade rewrites: container width, logo width, and template part placement and display conditions

The copy is kept in the database, once for each theme the upgrade runs on, and the admin doesn't show it. Running the upgrade again keeps the first copy. Kalium 4.8.3 and later use it to restore your settings.

### Going back to Kalium 4

Version Control installs a Kalium 4 version, and Kalium 4 then restores your settings from the backup.

{% hint style="danger" %}
Go back to Kalium 4.8.3 or later. Earlier Kalium 4 versions have no **Restore Kalium 4 Settings**, and can't read the converted settings.
{% endhint %}

1. In Kalium 5, go to **Kalium** -> **Settings** -> **Version Control**.
2. Select **4.8.3** or a later Kalium 4 version and click **Revert**.
3. In the dialog, click **Revert** followed by the version number, and wait until the screen reports that the theme was updated.
4. Open any admin page. Kalium 4 shows the **Restore Kalium 4 Settings** notice.
5. Click **Restore Settings** and wait until the button reads **Settings restored!**

{% hint style="warning" %}
Screenshot needed: a site reverted from Kalium 5 to Kalium 4.8.3 with Version Control, on any admin page. Show: the "Restore Kalium 4 Settings" notice with its "Restore Settings" button; crop out the rest of the admin. Caption: "Kalium 4 offers to restore your settings".
{% endhint %}

Version Control replaces the theme files only, so Kalium 4 starts on the converted settings. Restore them before you check the site. The restore puts back what the backup holds: changes you made in Kalium 5 aren't kept. If you update to Kalium 5 again later, the upgrade runs again from the restored settings and takes a new backup.

* Version Control needs an active license, and the theme's folder must be named `kalium`. See [Version Control](../theme-settings/version-control.md).
* The restore covers the active theme. If the upgrade ran on a child theme and on its parent, activate each in turn and restore it.

### After the upgrade

Two pages tell you where your Kalium 4 options are now: [What Changes in Kalium 5](what-changes.md) for everything, and [Where Font Sizes Went](font-sizes.md) for each Font Sizes setting. For how Kalium 5 is meant to be used, take [A Tour of Kalium 5](../a-tour-of-kalium-5.md).

{% content-ref url="what-changes.md" %}
[what-changes.md](what-changes.md)
{% endcontent-ref %}
