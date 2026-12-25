---
description: >-
  Take a Kalium 3 site to Kalium 5: transfer your ThemeForest license, install
  the new theme and run the database upgrades.
---

# Upgrading from Kalium 3

A Kalium 3 site reaches Kalium 5 in one sitting, with two extra things to do on the way. With Kalium 4 we moved from ThemeForest to our own platform, so your license has to be transferred ([why we moved](https://kaliumtheme.com/platform-change)). And your settings are converted twice: once to Kalium 4's format, then to Kalium 5's.

### 1. Create a staging site

Do the whole upgrade on a copy of your site first, and back up the live site before you repeat it there. [Migrating from Kalium 4 to 5](../migrating-from-kalium-4-to-5/README.md) shows three ways to make the copy.

### 2. Transfer your license and install Kalium

Both ways below need your Kalium 3 purchase code. On ThemeForest, open your profile menu at the top right, go to **Downloads**, find Kalium and choose **License Certificate & Purchase Code**. The file that downloads holds the code.

<div><figure><img src="../../.gitbook/assets/transfer-purchase-code.jpg" alt="" width="375"><figcaption><p>How to get the Purchase Code</p></figcaption></figure> <figure><img src="../../.gitbook/assets/transfer-purchase-code-2.jpg" alt="" width="375"><figcaption><p>Purchase code can be found here</p></figcaption></figure></div>

{% tabs %}
{% tab title="From your dashboard" %}
{% embed url="https://www.youtube.com/watch?v=iN4sqbo59T0" %}

Kalium 3 transfers the license and installs the new theme for you.

1. In the WordPress admin, go to **Laborator** -> **Kalium 4**.
2. Scroll to **Transfer Your License & Upgrade to Kalium 4**.
3. Enter the email address you want for your account, and paste the purchase code.
4. Confirm that you've read the migration steps, and click **Upgrade Now**.

The transfer and the update run in the background, then the new Kalium dashboard opens. The button installs the newest released version of Kalium, even though the screen names Kalium 4.
{% endtab %}

{% tab title="By hand" %}
1. Go to [kaliumtheme.com/transfer-license](https://kaliumtheme.com/transfer-license/).
2. Enter the email address you want for your account. If you already have a Freemius account, use its address.
3. Paste the purchase code and click **Transfer License**. An account is created for you, and an email arrives with a login link.
4. Download Kalium from your account, install it over Kalium 3 and activate the license. [Install and Activate Kalium](../installation/README.md) has the steps.
{% endtab %}
{% endtabs %}

### 3. Database Upgrade

Once the license is active, the admin shows a **Database Upgrade Required** notice. On a site coming from Kalium 3 it holds five upgrades and shows which one it's on, starting at **1 / 5**:

1. The Kalium 4 upgrade converts your Kalium 3 settings. Click **Run Upgrade** and wait until the button reads **Upgrade completed!**
2. Three upgrades from later Kalium 4 versions follow. They start by themselves, one after the other.
3. The Kalium 5 upgrade comes last and waits for its own **Run Upgrade**. Read [Migrating from Kalium 4 to 5](../migrating-from-kalium-4-to-5/README.md) before you click it: that page says what it converts, what to check afterward and how to go back.

{% hint style="warning" %}
Screenshot needed: a Kalium 3 site right after Kalium 5 is installed and its license activated. Show: the "Database Upgrade Required" notice for the first upgrade, with the "1 / 5" counter, "Run Upgrade" and "Review Upgrade Instructions"; crop out the rest of the admin. Caption: "The first of five upgrades on a site coming from Kalium 3".
{% endhint %}

Keep the page open while an upgrade runs. If a step doesn't finish, the notice lists it and keeps its button. Click **Run Upgrade** again: steps that succeeded aren't repeated.

A premium font your Kalium 3 site listed but never installed is downloaded during the Kalium 5 upgrade. If that download fails, install the font later from **Kalium** -> **Typography**.

To confirm the result, go to **Tools** -> **Site Health** -> **Info** -> **Kalium Theme** and read **Database upgrades**. Each upgrade shows the date it was applied, or how many of its steps succeeded.

<figure><img src="../../.gitbook/assets/migrating-automatically-database-upgrades.png" alt="The Kalium Theme section of Site Health Info, open on the Database upgrades row, listing each upgrade with the date it was applied"><figcaption><p>Tools -> Site Health -> Info -> Kalium Theme</p></figcaption></figure>

When the copy looks right, repeat the same steps on your live site. [What Changes in Kalium 5](../migrating-from-kalium-4-to-5/what-changes.md) tells you where your options are now.
