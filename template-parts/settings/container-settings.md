---
description: The wrapper around a Section, Header or Footer, with its device visibility, classes and tag.
---

# Container Settings

This page covers **Container Settings**, which applies to **Sections**, **Headers** and **Footers**. It controls the wrapper Kalium puts around the part: whether there is one, which devices see it, its CSS classes and its HTML element.

<figure><img src="../../.gitbook/assets/container-settings.jpg" alt="" width="278"><figcaption></figcaption></figure>

***

### Wrap with Container

**On**\
Kalium wraps the part in its own element, which carries the three settings below. This is the default. A Header or Footer also needs it for its **Header Settings** or **Footer Settings**, which act on that wrapper.

**Off**\
No wrapper is printed, so the part's content is printed directly. **Visibility**, **Container Classes** and **Tag Name** disappear while this is off, and so do **Header Settings** and **Footer Settings**.

The wrapper doesn't set a width of its own. How wide the part is comes from its content, for example a full-width block or an Elementor section set to full width.

{% hint style="info" %}
**"My section doesn't line up with the page."** To keep a section within the site's content width, leave **Wrap with Container** on and enter `container` in **Container Classes**. The `container` class gives the wrapper the same maximum width and side spacing as the rest of the page.
{% endhint %}

***

### Visibility

Choose which devices show this part:

* **Desktop**
* **Tablet**
* **Mobile**

All three are on by default. Turn one off and the part is hidden on that device.

This is how you show a wide promotional banner on desktop but keep it off phones, where it would take up most of the screen. It is also the first thing to check when a section appears on your computer but not on your phone.

***

### Container Classes

Add your own CSS class names to the wrapper, separated by spaces.

Use it to target this part from your own CSS, or to add a class the theme already styles, such as `container`. Leave it empty otherwise.

***

### Tag Name

The HTML element used for the wrapper. It's `div` by default.

If you know why you'd want a `<section>` or an `<aside>` instead of a `<div>`, this is where you change it. A name that isn't an HTML element is changed back to `div`. If that doesn't mean anything to you, leave it as it is. It makes no visual difference.

***

### In the builder's Section element

When you place a section with the builder's **Section** element, its **Use Its Container** switch decides whether the section's own wrapper, with these settings, is printed there.

{% content-ref url="../creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md" %}
[placing-a-section-with-the-builder.md](../creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md)
{% endcontent-ref %}

These settings are shown in context, as part of building a real section, here:

{% content-ref url="../creating-template-parts/creating-a-section/" %}
[creating-a-section](../creating-template-parts/creating-a-section/)
{% endcontent-ref %}
