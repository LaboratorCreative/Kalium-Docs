---
description: When a child theme is the right tool, how to install Kalium's, and how to bring your settings across.
---

# Child Theme

A child theme holds your own template files and code beside Kalium, so a Kalium update doesn't overwrite them. Most sites don't need one: CSS and PHP you add yourself belong in a snippet, which survives updates too. [Adding Custom Code](../../other/custom-code.md) helps you choose.

Use a child theme when you change one of Kalium's template files, or when you have enough code to want it in files and version control.

### Install the child theme

Kalium has to be installed first. The child theme doesn't work without it. See [Install and Activate Kalium](README.md).

{% stepper %}
{% step %}
#### Download the child theme

Download [**kalium-child.zip**](https://api.kaliumtheme.com/downloads/kalium-child.zip) to your computer. Keep it zipped.
{% endstep %}

{% step %}
#### Open Themes

Go to **Appearance** -> **Themes**.

<figure><img src="../../.gitbook/assets/install-step-1.jpg" alt="The WordPress admin menu with Appearance -> Themes"><figcaption><p>Appearance -> Themes</p></figcaption></figure>
{% endstep %}

{% step %}
#### Upload the zip

1. Click **Add Theme** at the top of the page. Older WordPress versions name it **Add New Theme**.

<figure><img src="../../.gitbook/assets/child-theme-1.jpg" alt="The Themes screen with the Add New Theme button"><figcaption><p>Add New Theme</p></figcaption></figure>

2. Click **Upload Theme**.

<figure><img src="../../.gitbook/assets/install-step-3.jpg" alt="The Add Themes screen with the Upload Theme button"><figcaption><p>Upload Theme</p></figcaption></figure>

3. Click **Choose File** and select **kalium-child.zip**.
4. Click **Install Now**.
{% endstep %}

{% step %}
#### Activate it

When the installation completes, click **Activate**.

<figure><img src="../../.gitbook/assets/child-theme-2.jpg" alt="The installed child theme with the Activate link"><figcaption><p>Activate the child theme</p></figcaption></figure>
{% endstep %}
{% endstepper %}

**Appearance** -> **Themes** now lists both themes: the Kalium child theme as active, and Kalium as inactive. Keep Kalium installed and up to date.

<figure><img src="../../.gitbook/assets/child-theme-3.jpg" alt="Appearance -> Themes with the Kalium child theme active and Kalium inactive"><figcaption><p>The child theme active, Kalium installed</p></figcaption></figure>

### Bring your settings across

WordPress keeps Customizer settings per theme, so a site you built on Kalium looks reset when you first activate the child theme. Copy the settings over in one of two ways.

{% tabs %}
{% tab title="Transfer Options" %}
The quickest way, on the same site.

1. Activate the child theme.
2. Go to **Appearance** -> **Customize** -> **Manage Options**.
3. Under **Transfer Options**, click **Copy from Parent Theme**.
4. Confirm the prompt.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> Manage Options with the Kalium child theme active, scrolled to Transfer Options. Show: the "Transfer Options" heading and its "Copy from Parent Theme" button, with the options above and below it for context. Caption: "Appearance -> Customize -> Manage Options".
{% endhint %}
{% endtab %}

{% tab title="Export and import" %}
The same result through a file, which also works between two sites.

1. With Kalium still active, go to **Appearance** -> **Customize** -> **Manage Options** and click **Export Theme Options**. A file named after your site, ending in `-export.json`, downloads.
2. Activate the child theme.
3. Go to **Appearance** -> **Customize** -> **Manage Options** again.
4. Under **Import Options**, select the file and click **Import Theme Options**.
{% endtab %}
{% endtabs %}

[Manage Options](../manage-options.md) covers what an export holds and what an import replaces.

### Template files that no longer load

Kalium 5 lays out the header, the blog, the search page and the store with the builder, so a child theme's copy of those template files is ignored. [What Changes in Kalium 5](../migrating-from-kalium-4-to-5/what-changes.md) lists the files. If your child theme misbehaves after an update, see [Child Theme Problems](../../troubleshooting/child-theme-problems.md).
