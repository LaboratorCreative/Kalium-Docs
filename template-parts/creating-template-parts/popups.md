---
description: >-
  Build a popup, choose the pages it's on and what opens it, test it, and set
  how often a visitor sees it.
---

# Popups

A popup is content that opens over the page: a newsletter form, a sale notice, an offer for visitors about to leave. It needs two things before it opens anywhere: a display condition, which says on which pages, and a trigger, which says what opens it.

### Create a newsletter popup

This one opens when a visitor moves to leave any page.

{% stepper %}
{% step %}
#### Create the popup

1. Go to **Kalium** -> **Template Parts**.
2. Click the **Popups** tab.
3. Click **Add New**. **Popup** is already selected in the dialog.
4. Click **Create Popup**.
{% endstep %}

{% step %}
#### Name and build it

1. Enter a title, for example *Newsletter Popup*.
2. Build the content in the editor: a heading, a line of text and your newsletter form.

Like any template part, a popup can also be built in Elementor or WPBakery.
{% endstep %}

{% step %}
#### Choose its pages

1. Click the Kalium icon at the top right of the editor. The **Popup Settings** sidebar opens.
2. Under **Display Conditions**, click **Add Condition**. The new condition reads **General Page** -> **Is** -> **Entire Site**. Leave it.
{% endstep %}

{% step %}
#### Add a trigger

1. Open **Popup Triggers** and click **Add Trigger**.
2. In **Trigger Type**, pick **On Page Exit Intent**.
{% endstep %}

{% step %}
#### Publish

Click **Publish**.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Screenshot needed: a popup open in the block editor with the Popup Settings sidebar, Display Conditions holding one Entire Site condition and Popup Triggers open with one trigger set to On Page Exit Intent; the other panels collapsed so their names read. Show: the whole sidebar and part of the canvas. Mark the Kalium icon (1), the condition (2), Add Trigger (3) and Publish (4). Caption: "Popup Settings".
{% endhint %}

### Test it

Open your site and move the pointer up and out of the page. The popup opens.

{% hint style="warning" %}
Screenshot needed: the front end with the newsletter popup open over a page. Show: the popup centered, the overlay behind it and the close button. Crop out the admin bar. Caption: "The popup over the page".
{% endhint %}

Close it and it won't open again in that tab, because **Display Frequency** starts at **Once Per Session**. To see it again:

* Open the site in a new private window, or
* Add an **On Click** trigger and leave **CSS Selector (optional)** empty. Any click then opens the popup, as often as you like. Remove the trigger when you're done.

If it never opens, check that the popup has a condition that matches the page, has a trigger, and isn't **Disabled**.

### Popup Triggers

| Trigger Type | Opens the popup | Options |
| --- | --- | --- |
| **On Page Load** | When the page has loaded | **Delay (seconds)**, `0` by default |
| **On Scroll** | When the visitor scrolls to a position | **Direction**: **Down** (default) or **Up**. **Scroll Position**: `50%` by default, in **%**, **PX** or **VH** |
| **On Scroll to Element** | When an element scrolls into view | **CSS Selector**, such as `#pricing` |
| **On Click** | When the visitor clicks an element | **CSS Selector (optional)**, such as `.open-offer`. Empty means any click |
| **After Inactivity** | When the visitor has done nothing for a while | **Idle Time (seconds)**, `30` by default |
| **On Page Exit Intent** | When the pointer leaves through the top of the window | None |
| **Based on Visitor Activity** | When the visitor has done enough across their visits | **Activity Type**: **Page Views**, **Sessions**, **Clicks** or **Scroll Amount**. **Count** is `3` by default, and **Total Pixels** for **Scroll Amount** is `5000`. **Delay (seconds)** |

Add as many triggers as you need. The first one to match opens the popup.

**On Click** is how you open a popup from your own button or link: give the button a class and enter it as the selector. A click opens the popup every time, whatever **Display Frequency** says.

{% hint style="warning" %}
Screenshot needed: the Popup Triggers panel with one trigger added and Trigger Type set to On Scroll. Show: Trigger Type, Direction, Scroll Position and the Add Trigger button. Crop out the rest of the sidebar. Caption: "Popup Triggers -> On Scroll".
{% endhint %}

### Display Frequency

**Show Popup** sets how often the popup comes back after a visitor closes it:

* **Once Per Session** (default): once, until the visitor closes the tab
* **Once Per Day**
* **Once Per Week**
* **Once Per Month**
* **One Time Only**
* **Custom Interval**: your own **Interval (seconds)**, one day by default

The count is kept in the visitor's browser, so a visitor on another device sees the popup again.

### Layout

| Setting | What it does | Default |
| --- | --- | --- |
| **Width** | The popup's width, per device | `60%` of the screen, and at least 700px where the screen allows |
| **Height** | The popup's height, per device | Empty, which fits the content |
| **Horizontal** | **Left**, **Center**, **Right** | **Center** |
| **Vertical** | **Top**, **Center**, **Bottom** | **Center** |
| **X Offset**, **Y Offset** | Distance from the screen's edge, per device | Empty |
| **Scroll Lock** | The page behind can't scroll while the popup is open | Off |
| **Background** | The popup's background color | White |
| **Padding** | Space around the content, per device | Empty |
| **Border Radius** | Rounds the corners | Empty |
| **Box Shadow** | A shadow behind the popup | None |

### Overlay

* **Overlay**: a backdrop behind the popup. On by default.
* **Close on Click**: a click on the backdrop closes the popup. On by default.
* **Overlay Color**: a transparent dark gray by default.
* **Overlay Blur**: blurs the page behind, `0` to `10`. `0` by default.

### Closing

* **Close Button**: shows the X. On by default.
* **Button Position**: **Inside** (default) or **Outside** the popup.
* **Button Size**: `24px` by default, per device.
* **Color** and **Background**: the button's colors, each for **Normal** and **Hover**.
* **Close on ESC**: the Escape key closes the popup. On by default.
* **Auto Close**: closes the popup by itself after **Auto Close Delay**, `10` seconds by default. Off by default.

### Animation

* **Effect**: **None**, **Fade** (default), **Zoom**, **Slide Up**, **Slide Down**, **Slide Left**, **Slide Right** or **Bounce In**.
* **Duration**: `0.3` seconds by default.

### Responsive

**Visibility** picks the devices the popup opens on: **Desktop**, **Tablet** and **Mobile**, all on by default. If a popup doesn't fit a phone's screen, turn **Mobile** off and build a smaller popup for phones only.
