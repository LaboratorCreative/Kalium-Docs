---
description: >-
  Your site title, tagline, site logo, site icon and tab color in General ->
  Brand, and where the logo in a header is set.
---

# Brand and Logo

This page covers the brand settings in **General** -> **Brand**, and how they reach the logo in your header. The logo a header shows, its width and its sticky and transparent versions are set on the header's **Logo** element.

***

### Brand settings

Go to **Appearance** -> **Customize** -> **General** -> **Brand**.

<figure><img src="../.gitbook/assets/brand-and-logo-brand-section.png" alt="The Brand section with Site Title, Tagline, the Site Logo switch on with a logo picked, Logo Width, the note about the header builder, Tab Color and Site Icon"><figcaption><p>General -> Brand</p></figcaption></figure>

**Site Title**\
Your site's name, the WordPress setting of the same name. The **Logo** element shows it when there's no logo image, or beside the image when you turn on its **Site Title**.

**Tagline**\
A short description or motto of your site, the WordPress setting of the same name. The **Logo** element shows it when you turn on its **Tagline**.

**Site Logo**\
Turn it on, then click **Select Site Logo** to pick your logo image. This is the image a **Logo** element draws when its **Image** is **Site Logo**, its default. While the switch is off, those Logo elements show the site title instead.

**Logo Width**\
Shown while **Site Logo** is on. The logo's width in pixels, per device, starting at 150. A **Logo** element uses this width on each device where its own **Logo Width** is empty.

Under **Browser**:

**Tab Color**\
The color of the browser's tab or toolbar, in browsers that support the `theme-color` feature. Other browsers ignore it. It starts on **Color 1** of your Style Tokens.

**Site Icon**\
The small image browsers show in tabs and bookmarks, the WordPress setting of the same name. It should be square and at least `512 × 512` pixels.

**General** -> **Brand** has no sticky or transparent logo, and no logo per header. Those are on the **Logo** element.

{% hint style="info" %}
Click **Preview Style Guide** in the section's title bar to see your logo in the Style Guide, in the preview. See [Style Guide](style-guide.md).
{% endhint %}

***

### Set the logo of a header

1. Go to **Appearance** -> **Customize** -> **Header**.
2. Open the header you want to change, for example **Global Header**.
3. Click the **Logo** element in the builder.
4. In **Image**, choose **Site Logo**, **Custom** or **None**.
5. For **Custom**, click **Select Logo** and pick the image.
6. Optional: set **Logo Width** per device.
7. Click **Publish**.

**Site Logo** uses the logo from **General** -> **Brand**. **None** shows text only.

The **Logo** element's Content tab also holds:

* **Site Title** and **Tagline**: each shown beside the image when you turn it on, with its own text.
* **Sticky Header**: a **Logo Image** and **Logo Width** used while the header is stuck. The section shows when the header has **Sticky Header** on.
* **Transparent Header**: a **Logo Image** and **Logo Width** used while the header is transparent, such as a white logo over a dark image. The section shows when the header has **Transparent Header** on.

A **Logo Width** left empty shows Brand's **Logo Width** as its placeholder, and uses it.

{% content-ref url="../general/header/header-layout/elements.md" %}
[elements.md](../general/header/header-layout/elements.md)
{% endcontent-ref %}

***

### A logo for one page

A post or page can show its own logo in the header:

1. Open the post or page in the block editor.
2. Open the **Kalium** sidebar.
3. Open the **Header** panel.
4. Set **Custom Logo**, and **Sticky Logo** if the header sticks.
5. Save the post or page.

The page's logo takes the place of the image in every header **Logo** element on that page, except one whose **Image** is **None**. Footer logos keep their own.

{% content-ref url="../general/header/in-page-options.md" %}
[in-page-options.md](../general/header/in-page-options.md)
{% endcontent-ref %}
