---
description: Update Kalium, do the three checks that follow, and go back to an earlier version if you need to.
---

# Updating Kalium

Kalium updates like any other WordPress theme. Before you start, back up your files and database, and check that your license is active: an update can't be downloaded without one. To renew, see [License](../license/README.md).

Updating from Kalium 4 to Kalium 5 is a bigger step. Read [Migrating from Kalium 4 to 5](../migrating-from-kalium-4-to-5/README.md) first.

### Update the theme

WordPress downloads and installs the update for you in the first two ways. Use the other two only when those fail.

{% tabs %}
{% tab title="From Updates" %}
1. Go to **Dashboard** -> **Updates**.
2. Select Kalium under **Themes**.
3. Click **Update Themes**.
{% endtab %}

{% tab title="From Themes" %}
1. Go to **Appearance** -> **Themes**.
2. On Kalium's card, click **Update now**. The link shows only when an update is available.
{% endtab %}

{% tab title="Upload a zip" %}
1. Log in to your [Kalium account](https://kaliumtheme.com/account), open **Downloads** and click **Download**.
2. In WordPress, go to **Appearance** -> **Themes**.
3. Click **Add Theme**, then **Upload Theme**.
4. Select **kalium.zip** and click **Install Now**.
5. Click **Replace installed with uploaded**.
{% endtab %}

{% tab title="FTP" %}
1. Log in to your [Kalium account](https://kaliumtheme.com/account), open **Downloads** and click **Download**.
2. Unzip **kalium.zip** on your computer.
3. On the server, delete the `kalium` folder inside `wp-content/themes/`.
4. Upload the new `kalium` folder in its place.
{% endtab %}
{% endtabs %}

The **System Status** card on **Kalium** -> **Dashboard** tells you when you're behind: it shows **Theme version is outdated**, names the new version and links to **Dashboard** -> **Updates**.

### After the update

1. Clear your caches: the browser's, your caching plugin's and the server's. [Where to Start](../../troubleshooting/README.md) shows how.
2. Run the database upgrade if a **Database Upgrade Required** notice appears (see below).
3. Look through your site. If something is off, see [Problems After Updating](../../troubleshooting/after-an-update.md).

### Database Upgrade Required

Some updates change how settings are stored, and show this notice in the WordPress admin until the upgrade runs.

1. Back up your site.
2. Click **Review Upgrade Instructions**, if the notice has that button, and read them.
3. Click **Run Upgrade**.
4. Wait until the button reads **Upgrade completed!**

{% hint style="warning" %}
Screenshot needed: the WordPress admin of a site that was just updated across a version with a database upgrade, before the upgrade runs. Show: the "Database Upgrade Required" notice with its "Run Upgrade" and "Review Upgrade Instructions" buttons; crop out the rest of the admin. Caption: "The notice an update shows when it has settings to convert".
{% endhint %}

If a step doesn't finish, the notice lists it by name and keeps its button. Click **Run Upgrade** again: only the steps that failed run again.

A new installation never shows the notice, and a site whose license isn't activated doesn't either.

### Go back to an earlier version

If an update causes a problem, **Kalium** -> **Settings** -> **Version Control** reinstalls any released version of Kalium. It replaces the theme's files and leaves your settings, content and uploads alone. Like an update, it needs an active license.

{% content-ref url="../theme-settings/version-control.md" %}
[version-control.md](../theme-settings/version-control.md)
{% endcontent-ref %}
