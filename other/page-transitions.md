---
description: Animate the change from one page of your site to the next.
---

# Page Transitions

**Page Transitions** animate the change from one page of your site to the next, for example with the new page sliding in or opening in a circle over the old one. This page covers turning them on, the seven animations and their options, the color, duration and easing, keeping the header in place, and when a visitor sees no animation.

To turn them on:

1. Go to **Appearance** -> **Customize** -> **General**.
2. Turn on **Page Transitions**.
3. Click the arrow beside the switch to open its settings.
4. Click **Publish**.

<figure><img src="../.gitbook/assets/page-transitions-switch.png" alt="The General panel with the Page Transitions switch turned on, marked 2, and the arrow beside it, marked 3"><figcaption><p>Appearance -> Customize -> General</p></figcaption></figure>

Once it's on, the animation runs whenever a visitor follows a link to another page of your site, or goes back to the previous one, where it plays backwards. The browser runs it, and every page still loads in full as before, so page builders, your store and plugins work as they did.

***

### Animation

**Animation** sets how one page gives way to the next. Each one shows its own options below it:

| Animation | What a visitor sees | Options |
| --- | --- | --- |
| **Fade** (the default) | The page clears, then the new one appears. | None |
| **Zoom** | The view goes through the page into the new one. | **Direction**: In or Out |
| **Slide** | The new page pushes the old one away. | **Direction**: Left, Right, Up, Down or Random |
| **Stack** | The old page steps back and the new one lands on it. | **Direction**: Up, Down, Left, Right or Random |
| **Circle** | The new page opens in a growing circle. | **Opens From**: Click, where the visitor clicked, or Center |
| **Curtain** | A panel sweeps across the screen and leaves the new page behind. | **Direction**, as for Stack, and **Edge**: Curved or Straight |
| **Columns** | Bars close over the old page and open on the new one. | **Direction**, as for Stack, **Bars**, from 2 to 12, and **Order**: First to Last, Last to First, From the Center or Random |

**Random** picks another direction or order each time a visitor changes pages.

**Color** is what shows between the two pages: the panel of Curtain, the bars of Columns, and what's behind the pages in Slide, Stack and Circle. It starts on your headings color. Fade and Zoom don't have it.

The preview replays the animation each time you change one of these settings, so you can compare them without leaving the Customizer. Circle always opens from the center there.

{% hint style="info" %}
Clicking a link in the Customizer's preview doesn't show the animation. Change a setting to replay it, or open your site in a new tab to see it between pages.
{% endhint %}

***

### Duration and easing

**Duration** sets how long the change takes, in milliseconds. It starts on **Auto**, where each animation keeps its own time, from 700 for Fade to 1300 for Columns. The slider goes up to 2000, and you can type a higher number in the field. Visitors can't click anything until the animation ends, so a long one makes your site feel slow.

**Easing** sets how the animation speeds up and slows down:

* **Smooth** (the default): the curve made for each animation.
* **Gentle**: a soft start and end.
* **Snappy**: a fast start that settles slowly.
* **Dramatic**: a slow start and end with a very fast middle.
* **Linear**: the same speed throughout.

Both can follow a [style token](../styling/style-tokens/README.md) instead: click **Use a token**, the hexagon button beside the label, and pick one of your **Durations** or **Easing** tokens.

To use an easing curve of your own:

1. Go to **Styling** -> **Style Tokens** -> **Easing** and click **Add Curve**.
2. On the **Custom Value** tab, enter the curve, for example `cubic-bezier(0.16, 1, 0.3, 1)`.
3. Go back to **General** -> **Page Transitions**, click **Use a token** beside **Easing** and pick your curve.
4. Click **Publish**.

***

### Persistent Header

**Persistent Header**, on by default, keeps the header in place while the page below it changes. A [sticky header](../general/header/sticky-header.md) that's stuck to the top of the screen stays there too. Turn it off and the header changes with the rest of the page.

You see this switch with Fade, Zoom, Circle, and Slide going left or right. In the other animations the header always changes with the page.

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
