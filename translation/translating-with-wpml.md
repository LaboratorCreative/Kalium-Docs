---
description: Build a multilingual site with WPML, which Kalium is certified for.
---

# Translating with WPML

[WPML](https://wpml.org) is the de-facto standard for multilingual WordPress, and is fully compatible with Kalium. WPML will provide [AI translations](https://wpml.org/documentation/automatic-translation/) for your content, which are typically **better than human translation**. You can edit and translate yourself if you prefer or use translation agencies.

Kalium is a certified theme by WPML, so translating your website is easy and straightforward.

<figure><img src="../.gitbook/assets/image6.png" alt=""><figcaption></figcaption></figure>

### **Getting started**

If you don’t yet have a WPML account, [buy](https://wpml.org/purchase/) either the Multilingual CMS (for 3 sites) or Multilingual Agency (unlimited sites).

#### **Configuring WPML**

Once WPML is installed on your website, go to **WPML** -> **Setup Wizard** to configure the plugin on your site. This includes choosing the languages you want to translate into, selecting a URL format for translated content, and providing context about your site.

<figure><img src="../.gitbook/assets/image1.png" alt=""><figcaption></figcaption></figure>

Using the context that you provide, [PTC (Private Translation Cloud)](https://ptc.wpml.org/about/), the most accurate automatic translation in WPML, will produce translations that fit your target audience and industry.

PTC is like your own team of expert translators with a deep understanding of your content and niche. It’s WPML’s proprietary AI technology, and even includes a translation quality guarantee: If you’re not satisfied with PTC’s translations, you’ll get a full refund.

Once you complete the setup wizard, you’re ready to start translating your website.

#### **Translating your website content**

To translate any content on your website with PTC, start by going to **WPML** -> **Translation Dashboard**. This will open a dashboard with all your website content organized into sections, including:

* Pages and posts
* Custom posts
* Portfolio pages
* Page builder widgets (Elementor, WPBakery, etc.)
* WooCommerce products
* Menus
* And more…

To automatically translate your content with PTC, select all the items you want to translate.

<figure><img src="../.gitbook/assets/image8.png" alt=""><figcaption></figcaption></figure>

Next, choose **Translate automatically** as your translation method, and click **Translate**. If you look under the table, WPML also shows you how much translating your content costs.

<figure><img src="../.gitbook/assets/image7.png" alt=""><figcaption></figcaption></figure>

Once WPML finishes translating your content, your translations will appear on your website when switching languages. For example, here’s the homepage in English:

<figure><img src="../.gitbook/assets/image4.png" alt=""><figcaption></figcaption></figure>

And here it is in French:

<figure><img src="../.gitbook/assets/image5.png" alt=""><figcaption></figcaption></figure>

If you want to provide a fully localized experience, you can also use the [WPML Media Translation](https://wpml.org/documentation/getting-started-guide/media-translation/) add-on to include different images in each language. This is useful when your images include text (like in our example) and you want to show translated versions in each language.

While WPML’s automatic translations are highly accurate, you can always edit them using the **Advanced Translation Editor** if you want.

<figure><img src="../.gitbook/assets/image2.png" alt=""><figcaption></figcaption></figure>

Go to the **Translation Dashboard**, select the content you want to edit, and choose **Translate myself** in **Step 2**. Your translations will wait for you in **WPML** -> **Translations**.

#### **Translating texts from Kalium theme, plugins and other places**

Besides content from pages and posts, your website usually includes additional texts coming from your theme and other plugins. These texts are called “strings”, and you can send them for translation from the **Other texts (Strings)** section in **Translation Management**.

<figure><img src="../.gitbook/assets/image3.png" alt=""><figcaption></figcaption></figure>

#### Translating header, footer and layout text

The text you type into Kalium's builder, in the header, the footer, the menu panels and the page, blog and store layouts, is translated in **String Translation**. It covers, for example, a Text element's **Content**, a Heading's **Text**, a Button's **Label** and **Link**, the Logo's text, a Search's **Placeholder**, a Menu Trigger's **Text**, a Language Switcher's **Custom Label** and the **Title** of a product's tab in **Product Details**.

WPML lists these strings only after the Customizer is saved:

1. Go to **Appearance** -> **Customize**.
2. Add or change the text in the builder.
3. Click **Publish**.
4. Go to **WPML** -> **String Translation**.
5. Filter the strings by the `kalium` domain.
6. Translate the strings you need.

Each **Publish** sends the text of every builder layout to WPML, so a string you change shows up in String Translation after the next one.

{% hint style="info" %}
Text that didn't come from a Customizer save isn't listed yet. That includes the content of a starter site you just installed and the text Kalium converted from Kalium 4. Make any change in the Customizer and click **Publish** once to list it.
{% endhint %}

A label left at its default, such as a Menu Trigger's *Menu* and *Close* or My Account's *Login or Register* and *My Account*, isn't listed in String Translation. It prints in the site's language from the theme's own translation, covered in [Translation introduction](translation-introduction.md). Type your own wording into the field to translate it in String Translation instead.

### **Useful Links**

Here you will find WPML documentation and information that can help you to translate your site.

* [WPML](https://wpml.org/?aid=150643\&affiliate_key=VWCj6GPGWxBE)\
  Official site of WPML plugin.
* [WPML Support](https://wpml.org/forums/forum/english-support/?aid=150643\&affiliate_key=VWCj6GPGWxBE)\
  If you have purchased WPML, here is their support center.
* [Translating Themes and Plugins](https://wpml.org/documentation/getting-started-guide/theme-localization/?aid=150643\&affiliate_key=VWCj6GPGWxBE)\
  See how to translate themes and plugins with WPML.
* [Video Tutorials](https://www.youtube.com/channel/UC0-st_ubApkPzzgxuBh2T0A/videos)\
  Find out about new tutorials and compatibility news with themes and plugins.
