---
description: The guided route, handling the license transfer and update for you.
---

# Migrating Automatically

The automatic migration transfers your Kalium 3 license and updates the theme from your WordPress dashboard. This page walks through each step, then the database upgrades that follow.

With Kalium 4, we moved to a new licensing platform, Freemius. To receive updates, you need to transfer your existing ThemeForest license to Freemius.

{% hint style="warning" %}
TODO(verify): which Kalium version the automatic transfer installs today (Kalium 4 or Kalium 5). The steps below name the screens of the Kalium 3 theme you're upgrading from.
{% endhint %}

{% embed url="https://www.youtube.com/watch?v=iN4sqbo59T0" %}

{% stepper %}
{% step %}
### Go to WordPress Dashboard

Start by logging into the WordPress dashboard on the site where you have Kalium installed. This is where you will initiate the license transfer and upgrade process.
{% endstep %}

{% step %}
### Navigate to Laborator -> Kalium 4

In the WordPress dashboard, look for the Laborator section in the left-hand menu. Click on the **Kalium 4** button to proceed to the license transfer section. Once you’re on the Kalium 4 page, scroll down to find the “**Transfer Your License & Upgrade to Kalium 4**” section. This area will guide you through the steps needed to migrate your license and update your theme.
{% endstep %}

{% step %}
### Enter your theme Purchase Code

You will need to use your Kalium 3 purchase code from ThemeForest, this can be obtained from ThemeForest by going to the top right area <mark style="color:blue;">Profile -> Downloads</mark>, in the Downloads page locate Kalium and choose any of the <mark style="color:blue;">License Certificate & Purchase Code</mark>. A file will be downloaded, where you can copy the purchase code.

<div><figure><img src="../../.gitbook/assets/transfer-purchase-code.jpg" alt="" width="375"><figcaption><p>How to get the Purchase Code</p></figcaption></figure> <figure><img src="../../.gitbook/assets/transfer-purchase-code-2.jpg" alt="" width="375"><figcaption><p>Purchase code can be found here</p></figcaption></figure></div>
{% endstep %}

{% step %}
### Transfer License and Upgrade

Go back to your WordPress dashboard. Under the “**Transfer Your License**” section, enter the email address you want to use for your Freemius account. Paste the Item **Purchase Code** you copied into the appropriate field.&#x20;

After entering your email and purchase code, a pop-up will appear asking if you have reviewed the migration steps. Confirm your understanding and click “**Upgrade Now**” to start the license transfer process.

The license transfer and theme upgrade will now proceed in the background. This process may take a few moments. Once the transfer is complete and your theme is updated, you will be automatically redirected to the new Kalium dashboard.
{% endstep %}

{% step %}
### Run the Database Upgrade

Upon being redirected to the new dashboard, you will see a **Database Upgrade Required** notice. Kalium detects that the site ran an earlier version of the theme, and the notice offers a **Run Upgrade** button. Run it to convert your settings:

1. Click **Run Upgrade**.
2. Wait until the button reads **Upgrade completed!**

{% hint style="warning" %}
After clicking **Run Upgrade** button, the process will begin, and you should not interrupt it under any circumstances!
{% endhint %}

{% hint style="warning" %}
Screenshot needed: the Kalium 5 **Database Upgrade Required** notice for the Kalium 4 upgrade, with its **Run Upgrade** and **Review Upgrade Instructions** buttons, and the same notice once it reads **Upgrade completed!**
{% endhint %}

If a step doesn't finish, the notice lists it and keeps its button, so you can run the upgrade again to retry it.
{% endstep %}
{% endstepper %}

**On Kalium 5, a second notice follows.** Once the Kalium 4 upgrade completes, a **Database Upgrade Required** notice for Kalium 5 appears. Read what it converts before you run it:

{% content-ref url="../migrating-from-kalium-4-to-5/README.md" %}
[README.md](../migrating-from-kalium-4-to-5/README.md)
{% endcontent-ref %}

After the upgrades, make sure your site appears as expected and adjust anything that needs it.

You can also confirm that each upgrade was applied under **Tools** -> **Site Health** -> **Info** -> **Kalium Theme** -> **Database upgrades**. Each upgrade shows the date it was applied, or how many of its steps succeeded.

<figure><img src="../../.gitbook/assets/migrating-automatically-database-upgrades.png" alt="The Kalium Theme section of Site Health Info, open on the Database upgrades row, listing each upgrade with the date it was applied"><figcaption><p>Tools -> Site Health -> Info -> Kalium Theme</p></figcaption></figure>

Once everything is complete and you have confirmed that your staging site is functioning correctly, you can proceed to migrate the updates from staging to your live site. Follow the same steps you used for the staging environment.​
