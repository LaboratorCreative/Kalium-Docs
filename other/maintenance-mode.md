---
description: >-
  Show visitors a holding page while you work on the site, and keep working
  behind it as an administrator.
---

# Maintenance Mode

**Maintenance Mode** replaces every page of your site with a holding page. Administrators keep seeing the site as it is, so you can go on working behind it.

### Turn it on

1. Go to **Appearance** -> **Customize** -> **General**.
2. Turn on **Maintenance Mode**.
3. Click the arrow beside the switch to open its settings.
4. Click **Publish**.

<figure><img src="../.gitbook/assets/maintenance-mode-switch.png" alt="The General panel with the Maintenance Mode switch turned on, pointed out by a note"><figcaption><p>Appearance -> Customize -> General</p></figcaption></figure>

### See the page yourself

Logged in as an administrator, you never get the holding page on the site, so it can look as if the switch did nothing. Everyone else gets it, other logged-in users included. To check it:

* In the Customizer, open **Maintenance Mode** and click **Show Page in Preview**, the eye in the section's title bar. Click it again to go back to the page you were on.
* Or open your site in a private browser window, where you're logged out.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> General -> Maintenance Mode with Logo, Countdown Timer and Social Networks on, after clicking Show Page in Preview. Show: the section's title bar with the eye button, and the holding page in the preview with its logo, title, description, countdown and social icons. Caption: "Maintenance Mode, with the page shown in the preview".
{% endhint %}

### What the page shows

The **General** tab sets the content:

* **Title**: the page's heading, also used as the browser tab's title. *We'll be back soon!* by default.
* **Description**: the text under the title.
* **Logo**: shows a logo. Turn it on to pick a **Custom Logo Image**, or leave that empty to use your site's logo from [Brand and Logo](../general/brand-and-logo.md). **Max. Width** is 150px by default.
* **Countdown Timer**: counts down to the **Date** and **Time** you set.
* **Social Networks**: shows your Global [Social Icons](social-icons.md), as circles.

The **Style** tab sets the look: **Text Color**, **Background Color**, and a **Background Image** with its **Background Fill** (**Cover** or **Contain**) and a **Color Overlay**.

<figure><img src="../.gitbook/assets/Maintenance Mode Options.jpg" alt=""><figcaption><p>Options for the Maintenance Mode page</p></figcaption></figure>

The holding page has no header and no footer, and WooCommerce's store notice is hidden on it.

Search engines get the holding page as an ordinary page, without the "temporarily unavailable" answer they look for during maintenance. Turn the mode off as soon as you're done.
