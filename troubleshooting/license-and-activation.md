---
description: Activate or move a license, free an activation, and find what stops working when the license isn't active.
---

# License and Activation Problems

Theme updates, bundled plugin downloads, starter sites and Version Control all need an active license. The **Theme License** card on **Kalium** -> **Dashboard** shows its state. How licenses and plans work is on the [License](../getting-started/license/README.md) page.

### The Kalium menu has no sub-items

The theme isn't activated yet, and the sub-menu appears once it is.

1. Click **Kalium** in the admin menu. It opens the activation screen.
2. Enter your license key and activate.

See [Install and Activate Kalium](../getting-started/installation/README.md).

### I need to move my license to another domain

An activation belongs to one site, so free it on the old site before you use it on the new one.

1. On the old site, go to **Kalium** -> **Account** and click **Deactivate License**. From WP-CLI, `wp kalium license deactivate` does the same. See [WP-CLI](../wp-cli-api/README.md).
2. On the new site, click **Kalium** in the admin menu and activate with the same key.

If the old site is gone, contact support with both domains so they can free the activation.

### All my activations are in use

Each license covers a set number of live sites.

1. Open your Kalium account and review the sites the license is active on.
2. Deactivate the ones you no longer use.
3. If a staging or local copy takes an activation, check its address against the ones the [License](../getting-started/license/README.md) page says don't count, and contact support with the domain if it should be on that list.

### I never received my license key

The key goes to the email address used at purchase. Check that inbox and its spam folder, then contact support with the purchase date and the payment reference.

### Several things stopped working at once

The license expired or was deactivated. Without an active license:

* Theme updates don't arrive.
* Bundled plugins can't install or update, and WordPress reports "Update package not available".
* Starter sites don't install. The install dialog shows **Active Subscription Required**.
* Version Control can't download a version.

Check the **Theme License** card, then renew or activate. A lifetime license doesn't expire.

If the card is missing, White Label's **Hide Extras** is on, and **Hide Account Page** removes **Kalium** -> **Account**. **Tools** -> **Site Health** -> **Info** -> **Kalium Theme** shows the license too. See [White Label](../getting-started/theme-settings/white-label.md).

### Version Control can't install a version

When something is missing, the version list and **Revert** are disabled, and a message under them says why.

* No license is activated: click **Kalium** in the admin menu and activate.
* The license is expired: the list shows, and the download is refused when you confirm. Renew, then try again.
* The theme folder isn't named `kalium`: rename it by FTP, for example from `kalium-1` after a second upload. A child theme's `Template:` line has to name the same folder.
* The theme folder holds a `.git` folder: Version Control stays off so it can't delete the repository. Switch versions with Git.
* Your user can't update themes: ask an administrator.

See [Version Control](../getting-started/theme-settings/version-control.md).

### A page of the Kalium menu is missing

White Label's **Hide** switches remove **Plugins**, **Starter Sites**, **Template Parts**, **Changelog** and **Account** from the menu, and **Hide Extras** removes the System Status, license and help cards from **Kalium** -> **Dashboard**. Turn the switch off in **Kalium** -> **Settings** -> **White Label**.

The **White Label** section itself shows only when your plan includes it, whatever the license's state. With **Hide White Label Settings** on it's hidden too, and still opens at `/wp-admin/admin.php?page=kalium&tab=settings&section=white-label`. See [White Label](../getting-started/theme-settings/white-label.md).
