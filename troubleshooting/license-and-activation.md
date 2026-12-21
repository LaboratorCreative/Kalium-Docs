---
description: >-
  Moving to a new domain, slots in use, activation failures, and what stops
  working without an active license.
---

# License and Activation Problems

This page covers activating and moving your license, slots in use, and what stops working when the license isn't active.

An active license is needed for **theme updates**, **bundled plugin downloads**, **starter sites** and **Version Control**. Your license details are on the **Theme License** card on **Kalium** -> **Home**.

***

### The Kalium menu has no sub-items

The sub-menu appears only once the theme is registered.

Click **Kalium** in the admin menu. With nothing to expand, it opens the activation screen. Enter your license key there.

{% content-ref url="../getting-started/installation/license-activation.md" %}
[license-activation.md](../getting-started/installation/license-activation.md)
{% endcontent-ref %}

***

### Moving a license to a different domain

Common when going from staging to production.

1. **On the old site:** go to **Kalium** -> **Account** and click **Deactivate License**.
2. **On the new site:** go to **Kalium** -> **Home** and activate with the same key.

From WP-CLI, `wp kalium license deactivate` does the first step. See [License Management](../wp-cli-api/license-management.md).

**If the old site is already gone** and you can't deactivate it, the slot stays occupied. Contact support with both domains and they can release it.

{% content-ref url="../getting-started/license/activation-scope.md" %}
[activation-scope.md](../getting-started/license/activation-scope.md)
{% endcontent-ref %}

***

### All my license slots are in use

Each license covers a fixed number of live sites. A staging or development copy on a recognized address, such as a `.local` or `.test` domain or a `staging.` subdomain, doesn't count. Activation Scope lists them.

1. Review your activations in your account.
2. Deactivate any site you no longer use.
3. If a site no longer exists and can't be deactivated, contact support to release the slot.

{% content-ref url="../getting-started/license/managing-licenses.md" %}
[managing-licenses.md](../getting-started/license/managing-licenses.md)
{% endcontent-ref %}

***

### Activation fails on a staging site

Some hosts serve staging on an address that isn't on the recognized list in Activation Scope, so it counts as a live site.

Contact support with the staging domain and ask for it to be associated with your account.

***

### I never received my license key

**Check first:** the confirmation goes to the email address used at purchase, which isn't always the one you expect. Check your spam folder too.

If it's still missing, contact support with the purchase date and payment reference. A typo in the registered address is a frequent cause, and support can correct it and resend.

***

### Too many redirects after updating

This is a conflict between the licensing system Kalium uses and another product using the same system.

1. Connect to the site by FTP.
2. Rename `wp-content/plugins` to `plugins-off` to disable everything.
3. Load the site. It should return.
4. Rename the folder back and reactivate plugins one at a time to find the other licensed product, then update it.

***

### Version Control can't install a version

**Kalium** -> **Settings** -> **Version Control** reinstalls any released version of Kalium. It downloads that version from Kalium's server, so it depends on your license and your theme folder. When something is missing, the list and the **Revert** button are disabled, and a message under them says why.

<details>

<summary>The license is expired</summary>

The list still shows, but the download is refused when you confirm, and the progress screen shows the reason the server gave. Theme updates follow the same rule. Renew the license, then try again.

</details>

<details>

<summary>No license is activated</summary>

The message reads "Activate the theme license to revert to another version." Activate your license on **Kalium** -> **Home**.

</details>

<details>

<summary>The theme folder isn't named <code>kalium</code></summary>

Every release unpacks to a folder called `kalium`. If yours is named otherwise, for example `kalium-1` after a second upload, rename it to `kalium` by FTP. A child theme's `Template:` line must name the new folder too. See [Child Theme Problems](child-theme-problems.md).

</details>

<details>

<summary>The theme folder contains a <code>.git</code> folder</summary>

Installing a version would delete the folder along with its repository, so Version Control stays disabled. Switch versions with Git instead.

</details>

<details>

<summary>Your user can't update themes</summary>

Only users who can update themes, administrators by default, can install a version.

</details>

{% hint style="info" %}
Kalium doesn't save a copy of the theme before each update. To keep a copy of your whole site before an update, use a backup plugin or your host's backup tool.
{% endhint %}

{% content-ref url="../getting-started/theme-settings/version-control.md" %}
[version-control.md](../getting-started/theme-settings/version-control.md)
{% endcontent-ref %}

***

### Things that stop working without an active license

If several unrelated things have stopped at once, check the **Theme License** card on **Kalium** -> **Home** before investigating each one:

* **Theme updates** don't arrive.
* **Bundled plugins** can't install or update: "Update package not available".
* **Starter sites** don't install. TODO(verify): whether an expired license, as opposed to none, stops a starter site install.
* **Version Control** can't download a version.

**White Label** appears only when your plan includes it, whatever the license's state. See [White Label](../getting-started/theme-settings/white-label.md).

{% content-ref url="../getting-started/license/" %}
[license](../getting-started/license/)
{% endcontent-ref %}
