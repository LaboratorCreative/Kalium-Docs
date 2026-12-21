---
description: When you need a child theme, and how to set one up.
---

# Child Theme

A child theme lets you add extra code or make your own modifications without editing the Kalium theme files. Your customizations stay unchanged when you update the main theme, and you still get Kalium’s latest features.

### What is a Child Theme?

A child theme is a theme that builds on the features and style of another theme, known as the parent theme. Here, Kalium is the parent. You make your changes in the child theme instead of in Kalium’s files, so they aren't lost when Kalium is updated.

### Benefits of Using a Child Theme

1. Changes made in a child theme are kept separate from the Kalium parent theme, so they are preserved when the parent theme is updated.
2. Updating the parent theme stays straightforward, since your changes are stored in the child theme. You get the latest features and security updates without losing your custom work.
3. Your customizations stay organized in one place, apart from the parent theme’s code.
4. If issues arise, you can switch back to the default settings of the Kalium parent theme to troubleshoot them.

### How to Install the Kalium Child Theme

{% hint style="info" %}
**Note:** The child theme will not work if the [Kalium parent theme](installing-theme-via-wordpress.md) is not installed first. Make sure that you have the Kalium parent theme installed and activated before setting up and using the child theme.
{% endhint %}

To install the Kalium child theme:

1. [**Download Kalium Child Theme**](https://api.kaliumtheme.com/downloads/kalium-child.zip) :arrow\_down:&#x20;
2. Log in to your **WordPress dashboard**.
3.  Go to **Appearance** -> **Themes**\
    &#x20;

    <figure><img src="../../.gitbook/assets/install-step-1.jpg" alt=""><figcaption></figcaption></figure>
4.  Click on the **Add New Theme** button at the top of the page<br>

    <figure><img src="../../.gitbook/assets/child-theme-1.jpg" alt=""><figcaption></figcaption></figure>
5.  Click the **Upload Theme** button in the same place<br>

    <figure><img src="../../.gitbook/assets/install-step-3.jpg" alt=""><figcaption></figcaption></figure>
6. Click **Choose File**, then select the **kalium-child.zip** file you just downloaded.&#x20;
7. Click **Install Now**.
8.  When the installation completes, click **Activate** to enable the Kalium child theme on your site<br>

    <figure><img src="../../.gitbook/assets/child-theme-2.jpg" alt=""><figcaption></figcaption></figure>


Once you have installed and activated the Kalium child theme, your WordPress dashboard's **Appearance** -> **Themes** section should display both the Kalium parent theme and the Kalium child theme. The Kalium child theme should be listed as the active theme, with the Kalium parent theme shown as an inactive theme. This setup confirms that the child theme is properly installed and ready for customization.

<figure><img src="../../.gitbook/assets/child-theme-3.jpg" alt=""><figcaption></figcaption></figure>

### Migrating from Parent Theme to Child Theme

If you have already built your site with the Kalium parent theme, you can switch to the child theme without losing your customizations.

These steps carry your theme options over to the child theme, so you don't start from scratch:

{% hint style="info" %}
**There is a one-step shortcut.** After activating the child theme, **Appearance** -> **Customize** -> **Manage Options** offers **Transfer Options**, which brings the parent theme's options across directly. The export and import route below does the same thing and is worth knowing if you are also moving to another site.
{% endhint %}

{% stepper %}
{% step %}
### Export Parent Theme Options

* Before activating the child theme, go to **Appearance** -> **Customize** -> **Manage Options**.
* Export the options of the parent theme by clicking the **Export Theme Options** button.
* A **yoursite-export.json** file should automatically start downloading to your computer.
{% endstep %}

{% step %}
### Activate the Child Theme

* Go to **Appearance** -> **Themes** and activate the **Kalium - Child Theme**. If you have not installed it yet, follow the [guide above](child-theme.md#how-to-install-the-kalium-child-theme).
{% endstep %}

{% step %}
### Import Your Theme Options to Child Theme

* After activating the child theme, go to **Appearance** -> **Customize** -> **Manage Options**.
* In the Import Options section select the **yoursite-export.json** file you just downloaded and click the **Import Theme Options** button.
{% endstep %}
{% endstepper %}

Your theme options are now inherited by the child theme, with all your customizations.
