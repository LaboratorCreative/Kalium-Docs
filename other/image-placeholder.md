---
description: >-
  What visitors see while an image is still loading: a color, a loading
  animation or your own icon, over a custom, dominant color or blurred
  background.
---

# Image Placeholder

Kalium wraps images in a placeholder that shows until the image loads. It can be a plain color, a loading animation or your own icon, over a background you choose.

The settings are in **Appearance** -> **Customize** -> **General** -> **Image Placeholder**. While this section is open, the preview holds every placeholder in its loading state, so try the choices and watch them change.

### Type

The **General** tab starts with **Type**. **Plain Color** is the default.

<figure><img src="../.gitbook/assets/Image Placeholder Types.jpg" alt="" width="338"><figcaption><p>The three placeholder types</p></figcaption></figure>

* **Plain Color**: the background alone.
* **Loading Animation**: a CSS loading indicator in the placeholder. Pick it in **Loading Animation**: **Modern Circular** (the default), **Ball Scale**, **Line Scale**, **Ball Pulse** or **Semi Circle Spin**. Its color is **Loader Color**, on the **Style** tab.
* **Custom Icon**: an image of your own, such as your logo, set in **Custom Image/Icon**.

**Loading Animation** and **Custom Icon** share three more settings:

* **Alignment**: where the indicator sits in the placeholder. Centered by default.
* **Padding**: the space between the indicator and the placeholder's edge. It shows once **Alignment** is anything but centered.
* **Animation Icon Size**: the indicator's size, 35px by default.

### Background

The **Style** tab's **Background** dropdown sets what fills the placeholder:

* **Custom**: the **Custom Background** below. This is the default.
* **Dominant Color**: each image's own main color, softened. See [Dominant Color](#dominant-color).
* **Blurred Preview**: a blurred copy of the image, over the **Custom Background**, until the image fades in.

{% hint style="warning" %}
Screenshot needed: with the Image Placeholder section open so placeholders hold their loading state, capture the same row of product images three times, with Background on Custom, Dominant Color and Blurred Preview, and compose them into one image. Show: the three rows, labeled. Crop out the Customizer. Caption: "Custom, Dominant Color and Blurred Preview".
{% endhint %}

**Custom Background** shows for **Custom** and **Blurred Preview**. It takes a color, a gradient or an image. It starts on the **Borders** color of **Styling** -> **Colors**.

#### Dominant Color

Kalium looks for the color of what the image shows, so a red lamp on a white backdrop gives a soft red, not white.

* **A plain backdrop**, such as white or gray, is left out. The product's color is blended into it, so the change is gentle when the image fades in.
* **A colorful backdrop** is used as it is.
* **A cut-out PNG** gets a see-through tint of its color, so your page's background shows behind it.

A new upload gets its color when WordPress makes its sizes. An image uploaded earlier, or edited since, gets it the first time it shows. SVG images, and images that aren't in your Media Library, get none and show the default color.

Products of a similar color get similar placeholders. Black products on a white backdrop, for example, all show a similar gray.

#### Blurred Preview

Kalium makes a tiny preview of each image and blurs it in the browser. It adds about 175 bytes of compressed CSS per image on the page.

* A new upload gets its preview when WordPress makes its sizes.
* An image uploaded earlier, or while another **Background** was set, gets its preview the first time it shows.
* SVG images, and images that aren't in your Media Library, get no preview. They show the **Custom Background** instead.

<figure><img src="../.gitbook/assets/image-placeholder-blurred-preview.png" alt="The Image Placeholder Style tab with Background set to Blurred Preview and the Custom Background setting"><figcaption><p>General -> Image Placeholder -> Style</p></figcaption></figure>

### Use your own icon

1. Go to **Appearance** -> **Customize** -> **General** -> **Image Placeholder**.
2. In **Type**, choose **Custom Icon**.
3. Click **Custom Image/Icon** and select your image.
4. Set **Alignment**.
5. Set **Animation Icon Size**.
6. Click **Publish**.

If images load slowly or look soft once they appear, see [Image Problems](../troubleshooting/image-problems.md).
