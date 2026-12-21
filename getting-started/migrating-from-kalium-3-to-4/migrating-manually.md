---
description: The hands-on route, for when you want control over each step.
---

# Migrating Manually

The manual migration covers the same steps as the automatic one, done by hand: you transfer your license, install the latest Kalium yourself, and run the database upgrades.

## 1. Transfer License

With Kalium 4, we moved to a new licensing platform, Freemius. To receive updates, you need to transfer your existing ThemeForest license to Freemius.

{% stepper %}
{% step %}
### Go to the Transfer License page.

{% embed url="https://kaliumtheme.com/transfer-license/" %}
{% endstep %}

{% step %}
### Enter your email address

Enter the email address you want to use for your account. If you already have a Freemius account, please use the same email address. If you don’t have an account yet, this process will create one for you.
{% endstep %}

{% step %}
### Enter your theme Purchase Code

You will need to use your Kalium 3 purchase code from ThemeForest, this can be obtained from ThemeForest by going to the top right area <mark style="color:blue;">Profile -> Downloads</mark>, in the Downloads page locate Kalium and choose any of the <mark style="color:blue;">License Certificate & Purchase Code</mark>. A file will be downloaded, where you can copy the purchase code.

<div><figure><img src="../../.gitbook/assets/transfer-purchase-code.jpg" alt="" width="375"><figcaption><p>How to get the Purchase Code</p></figcaption></figure> <figure><img src="../../.gitbook/assets/transfer-purchase-code-2.jpg" alt="" width="375"><figcaption><p>Purchase code can be found here</p></figcaption></figure></div>
{% endstep %}

{% step %}
### Click "Transfer License"

Once you click the "**Transfer License**" button, an account will be created for you automatically. You will receive an email with important information, with the login link, where you can download the latest Kalium.&#x20;

You’ll also be able to set up your password for this account later on.
{% endstep %}
{% endstepper %}

## 2. Install the latest Kalium

{% embed url="https://www.youtube.com/watch?v=RbeiFrC1jp0" %}

After transferring your license, upload the latest version of Kalium:

1. [Upload the latest Kalium](../installation/installing-theme-via-wordpress.md) version to the staging environment.
2. [Activate the license](../installation/license-activation.md) in the staging environment.

## 3. Database Upgrade

Kalium detects that the site ran an earlier version of the theme and shows a **Database Upgrade Required** notice with a **Run Upgrade** button.

{% hint style="warning" %}
Screenshot needed: the Kalium 5 **Database Upgrade Required** notice for the Kalium 4 upgrade, with its **Run Upgrade** and **Review Upgrade Instructions** buttons.
{% endhint %}

The notice appears only once the theme license is activated. This prevents accidental upgrades, as you will need to access the Kalium dashboard after the upgrade, which requires an active license.

1. Click **Run Upgrade**.
2. Wait until the button reads **Upgrade completed!**

{% hint style="warning" %}
After clicking **Run Upgrade** button, the process will begin, and you should not interrupt it under any circumstances!
{% endhint %}

{% hint style="warning" %}
Screenshot needed: the same notice while the upgrade runs (**Upgrade in process...**) and once it reads **Upgrade completed!**
{% endhint %}

If a step doesn't finish, the notice lists it and keeps its button, so you can run the upgrade again to retry it.

**On Kalium 5, a second notice follows.** Once the Kalium 4 upgrade completes, a **Database Upgrade Required** notice for Kalium 5 appears. It converts your settings to Kalium 5. Read what it converts before you run it:

{% content-ref url="../migrating-from-kalium-4-to-5/README.md" %}
[README.md](../migrating-from-kalium-4-to-5/README.md)
{% endcontent-ref %}

After the upgrades, make sure your site appears as expected and adjust anything that needs it.

You can also confirm that each upgrade was applied under **Tools** -> **Site Health** -> **Info** -> **Kalium Theme** -> **Database upgrades**. Each upgrade shows the date it was applied, or how many of its steps succeeded.

<figure><img src="../../.gitbook/assets/migrating-manually-database-upgrades.png" alt="The Kalium Theme section of Site Health Info, open on the Database upgrades row, listing each upgrade with the date it was applied"><figcaption><p>Tools -> Site Health -> Info -> Kalium Theme</p></figcaption></figure>

Once everything is complete and you have confirmed that your staging site is functioning correctly, you can proceed to migrate the updates from staging to your live site. Follow the same steps you used for the staging environment.​
