---
description: Keeping the theme current, and what to check afterward.
---

# Updating Kalium

Kalium updates like any other WordPress theme. Keeping it current gives you the latest features, fixes and security updates. This page covers the update itself, the notices you may see afterward, and how to go back to an earlier version.

{% hint style="warning" %}
**Before you update:** back up your website and database, and make sure your Kalium license is active. Updates can't be downloaded without one. If it has expired, renew it in your [Kalium account](https://kaliumtheme.com/account).
{% endhint %}

## Update the theme

Pick the way that suits you. The first two are the usual ones: WordPress downloads and installs the update for you.

{% tabs %}
{% tab title="From Updates" %}
1. Log in to your WordPress dashboard.
2. Go to **Dashboard** -> **Updates**. A new version of Kalium is listed here when one is available.
3. Select Kalium and click **Update Themes**.
{% endtab %}

{% tab title="From Themes" %}
1. Go to **Appearance** -> **Themes**.
2. Find Kalium.
3. Click **Update Now**. The link shows only when an update is available.
{% endtab %}

{% tab title="Upload a zip" %}
{% hint style="info" %}
Use a manual update only when the automatic one isn't possible. It takes more steps, and each one is a chance for something to go wrong.
{% endhint %}

1. Log in to your [Kalium account](https://kaliumtheme.com/account).
2. Open the **Downloads** tab and click **Download**.
3. In WordPress, go to **Appearance** -> **Themes**.
4. Click **Add New Theme** at the top of the page, then **Upload Theme**.
5. Select or drag the downloaded **kalium.\[version].zip** file.
6. Click **Replace active with uploaded**.
{% endtab %}

{% tab title="FTP" %}
{% hint style="info" %}
Use a manual update only when the automatic one isn't possible. It takes more steps, and each one is a chance for something to go wrong.
{% endhint %}

1. Log in to your [Kalium account](https://kaliumtheme.com/account).
2. Open the **Downloads** tab and click **Download**.
3. Delete the existing `kalium` folder inside `~/wp-content/themes`.
4. Extract the zip file and upload the folder to your WordPress theme directory. See [Installing theme via FTP](installing-theme-via-ftp.md).
{% endtab %}
{% endtabs %}

## After the update

{% stepper %}
{% step %}
### Clear the caches

Clear your browser cache, your caching plugins and your server cache. Old cached files can cause visual issues or other problems after an update.
{% endstep %}

{% step %}
### Run the database upgrade, if asked

Some updates need to convert the settings stored in your database. They show a **Database Upgrade Required** notice in the WordPress admin. See [Database Upgrade Required](#database-upgrade-required) below.
{% endstep %}

{% step %}
### Check your site

Look through your website and make sure everything works as before. If something doesn't, see [Problems After Updating](../../troubleshooting/after-an-update.md).
{% endstep %}
{% endstepper %}

## Database Upgrade Required

After an update that changes how settings are stored, a **Database Upgrade Required** notice appears in the WordPress admin.

1. Back up your site.
2. Click **Review Upgrade Instructions**, if the notice shows it, and read them.
3. Click **Run Upgrade**.
4. Wait until the notice reports **Upgrade completed!**

<details>

<summary>A step didn't finish</summary>

The notice lists the step by name and keeps its button. Click **Run Upgrade** again to retry the steps that failed.

</details>

{% hint style="info" %}
**Updating from Kalium 4 to Kalium 5** always shows this notice, and it stays until you run the upgrade. Read [Migrating from Kalium 4 to 5](../migrating-from-kalium-4-to-5/README.md) before you run it. A new Kalium 5 installation never shows the notice.
{% endhint %}

## The System Status card

The **System Status** card on **Kalium** -> **Home** shows **Theme version is outdated** when a newer version of Kalium is available. It names the new version and links to **Dashboard** -> **Updates**.

## Go back to an earlier version

Kalium doesn't keep copies of earlier theme versions on your server. If an update causes a problem, go to **Kalium** -> **Settings** -> **Version Control** to reinstall any released version of Kalium.

{% hint style="success" %}
Version Control replaces the theme files only. Your settings, content and uploads aren't touched.
{% endhint %}

Downloading a version needs an active license, as theme updates do.

{% content-ref url="../theme-settings/version-control.md" %}
[version-control.md](../theme-settings/version-control.md)
{% endcontent-ref %}
