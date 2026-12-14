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

Site frame is an optional feature that can be added to your site where it adds a border around your entire site. It is usually used by creative sites which want to have an unique experience of showcasing their services / products.

To enable the Site Frame go to **Appearance** -> **Customize** -> **Styling** -> **Site Frame** and click the toggle on the right to enable it:

{% hint style="warning" %}
Screenshot needed: the Styling panel's list of sections, with the Site Frame switch turned on.
{% endhint %}

There are a variety of options that allow you to customize the look of the frame, and the changes show in the preview while you edit them:

* **Color** - The color of the border.
* **Width** - The width of the border, responsive value. It starts at 25px.
* **Radius** - The radius of the border, responsive value.
* **Animation** - The entrance animation when the page first loads: **No Animation**, **Fade In** (the default) or **Slide In**.
* **Duration** - The duration of animation (_in seconds_). Shown while an animation is set.
* **Delay** - The time to wait before animation starts (_in seconds_). Shown while an animation is set.
* **Visible On** - Toggle the device viewports where the site frame / border will be shown. Desktop and Tablet are on by default, so the frame is hidden on mobile until you turn it on.

**Width** can follow a **Border Width** token, and **Radius** a **Radius** token. See [Settings That Follow a Token](style-tokens/settings-that-follow-a-token.md).

{% hint style="warning" %}
Screenshot needed: Styling -> Site Frame with Color, Width, Radius, Animation, Duration, Delay and Visible On, the frame showing in the preview.
{% endhint %}
