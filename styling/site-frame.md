---
description: An optional border around the whole site.
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
---

# Site Frame

Site Frame is an optional border around your entire site. It is usually used by creative sites that want a distinctive way to present their services or products.

To enable the Site Frame go to **Appearance** -> **Customize** -> **Styling** -> **Site Frame** and click the toggle on the right to enable it:

<figure><img src="../.gitbook/assets/site-frame-switch.png" alt="The Styling panel's list of sections with the Site Frame switch turned on, pointed out by a note"><figcaption><p>Appearance -> Customize -> Styling</p></figcaption></figure>

These options set the look of the frame, and the preview shows each change as you make it:

* **Color**: The color of the border.
* **Width**: The width of the border, responsive value. It starts at 25px.
* **Radius**: The radius of the border, responsive value.
* **Animation**: The entrance animation when the page first loads: **No Animation**, **Fade In** (the default) or **Slide In**.
* **Duration**: The duration of animation (_in seconds_). Shown while an animation is set.
* **Delay**: The time to wait before animation starts (_in seconds_). Shown while an animation is set.
* **Visible On**: Toggle the device viewports where the site frame / border will be shown. Desktop and Tablet are on by default, so the frame is hidden on mobile until you turn it on.

**Width** can follow a **Border Width** token, and **Radius** a **Radius** token. See [Settings That Follow a Token](style-tokens/settings-that-follow-a-token.md).

With [Page Transitions](../other/page-transitions.md) on, the frame stays in place from page to page and its entrance animation doesn't play again on the next page.

<figure><img src="../.gitbook/assets/site-frame-options.png" alt="The Site Frame section with Color, Width, Radius, Animation, Duration, Delay and Visible On, and the frame around the site in the preview"><figcaption><p>Styling -> Site Frame</p></figcaption></figure>
