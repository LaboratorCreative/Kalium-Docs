---
description: Upload your own font files and serve them from your site.
---

# Adding Self-Hosted Fonts

A Self-Hosted font is one you upload. Its files are served from your own site, so visitors' browsers don't contact a font service. This page names the font, uploads a file for each variant, and saves it.

***

### Add the font

{% stepper %}
{% step %}
#### Choose Self-Hosted Fonts

1. Go to **Kalium** -> **Typography**.
2. Click **Add Font**.
3. Under **Font Source**, choose **Self-Hosted Fonts**.
4. Click **Continue**.
{% endstep %}

{% step %}
#### Name the font

In **Font Face Name:**, enter the family name, for example "Inter".
{% endstep %}

{% step %}
#### Add each variant

1. Click **Add font variant**.
2. In **Font Style:**, choose **Normal** or **Italic**.
3. In **Font Weight:**, choose the weight of the file you upload, for example **Normal (400)**.
4. Next to **WOFF2 Font File:**, click **Browse**, then upload the file or choose it from the Media Library.

Repeat this step for each variant, for example Bold.

<figure><img src="../../../.gitbook/assets/adding-self-hosted-fonts-edit.png" alt="Edit Font for a Self-Hosted font with Font Face Name filled and a Font Variant box showing Font Style, Font Weight and the WOFF2 and WOFF fields, with the preview"><figcaption><p>Edit Font: Self-Hosted</p></figcaption></figure>

The preview on the right shows the variants you add.
{% endstep %}

{% step %}
#### Save the font

1. Optional: under **Apply Font**, tick where the font applies.
2. Click **Save Changes**.
{% endstep %}
{% endstepper %}

Then pick the font in **Appearance** -> **Customize** -> **Styling** -> **Typography** or a builder element's **Typography**, where it's listed under **Theme Fonts**. See [How to Add a Font](README.md#use-the-font-on-your-site).

***

### Font files

A WOFF2 file is all a current browser needs. The other fields are optional:

* **WOFF Font File:** not needed when WOFF2 is set.
* **Show more options**, at the bottom of a variant's box, adds **TTF Font File:**, **SVG Font File:** and **EOT Font File:**, under **Legacy Browser Support**, for old browsers.

Each variant is one weight and style, so a Regular and a Bold are two variants with a file each.

**Remove**, in a box's title bar, deletes that variant. Drag the boxes to change their order.

***

### More variant options

**Show more options** also adds two settings per variant:

* **Font Display**: how the browser shows text while the file downloads. **Inherit** follows **Font Face Rendering** in **Kalium** -> **Settings** -> **Typography**. See [Advanced Settings](../advanced-settings.md#font-display).
* **Unicode Range**: the characters this file covers, as comma-separated hex values or ranges, for example `0100-024F,2020,20AD-20CF,2113`. Leave it empty for a file that covers everything it holds.
