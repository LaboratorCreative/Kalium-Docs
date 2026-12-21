---
description: When you need a child theme, and how to set one up.
---

# Child Theme

A child theme lets you add your own code and changes without editing Kalium's files. Your changes survive every Kalium update, and you still get Kalium's new features.

### What is a Child Theme?

A child theme builds on another theme, the parent. Here, Kalium is the parent. You make your changes in the child theme instead of in Kalium's files, so an update to Kalium doesn't overwrite them.

### Benefits of Using a Child Theme

* **Updates keep your work.** Your changes live in the child theme, so updating Kalium brings new features and security fixes without losing them.
* **Your changes stay in one place**, apart from Kalium's own code.
* **Troubleshooting is easier.** Switch back to the Kalium parent theme to see whether a problem comes from your changes.

### How to Install the Kalium Child Theme

{% hint style="warning" %}
**Install Kalium first.** The child theme doesn't work without the Kalium parent theme. Install it as described in [Installing theme via WordPress](installing-theme-via-wordpress.md) before you add the child theme.
{% endhint %}

{% stepper %}
{% step %}
### Download the child theme

Download [**kalium-child.zip**](https://api.kaliumtheme.com/downloads/kalium-child.zip) to your computer. Keep it zipped.
{% endstep %}

{% step %}
### Open Themes

Log in to your WordPress dashboard and go to **Appearance** -> **Themes**.

<figure><img src="../../.gitbook/assets/install-step-1.jpg" alt="The WordPress admin menu with Appearance -> Themes"><figcaption><p>Appearance -> Themes</p></figcaption></figure>
{% endstep %}

{% step %}
### Upload the zip

1. Click **Add New Theme** at the top of the page.

<figure><img src="../../.gitbook/assets/child-theme-1.jpg" alt="The Themes screen with the Add New Theme button"><figcaption><p>Add New Theme</p></figcaption></figure>

2. Click **Upload Theme** in the same place.

<figure><img src="../../.gitbook/assets/install-step-3.jpg" alt="The Add Themes screen with the Upload Theme button"><figcaption><p>Upload Theme</p></figcaption></figure>

3. Click **Choose File** and select **kalium-child.zip**.
4. Click **Install Now**.
{% endstep %}

{% step %}
### Activate it

When the installation completes, click **Activate**.

<figure><img src="../../.gitbook/assets/child-theme-2.jpg" alt="The installed child theme with the Activate link"><figcaption><p>Activate the child theme</p></figcaption></figure>
{% endstep %}
{% endstepper %}

**Appearance** -> **Themes** now lists both themes: the Kalium child theme as active, and the Kalium parent theme as inactive. That is the setup you want. Keep the parent installed and up to date.

<figure><img src="../../.gitbook/assets/child-theme-3.jpg" alt="Appearance -> Themes with the Kalium child theme active and Kalium inactive"><figcaption><p>The child theme active, Kalium installed</p></figcaption></figure>

### Migrating from Parent Theme to Child Theme

If you built your site on the Kalium parent theme, bring your settings to the child theme so you don't start from scratch. Pick one way:

{% tabs %}
{% tab title="Transfer Options" %}
The quickest way, on the same site.

1. Go to **Appearance** -> **Themes** and activate the Kalium child theme. If it isn't installed yet, follow [How to Install the Kalium Child Theme](child-theme.md#how-to-install-the-kalium-child-theme).
2. Go to **Appearance** -> **Customize** -> **Manage Options**.
3. Under **Transfer Options**, click **Copy from Parent Theme**.
4. Confirm the prompt.
{% endtab %}

{% tab title="Export and import" %}
The same result through a file. Use this when you also move to another site.

1. Before you activate the child theme, go to **Appearance** -> **Customize** -> **Manage Options** and click **Export Theme Options**. A **yoursite-export.json** file downloads to your computer.
2. Go to **Appearance** -> **Themes** and activate the Kalium child theme. If it isn't installed yet, follow [How to Install the Kalium Child Theme](child-theme.md#how-to-install-the-kalium-child-theme).
3. Go to **Appearance** -> **Customize** -> **Manage Options** again.
4. Under **Import Options**, select **yoursite-export.json** and click **Import Theme Options**.
{% endtab %}
{% endtabs %}

The child theme now has your settings and customizations.

{% content-ref url="../../troubleshooting/manage-options-in-customizer.md" %}
[manage-options-in-customizer.md](../../troubleshooting/manage-options-in-customizer.md)
{% endcontent-ref %}

{% content-ref url="../../troubleshooting/child-theme-problems.md" %}
[child-theme-problems.md](../../troubleshooting/child-theme-problems.md)
{% endcontent-ref %}
