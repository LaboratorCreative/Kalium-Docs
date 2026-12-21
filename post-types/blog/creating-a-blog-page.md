---
description: Telling WordPress which page shows your posts, or listing posts on any page with Elementor or WPBakery.
---

# Creating a Blog Page

This page covers setting a page as your blog, the posts page WordPress fills with your latest posts, and listing posts on any other page with the **Blog Posts** widget for Elementor or the **Blog Posts** element for WPBakery.

### Create the page

If you don't want your home page to list your posts, create a separate page for them:

1. In the WordPress sidebar, go to **Pages** -> **Add New**.
2. Enter a title for your blog page, such as "Blog", "Thoughts" or "News".
3. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: the block editor with a new page titled "Blog", ready to publish, with the Kalium sidebar available.
{% endhint %}

### Set it as the posts page

1. Go to **Settings** -> **Reading** in the WordPress sidebar.
2. In **Your homepage displays**, select **A static page (select below)**.
3. In the **Posts page** dropdown, choose the page you created.
4. Click **Save Changes**.

![Setting Your Blog Page](../../.gitbook/assets/blog-1.jpg)

The page now lists your posts. You can view it at **yoursite.com/blog**.

The posts page is laid out by the blog's **Archive Page**, in **Appearance** -> **Customize** -> **Blog** -> **Archive Page**. Its heading shows the page's title, and an **Archive Description** element shows what you write in the page itself. Each post shows in the **Post Card**.

{% content-ref url="archive-page.md" %}
[archive-page.md](archive-page.md)
{% endcontent-ref %}

***

### List posts on a page with Elementor

The **Blog Posts** widget lists posts on any page you build with Elementor, in a card template you pick. Use it on a regular page, not on the page you set as **Posts page**: the posts page shows the Archive Page layout, and prints the page's own content only through an **Archive Description** element.

{% stepper %}
{% step %}
### Create the page

1. Go to **Pages** -> **Add New Page**.
2. Enter a title, for example "Blog" or "Latest News".
3. Click **Edit with Elementor**.

{% hint style="warning" %}
Screenshot needed: the block editor with a new page titled and the Edit with Elementor button in the toolbar.
{% endhint %}
{% endstep %}

{% step %}
### Add the Blog Posts widget

1. In Elementor's widget panel, find the **Kalium** group.
2. Drag the **Blog Posts** widget onto the page.

<figure><img src="../../.gitbook/assets/add-blog-page-elementor-2.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Configure the widget

The widget's **Content** tab has two sections.

**Layout**

* **Card Template**: **Same as Blog Archive**, the default, shows the card of the blog's Archive Page. You can also pick one of the eight built-in card templates, or one you saved, listed under **User Templates**.
* **Columns**: per device, 1 by default.
* **Gap**: the space between the cards, per device.
* **Masonry Mode**: on by default.

**Query**

Choose which posts show, for example by category, tag or author, how many, and in what order.

{% hint style="warning" %}
Screenshot needed: the Blog Posts widget in Elementor, Content tab, with the Layout section open showing Card Template, Columns, Gap and Masonry Mode, and the Query section below it.
{% endhint %}

The widget has no **Style** tab. The cards look the way their card template is built. To change a card, edit it in the builder. See [Post Card](post-card.md).
{% endstep %}

{% step %}
### Publish the page

Click **Publish** to make the page live.
{% endstep %}
{% endstepper %}

***

### List posts on a page with WPBakery

The **Blog Posts** element lists posts on any page you build with WPBakery Page Builder. As with Elementor, use it on a regular page, not on the page you set as **Posts page**.

{% stepper %}
{% step %}
### Create the page

1. Go to **Pages** -> **Add New Page**.
2. Enter a title, for example "Blog" or "Latest News".
3. Click the **WPBakery** button.

{% hint style="warning" %}
Screenshot needed: the block editor with a new page titled, and the WPBakery Page Builder button in the toolbar
{% endhint %}

4. Choose the **Backend** or **Frontend** editor. This example uses the Backend editor.

{% hint style="warning" %}
Screenshot needed: the page edit screen with WPBakery's Backend Editor and Frontend Editor buttons
{% endhint %}

5. Choose the **Default Layout**.

<figure><img src="../../.gitbook/assets/add-blog-page-wpbakery-3.jpg" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Add the Blog Posts element

1. Click **+ Add Element**.
2. Open the **Laborator** tab, or search by name.
3. Click **Blog Posts**.

{% hint style="warning" %}
Screenshot needed: WPBakery's Add Element dialog on the Laborator tab with Blog Posts highlighted, on a Kalium 5 site.
{% endhint %}
{% endstep %}

{% step %}
### Configure the element

* **Blog Query**: which posts show, how many, and in what order.
* **Columns**: 1 to 6 columns, 3 by default.
* **Gap**: the space between the cards, in pixels.
* **Card Template**: **Same as Blog Archive**, one of the eight built-in card templates, or one you saved. **Lisbon** is the default.
* **Masonry**: lays the cards out in a masonry grid.
* **More Link**: adds a button after the posts, for example to your blog page.

Click **Save Changes**.

{% hint style="warning" %}
Screenshot needed: the Blog Posts element's settings in WPBakery, showing Blog Query, Columns, Gap, Card Template, Masonry and More Link.
{% endhint %}
{% endstep %}

{% step %}
### Publish the page

Click **Publish**.
{% endstep %}
{% endstepper %}
