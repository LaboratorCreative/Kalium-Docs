---
description: >-
  How a setting holds a different value for desktop, tablet and mobile, the
  screen widths behind the three, and how to hide an element on one of them.
---

# Responsive Settings

A setting with a small device icon beside its name holds a value per device: **Desktop**, **Tablet** and **Mobile**. A heading can be 48px on a desktop and 28px on a phone, and a grid four columns wide can be one.

### Set a value for one device

1. Find the setting, for example a font size, a gap or **Columns**.
2. Pick the device: click the device icon beside the setting, or a device button at the bottom of the Customizer.
3. Set the value.
4. Click **Publish**.

<figure><img src="../.gitbook/assets/responsive-settings-columns-mobile.png" alt="The Products Loop element's Columns setting with its device icon open on Mobile, marked 2, and the Customizer's device buttons at the bottom of the panel, also marked 2, with the preview on Mobile"><figcaption><p>Columns per device, in the builder and at the bottom of the Customizer</p></figcaption></figure>

Picking a device in one place switches it in the other, in the preview, and in the builder's dock.

### A device left empty takes the larger device's value

A value set for **Desktop** applies on tablets and phones until you give those their own, and a **Tablet** value also reaches phones. So change only the devices that need it.

This is the usual reason a site looks right on a computer and wrong on a phone: the setting has a desktop value and nothing for **Mobile**. Two columns you set to **6/12** in the builder stay side by side on a phone until you set their **Width** to **12/12** for **Mobile**. See [Building a Layout](../builder/building-a-layout.md#column-settings).

Try it on your blog: open **Blog** -> **Archive Page**, click the cog of the **Posts Loop**, pick **Mobile** beside **Columns**, and switch between 1 and 2 while the preview is on a phone.

### The screen widths behind the devices

In the Customizer's own settings, such as those under **Styling**:

| Device | Applies on |
| --- | --- |
| **Desktop** | Every screen, unless a smaller device has its own value |
| **Tablet** | Screens up to 992px wide |
| **Mobile** | Screens up to 768px wide |

In the builder, **Mobile** is narrower than 768px too, and **Desktop** starts at a width that depends on what you build. **Tablet** is everything between the two.

| Where | Desktop starts at |
| --- | --- |
| A page's layout: pages, blog, search, custom post types and the store | 992px |
| Headers, footers, menu panels and cards | 1200px |

One more width is yours to set. **Breakpoint**, in **Header** -> **Global Header** -> **Mobile Menu**, is the screen width at and below which the mobile menu takes the header's place, 768px by default. It moves the mobile menu only: the widths above stay where they are. See [Mobile Menu](../general/header/mobile-menu.md).

### Hide something on one device

Every builder element has **Visible On**, in its **Content** tab's **Responsive** section, with **Desktop**, **Tablet** and **Mobile** buttons. Turn one off and the element is hidden on that device. See [Element Settings](../builder/element-settings.md#show-or-hide-an-element).

The sticky header and the transparent header have **Enable On** for the same three devices, and a template part has **Visibility**.

### Check on a real phone

The device buttons resize the preview. They don't show a phone's fonts, its scrollbar or the browser bar that takes room on a real one, so open the site on a phone before you launch. For problems that show on phones only, see [Mobile and Responsive Problems](../troubleshooting/mobile-problems.md).
