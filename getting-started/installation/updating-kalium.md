---
description: Keeping the theme current, and what to check afterwards.
---

# Updating Kalium

This page covers updating Kalium, the notices you may see after an update, and how to go back to an earlier version. Kalium updates like any other WordPress theme. Keeping it up to date gives you the latest features, fixes and security updates.

### 1. Check for Updates:

* Log in to your WordPress dashboard
* Go to **Dashboard** -> **Updates**
* If a new version of Kalium is available, it will be listed here

### 2. Update the Theme:

* In the Updates section, select Kalium and click **Update Themes**
* Alternatively, go to **Appearance** -> **Themes**, find Kalium, and click **Update Now** if an update is available

{% hint style="info" %}
Make sure your Kalium theme license is active, as it is necessary to download and install updates, and if it is expired, renew it through your account on the [Kalium](https://kaliumtheme.com) website.
{% endhint %}

### 3. Verify the Update:

After the update completes, check your website to make sure everything is working correctly.

### Database Upgrade Required

Some updates need to convert the settings stored in your database. After such an update, a **Database Upgrade Required** notice appears in the WordPress admin.

1. Back up your site.
2. Click **Review Upgrade Instructions**, if the notice shows it, and read them.
3. Click **Run Upgrade**.
4. Wait until the notice reports **Upgrade completed!**

If a step doesn't finish, the notice lists it by name and keeps its button. Click **Run Upgrade** again to retry the steps that failed.

Updating from Kalium 4 to Kalium 5 always shows this notice, and it stays until you run the upgrade. Read [Migrating from Kalium 4 to 5](../migrating-from-kalium-4-to-5/README.md) before you run it. A new Kalium 5 installation never shows the notice.

### The System Status Card

The **System Status** card on **Kalium** -> **Home** shows **Theme version is outdated** when a newer version of Kalium is available. It names the new version and links to **Dashboard** -> **Updates**.

### Optional: Manual Update

Manual updates should be avoided as the automatic update process is preferred for a smoother and more reliable experience.&#x20;

The manual method requires more steps, including downloading the theme and uploading it via the WordPress admin panel or FTP, which can increase the risk of errors and complicate the update process.

#### Manual Update via WordPress

1. Go to [Kalium Account](https://kaliumtheme.com/account) page and login
2. Go to **Downloads** tab and click **Download** button
3. Go to **Appearance** -> **Themes**
4. Click **Add New Theme** button in the upper part of the page
5. Then click **Upload Theme** button and the upload form will be shown
6. Select or drag the downloaded archive file **kalium.\[version].zip**
7. Replace current version of the theme by clicking **Replace active with uploaded**
8. Theme is updated!

#### Manual Update via FTP

1. Go to [Kalium Account](https://kaliumtheme.com/account) page and login
2. Go to **Downloads** tab and click **Download** button
3. Delete the existing `kalium` folder inside `~/wp-content/themes`
4. Extract the zip file and upload it to your WordPress theme directory [via FTP](installing-theme-via-ftp.md)
5. Theme is updated!

### Important Notes & Best Practices

#### Back up your site

Whenever you update the theme, make sure you have an up-to-date backup of your website and database, in case of errors or unwanted results.

Kalium doesn't keep copies of earlier theme versions on your server. If an update causes a problem, go to **Kalium** -> **Settings** -> **Version Control** to reinstall any released version of Kalium. It replaces the theme files only: your settings, content and uploads aren't touched. Downloading a version needs an active license, as theme updates do. See [Version Control](../theme-settings/version-control.md).

#### Clear the caches

It is always recommended to clear your browser cache, any caching plugins, and server cache after updating. Old cached files can cause visual issues or other problems following an update. Clearing your cache ensures that these issues are avoided and that your site reflects the latest changes.
