---
description: Adding your own CSS through the Customizer.
---

# Custom CSS

This page covers adding your own CSS to the whole site with the Customizer's **Additional CSS** section, a WordPress feature that works the same with any theme.

{% stepper %}
{% step %}
### Open the Customizer

First, head over to your WordPress dashboard. Once there, navigate to **Appearance** -> **Customize**.

<figure><img src="../.gitbook/assets/Customize.jpg" alt="" width="375"><figcaption><p>Access Customizer</p></figcaption></figure>
{% endstep %}

{% step %}
### Open Additional CSS

Within the Customizer, you'll notice your site's live preview on the right side, and a panel full of customization options on the left. To start adding your custom CSS, click on the **Additional CSS** section, under **WordPress Core**.

<figure><img src="../.gitbook/assets/custom-css-additional-css.png" alt="The WordPress Core group of the Customizer's main panel, with Additional CSS outlined and marked 2"><figcaption><p>WordPress Core -> Additional CSS</p></figcaption></figure>
{% endstep %}

{% step %}
### Add your CSS

This section will slide open to reveal a simple code editor where you can input your custom CSS code.

<figure><img src="../.gitbook/assets/Custom CSS.jpg" alt="" width="375"><figcaption></figcaption></figure>

As you start typing in your CSS rules, you'll see them take effect immediately in the live preview of your site.
{% endstep %}

{% step %}
### Publish

Once you're happy with the changes, make sure to click the **Publish** button at the top of the Customizer. This will save your custom CSS and apply it to your live site.
{% endstep %}
{% endstepper %}

For CSS that applies to one post or page only, use the **Custom CSS** panel of its **Kalium** sidebar in the block editor. See [Kalium Sidebar](kalium-sidebar.md#custom-css).

{% hint style="info" %}
Any custom CSS you add using the Theme Customizer is specific to the theme you’re currently using. If you switch to a different theme, your custom CSS won't carry over. To reuse your custom CSS with a new theme, simply copy the code from the Additional CSS box and paste it into the new theme using the same method.
{% endhint %}
