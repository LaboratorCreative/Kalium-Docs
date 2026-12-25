---
description: What needs a Kalium license, how many sites one covers, and how to buy, move, renew or change it.
---

# License

Your license brings updates, starter sites, the bundled plugins and support. Kalium itself keeps working without one, and a site you've built stays up after a license expires.

### What needs a license

| | No license | Expired license | Active license |
| --- | --- | --- | --- |
| Customizing the site | Yes | Yes | Yes |
| The Kalium dashboard | No | Yes | Yes |
| The database upgrade after an update | No | Yes | Yes |
| Theme updates | No | No | Yes |
| Installing and updating bundled plugins | No | No | Yes |
| Installing starter sites | No | No | Yes |
| Installing Premium Fonts | No | No | Yes |
| The AI Assistant | No | No | Yes |
| Version Control | No | No | Yes |
| Support | No | No | Yes |

White Label needs the Agency plan.

**Kalium** -> **Dashboard** shows your license on the **Theme License** card: **Plan**, **Subscription Term** (**Annual** or **Lifetime**), **Subscription Expiration**, **License Key**, **Owner** and **Email**.

{% hint style="warning" %}
Screenshot needed: Kalium -> Dashboard on a site with an active license. Show: the "Theme License" card with its six rows, the license key blurred; crop out the other cards. Caption: "Kalium -> Dashboard".
{% endhint %}

### Buy a license

Kalium is sold on [kaliumtheme.com/pricing](https://kaliumtheme.com/pricing) only. Plans differ in the number of sites they cover, and each comes as an **Annual** subscription or a one-time **Lifetime** payment. [Freemius](https://freemius.com) handles the checkout.

After you pay, your license key arrives by email, and an account is created for you with that email address.

### Your account

Log in at [kaliumtheme.com/account](https://kaliumtheme.com/account) to download Kalium, copy your license key, see renewal dates, change billing details and change plan.

<figure><img src="../../.gitbook/assets/Account Dashboard.jpg" alt=""><figcaption><p>Users dashboard for managing licenses, downloading theme files and updating profile and billing details</p></figcaption></figure>

### How many sites a license covers

Each plan covers a number of live sites. Local and staging copies don't count, so you can test on a copy without using up an activation.

<details>

<summary>Addresses that count as local or staging</summary>

* `localhost` and `127.0.0.1`, with any port
* Addresses that start with `local.`, `dev.`, `test.`, `stage.` or `staging` (so `staging.`, `staging2.` and the like)
* Addresses that end with `.dev`, `.test`, `.local`, `.staging`, `.example` or `.invalid`
* `*.dev.cc` (DesktopServer)
* `*.myftpupload.com` (GoDaddy)
* `*.cloudwaysapps.com` (Cloudways)
* `*.wpengine.com` and `*.wpenginepowered.com` (WP Engine)
* `dev-*` and `test-*` on `pantheonsite.io` (Pantheon)
* `staging-*`, `stg-*` and `env-*` on `kinsta.com` and `kinsta.cloud` (Kinsta)
* `*.mystagingwebsite.com` (Pressable)
* `*.tempurl.host` and `*.wpmudev.host` (WPMU DEV)
* `*.websitepro-staging.com` and `*.websitepro.hosting` (Vendasta)
* `*.instawp.co`, `*.instawp.link` and `*.instawp.xyz` (InstaWP)
* `*-dev.10web.site` and `*-dev.10web.cloud` (10Web)
* `*.wpsandbox.pro` (WPSandbox)
* `*.ngrok.io` (tunneling)

</details>

### Move a license to another site

1. On the old site, go to **Kalium** -> **Account**.
2. Click **Deactivate License**.
3. On the new site, activate the key as in [Install and Activate Kalium](../installation/README.md).

{% hint style="warning" %}
Screenshot needed: Kalium -> Account on a site with an active license. Show: the account screen with the "Deactivate License" link; blur the license key and the email address. Caption: "Kalium -> Account".
{% endhint %}

[WP-CLI](../../wp-cli-api/README.md) has commands to activate and deactivate a license. If a key is refused or an activation is stuck, see [License and Activation Problems](../../troubleshooting/license-and-activation.md).

### Renew an expired license

With an expired license, the **Kalium** menu gains **Renew License →** and the **Theme License** card a **Renew →** button. Both open the checkout. Your site keeps running in the meantime with the version it has.

### Change plan

You can move to a larger or smaller plan from your account. Freemius gives credit for what you've already paid:

* On a subscription, you get credit for the unused part of the current period, and the billing date restarts on the day you change.
* On a Lifetime license, you get credit for what you paid if you change within 30 days of the purchase. After that, the new plan costs its full price.
* A percentage coupon applies after the credit.
