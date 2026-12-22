---
description: Animate the change from one page of your site to the next.
---

# Page Transitions

**Page Transitions** animate the change from one page of your site to the next, so the new page fades or moves in where the old one was. This page covers turning them on, the animation and its duration, keeping the header in place, and when a visitor sees no animation.

To turn them on:

1. Go to **Appearance** -> **Customize** -> **General**.
2. Turn on **Page Transitions**.
3. Click the arrow beside the switch to open its settings.
4. Click **Publish**.

<figure><img src="../.gitbook/assets/page-transitions-switch.png" alt="The General panel with the Page Transitions switch turned on, marked 2, and the arrow beside it, marked 3"><figcaption><p>Appearance -> Customize -> General</p></figcaption></figure>

Once it's on, the animation runs whenever a visitor follows a link to another page of your site, or goes back to the previous one. The browser runs it, and every page still loads in full as before, so page builders, your store and plugins work as they did.

***

### Animation and duration

<figure><img src="../.gitbook/assets/page-transitions-settings.png" alt="The Page Transitions section with Animation set to Fade, Duration on the Slow token and the Persistent Header switch turned on"><figcaption><p>General -> Page Transitions</p></figcaption></figure>

**Animation** sets how the new page comes in:

* **Fade** (the default): the new page fades in over the old one.
* **Slide Up**: the old page fades out as it moves up, and the new one moves up into place as it fades in.
* **Zoom**: the old page fades out as it grows slightly, and the new one grows into place as it fades in.
* **Wipe**: the new page is revealed from the bottom of the screen up, while the old one moves up.

**Duration** sets how long the change takes, in milliseconds, from 0 to 2000. It starts on the **Slow** token of **Durations**, 450ms, so it changes when you edit that token in **Styling** -> **Style Tokens**. Pick another token from the list, or click **Use a value**, the hexagon button beside the label, to type a number of your own.

The preview replays the animation each time you change one of these settings, so you can compare them without leaving the Customizer.

{% hint style="info" %}
Clicking a link in the Customizer's preview doesn't show the animation. Change a setting to replay it, or open your site in a new tab to see it between pages.
{% endhint %}

***

### Persistent Header

**Persistent Header**, on by default, keeps the header in place while the page below it changes. A [sticky header](../general/header/sticky-header.md) that's stuck to the top of the screen stays there too. Turn it off and the header changes with the rest of the page.

* While a menu panel or the mobile menu covers the page, the header changes with the page, so it doesn't show through the open menu.
* The [Site Frame](../styling/site-frame.md) stays in place from page to page whatever this switch says, and its entrance animation doesn't play again on the next page.

***

### When there's no animation

* **Reduced motion**: visitors who ask for reduced motion get no animation. Pages open as usual.
* **Browser support**: a browser that doesn't support page transitions opens pages as usual. Nothing else on your site depends on them.
* **Other sites**: the animation runs between pages of your own site, not when a visitor arrives from another site or leaves for one.

Related pages:

* [Sticky Header](../general/header/sticky-header.md) and [Site Frame](../styling/site-frame.md)
* [Style Tokens](../styling/style-tokens/README.md) and [Settings That Follow a Token](../styling/style-tokens/settings-that-follow-a-token.md)
