---
description: Download Kalium, install it in WordPress or by FTP, and activate your license.
---

# Install and Activate Kalium

By the end of this page, Kalium runs on your site with its license active. You need a working WordPress site (see [Server Requirements](../server-requirements.md)) and a Kalium license (see [License](../license/README.md)).

{% embed url="https://www.youtube.com/watch?v=RbeiFrC1jp0" %}

{% stepper %}
{% step %}
### Download Kalium

1. Log in to your [Kalium account](https://kaliumtheme.com/account).
2. Open the **Downloads** tab.
3. Click **Download** next to Kalium. Your browser saves **kalium.zip**.

<figure><img src="../../.gitbook/assets/download-kalium.jpg" alt="Download Kalium from My Account page"><figcaption><p>My account page with the Downloads tab active</p></figcaption></figure>
{% endstep %}

{% step %}
### Install the theme

Upload the zip in WordPress. Use FTP only when that upload fails.

{% tabs %}
{% tab title="In WordPress" %}
1.  Go to **Appearance** -> **Themes**.

    <figure><img src="../../.gitbook/assets/install-step-1.jpg" alt=""><figcaption></figcaption></figure>
2.  Click **Add Theme** at the top of the page. Older WordPress versions name it **Add New Theme**.

    <figure><img src="../../.gitbook/assets/install-step-2.jpg" alt=""><figcaption></figcaption></figure>
3.  Click **Upload Theme**.

    <figure><img src="../../.gitbook/assets/install-step-3.jpg" alt=""><figcaption></figcaption></figure>
4. Click **Choose File** and select **kalium.zip**.
5. Click **Install Now**.
6.  Click **Activate**.

    <figure><img src="../../.gitbook/assets/install-step-4.jpg" alt=""><figcaption></figcaption></figure>
{% endtab %}

{% tab title="By FTP" %}
1. Unzip **kalium.zip** on your computer. You get a folder named `kalium`.
2. Connect to your site with an FTP client, such as [FileZilla](https://filezilla-project.org/) or [Transmit](https://panic.com/transmit/).
3. Upload the whole `kalium` folder into `wp-content/themes/`.

<figure><img src="../../.gitbook/assets/ftp-upload.jpg" alt=""><figcaption><p>The <strong>kalium</strong> directory should appear inside the <strong>~/wp-content/themes/</strong> folder</p></figcaption></figure>

4. In WordPress, go to **Appearance** -> **Themes**.
5. Find Kalium and click **Activate**.

<figure><img src="../../.gitbook/assets/activate-kalium.jpg" alt=""><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}
{% endstep %}

{% step %}
### Activate your license

Once the theme is active, WordPress shows a notice that asks for your license key, and it stays until you enter one.

{% hint style="warning" %}
Screenshot needed: a fresh WordPress site right after activating Kalium, before any license is entered. Show: the admin notice that starts with "Thanks for installing Kalium!" and the Kalium item in the admin menu; crop out the rest of the screen. Caption: "The notice a new install shows until you activate your license".
{% endhint %}

1.  In your [Kalium account](https://kaliumtheme.com/account), open **Licenses**, point at your license key and click the copy icon.

    <figure><img src="../../.gitbook/assets/license-1.jpg" alt=""><figcaption></figcaption></figure>
2. In WordPress, click **Kalium** in the admin menu. The **Activate Kalium** screen opens.
3.  Paste the key and click **Activate License**.

    <figure><img src="../../.gitbook/assets/license-2.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

The Kalium dashboard opens with a welcome message. Updates, starter sites and the bundled plugins are now available.

<figure><img src="../../.gitbook/assets/license-activation-welcome.png" alt="The Kalium Home screen after license activation, with the Welcome heading and message above the Welcome to Kalium 5 panel"><figcaption><p>The welcome message after activation</p></figcaption></figure>

If the key is refused, see [License and Activation Problems](../../troubleshooting/license-and-activation.md). You can also activate a license from the command line, as [WP-CLI](../../wp-cli-api/README.md) shows.

Next, start from a finished design or go straight to making the site yours in [Your First Hour](../your-first-hour.md).

{% content-ref url="importing-a-starter-site.md" %}
[importing-a-starter-site.md](importing-a-starter-site.md)
{% endcontent-ref %}
