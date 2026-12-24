---
description: >-
  Let customers narrow the shop by category, brand, tag, attribute, price,
  rating and availability, without loading a page and without a plugin.
---

# Product Filters

Kalium has shop filters of its own. Customers narrow the products by category, brand, tag, any product attribute, price, rating and availability, and the products change without the page loading. This page covers adding the filters, their settings, the drawer on phones, how filtering works, and what to know about search engines, page caches and bots.

<figure><img src="../../../.gitbook/assets/product-filters-shop.png" alt="A bookstore's shop filtered by two categories and one format: the picked filters above a list of categories with product counts and the formats as buttons, beside the seven books found"><figcaption><p>Filters beside the products</p></figcaption></figure>

***

### Add filters to the shop

The filters are elements of the [Product Catalog](README.md)'s layout. There's nothing to turn on first.

{% tabs %}
{% tab title="Beside the products" %}
1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Product Catalog**.
2. Optional: apply the **Sidebar** template, which has a column beside the products and a **Filters Toggle** in the toolbar. It replaces the whole layout. See [Templates](README.md#templates).
3. In the dock, click the **+** on the title bar of the column beside the products.
4. Click **Filters**, in the **Shop** group. It comes with **Active Filters**, **Choices** and **Price**.
5. Remove the column's **Widget Area** if you don't need its widgets.
6. Click **Publish**.
{% endtab %}

{% tab title="Above the products" %}
1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Product Catalog**.
2. In the dock, click **Add Row or Group**, then **Group**, and drag the new group above the products.
3. Click the **+** on the group's title bar, then **Filters**, in the **Shop** group.
4. In the settings that open, set **Layout** to **Bar**.
5. Drag **Active Filters** below the other filters, so the row of dropdowns comes first.
6. Click **Publish**.
{% endtab %}
{% endtabs %}

Then choose what customers filter by:

1. Click **Choices** and pick a source in **Filter By**, such as **Categories** or one of your attributes.
2. Click the **+** on the title bar of **Filters** to add more, for example another **Choices** for a second attribute, or **Rating**.
3. Drag the filters into the order you want.

<figure><img src="../../../.gitbook/assets/product-filters-builder.png" alt="The Product Catalog in the dock: 1 marks Filters, beside the Products Loop, holding Active Filters, two Choices, Price, Rating and Availability, 2 marks the Filters Toggle in the toolbar row"><figcaption><p>1 is <strong>Filters</strong>, 2 is the <strong>Filters Toggle</strong></p></figcaption></figure>

A layout holds one **Filters**. Each [catalog view](README.md#catalog-views) has its own layout, so a category can have filters of its own.

{% hint style="info" %}
In the Customizer preview, each pick loads the page. On your site, the products change in place.
{% endhint %}

***

### Filters

Click the title bar of **Filters** to open its settings.

* **Layout**:
  * **Stacked**, the default, shows every filter open under its title.
  * **Accordion** lets customers fold each filter.
  * **Bar** puts the filters in a row, each opening as a dropdown.
* **Apply**:
  * **Instantly**, the default, changes the products at each pick.
  * **With a Button** keeps the products as they are until the customer clicks a button that says how many there are, such as *Show 14 products*.
* **Sidebar Style**, for **Stacked** and **Accordion**: gives the filters the look of your sidebar's widgets, as set in **Sidebars**, with **Sticky Sidebar** if it's on. Each filter counts as one widget. On by default. Turned off, the filters are plain lists with lines between them. See [Sidebar Styles](../../../general/sidebars/sidebar-styles.md).

<figure><img src="../../../.gitbook/assets/product-filters-bar.png" alt="A row of dropdowns above the products, Categories and Format each with one pick and Rating open with one to four stars and up, and the picked filters below the row"><figcaption><p>Layout set to Bar</p></figcaption></figure>

***

### What goes inside

| Element | What customers get |
| --- | --- |
| **Choices** | A list of categories, brands, tags or an attribute's values. Add as many as you need, one for each source |
| **Price** | A slider with two fields, between the lowest and the highest price of the products |
| **Rating** | From a number of stars up, for example four stars and up |
| **Availability** | **In stock**, **Out of stock** and **On backorder**, the ones your products have |
| **Active Filters** | What's picked, each with a cross that removes it, and **Clear all** once there are two |

**Active Filters** can also stand outside **Filters**, anywhere in the layout, for example above the products.

#### Settings every filter has

* **Title**: empty, it's the filter's own name, such as the attribute's.
* **Product Count**: shows how many products each choice finds. On by default. **Price** has no counts.
* **Collapsed**: with **Layout** set to **Accordion**, starts the filter closed. It opens anyway while something in it is picked. Off by default.
* **Display Conditions**, on the **Advanced** tab: the pages the filter shows on. For example, show a size filter in your clothing categories only. See [Display Conditions](../../../template-parts/settings/display-conditions.md).

#### Choices

<figure><img src="../../../.gitbook/assets/product-filters-choices.png" alt="The settings of a Choices element: Filter By set to Format, Title, Show As set to Buttons, Match, Product Count, Empty Choices and Collapsed"><figcaption><p>Choices, Content tab</p></figcaption></figure>

* **Filter By**: **Categories**, the default, **Brands**, **Tags**, or any attribute from **Products** -> **Attributes**.
* **Show As**:
  * **Checkboxes**, the default.
  * **Buttons**.
  * **Swatches**, the colors and images of an attribute whose **Type** is **Color / image**. A value without one, and any other source, shows as buttons. See [Swatches](../general-settings/swatches.md#give-values-colors-and-images).
  * **Dropdown**, which picks one value at a time.
* **Match**, for attributes: **Any**, the default, finds products with at least one of the picked values. **All** finds products that have every one. A **Dropdown** has no **Match**.
* **Empty Choices**: what happens to a choice that would find no products. **Dim**, the default, keeps it in its place, grayed out. **Hide** leaves it out. **Rating** and **Availability** always leave empty choices out.

Subcategories are listed under their category. A list longer than ten choices ends with **Show more**.

***

### The Filters Toggle and phones

A **Filters Toggle** in the toolbar shows and hides the filters:

* **On desktop**, it hides and shows them in their column. With **Toggle Action** set to **Off-Canvas**, it opens them in a drawer.
* **On tablets and phones**, the filters always open as a drawer. A button at the bottom says how many products there are.

The **Sidebar** template has a **Filters Toggle**. In a layout without one, the filters stay in their column on phones too, above or below the products. Its settings are on [Product Catalog](README.md#filters-toggle).

<figure><img src="../../../.gitbook/assets/product-filters-phone.png" alt="The filters as a drawer on a phone: two picked categories with Clear all, the list of categories, and a button that reads Show 14 products" width="300"><figcaption><p>The drawer on a phone</p></figcaption></figure>

{% hint style="info" %}
In a layout that has both **Filters** and a **Widget Area**, the Filters Toggle opens the **Filters**.
{% endhint %}

***

### How filtering works

* **Filters add up.** A product has to match every filter that has a pick. Within one filter, any of the picked values will do, unless an attribute's **Match** is **All**.
* **The counts follow.** Each number is what that choice finds together with everything else that's picked.
* **Every result has its own address.** Customers can share it, bookmark it and go back in the browser. The addresses are WooCommerce's own, so links to filtered pages you already have keep working.
* **Sorting and pagination go along.** The order a customer chose is kept, and **Load More** and **Infinite Scroll** add only products that match.
* **An empty result can be undone.** The filters stay in place, and the **No Products** message gets a **Clear all** link.
* **The price moves in steps of 10**, in the slider and in the fields.

#### Where each filter shows

A filter shows only where it has something to offer:

* On a category's page, the **Categories** filter lists its subcategories. On a brand's, tag's or attribute value's page, the filter for that brand, tag or attribute is left out.
* A category, brand or tag page lists only the choices its own products have.
* **Price** shows only where the products have different prices.
* Where the shop page lists categories and no products, there are no filters.

***

### Search engines

Kalium asks search engines not to index filtered pages, with Yoast SEO and Rank Math too. The shop and your category, brand and tag pages are indexed as before. This covers every filtered page of the shop, those of WooCommerce's filter widgets included.

***

### Page caches

The shop and its categories can be cached like any other page. Filtered pages come with counts for the filters and without them for a direct visit, at the same address, so a page cache has to do one of these:

* Leave filtered pages out: the addresses with `filter_`, `rating_filter`, `min_price`, `max_price`, `categories`, `brands` or `tags` after the `?`.
* Keep one copy for each value of the `X-Kalium-Filters` header, as the page's `Vary` header asks.

A cache that does neither still shows the right products, but the filters can lose their counts.

***

### Bots

Some bots request thousands of filter combinations in a row. Kalium keeps what the filters cost your server small:

* **There are no links to follow.** A choice is a button, so a bot finds no addresses of combinations in the page.
* **Counting is for customers.** Counting products is the slow part. A direct visit to a filtered page doesn't count the products of its combination: the numbers come once a customer moves over the filters or opens the drawer.
* **Counting has a limit.** The whole store counts for at most ten seconds of every minute. Past that, the filters work without numbers until the next minute.

Each request is still a page that WordPress builds, with any filters. Only your host, or a service in front of your site such as Cloudflare, can stop the requests themselves. If bots slow your store down, use one or both of these:

{% tabs %}
{% tab title="robots.txt" %}
Well-behaved bots, such as those of the big search engines, follow your site's `robots.txt`. Add these lines with your SEO plugin's `robots.txt` editor, or in the `robots.txt` file in your site's main folder:

```
User-agent: *
Disallow: /*?*filter_
Disallow: /*?*rating_filter=
Disallow: /*?*min_price=
Disallow: /*?*max_price=
Disallow: /*?*categories=
Disallow: /*?*brands=
Disallow: /*?*tags=
```

If the file already has a `User-agent: *` line, add only the **Disallow** lines below it.
{% endtab %}

{% tab title="Cloudflare" %}
A firewall rule also stops the bots that ignore `robots.txt`:

1. In your site's Cloudflare dashboard, open **Security rules**.
2. Click **Create rule**, then **Custom rules**, and give the rule a name.
3. Switch to the expression editor and paste:

```
(http.request.uri.query contains "filter_" or http.request.uri.query contains "rating_filter=" or http.request.uri.query contains "min_price=" or http.request.uri.query contains "max_price=" or http.request.uri.query contains "categories=" or http.request.uri.query contains "brands=" or http.request.uri.query contains "tags=") and not (http.request.uri.path contains "/wp-admin/" or http.request.uri.path contains "/wp-json/")
```

4. Under **Choose action**, pick **Managed Challenge**.
5. Click **Deploy**.

The last part leaves out the dashboard and the editor, which use some of the same words in their addresses. A customer may see Cloudflare's check when they first filter. On another service or at your host, ask for the same rule: challenge or limit the addresses that have these words after the `?`.
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
A page blocked in `robots.txt` or by a firewall is never read, so a search engine doesn't see that it shouldn't index it either. Use these against load, not to take pages out of a search engine that already lists them.
{% endhint %}

***

### WooCommerce's filters and filter plugins

WooCommerce's filter widgets and blocks still work in a **Widget Area**. In a layout, use them or **Filters**, not both: with both, each pick loads the page.

If a filter plugin already filters your shop, leave **Filters** out of the layout, or turn that plugin's filters off.

***

### Common questions

<details>

<summary>A filter doesn't show.</summary>

It has nothing to offer on that page. None of its products has that attribute, brand or rating, they all cost the same, or the page is that brand or tag itself. See [Where each filter shows](#where-each-filter-shows).

Two **Choices** with the same **Filter By** show once, the first of them. A **Choices** whose attribute was deleted shows nothing.

</details>

<details>

<summary>My attribute isn't in Filter By.</summary>

**Filter By** lists the attributes of **Products** -> **Attributes**. An attribute typed in on a single product isn't one of them. Add it there, then pick it on your products.

</details>

<details>

<summary>The filters show no numbers.</summary>

* **Product Count** is off in that filter.
* You opened a link to a filtered page. The numbers come once you move over the filters.
* The store reached its limit of ten seconds of counting in that minute, for example while many bots visited. The numbers are back in the next minute.
* More than 20 values are picked. Those combinations aren't counted.
* A page cache keeps filtered pages. See [Page caches](#page-caches).

</details>

<details>

<summary>Each pick loads the page.</summary>

One of WooCommerce's filter widgets or blocks is in the layout too. Remove it, or the **Widget Area** that holds it. In the Customizer preview the page always loads.

</details>

<details>

<summary>The products change only after a button is clicked.</summary>

**Apply** is set to **With a Button** in **Filters**.

</details>

<details>

<summary>The Swatches show as buttons.</summary>

The attribute's **Type** isn't **Color / image**, or the value has no color or image yet. See [Swatches](../general-settings/swatches.md#give-values-colors-and-images).

</details>

<details>

<summary>The Filters Toggle opens the filters, not my widgets.</summary>

A layout with both gives it the **Filters**. To open the widgets with it, remove **Filters** from the layout.

</details>

***

### For developers

The filters print through `kalium_woocommerce_filters()`, and the picked ones through `kalium_woocommerce_active_filters()`. Both are pluggable functions you can call from a template or override in a child theme. Their arguments match the elements' options, for example `layout`, `apply` and `filters`.

| Filter | What it changes |
| --- | --- |
| `kalium_woocommerce_filter_choices_limit` | How many choices show before **Show more**. 10 by default, 0 for all |
| `kalium_woocommerce_filter_counts_budget` | How many seconds of every minute the store counts products for the filters. 10 by default, 0 for no numbers |
| `kalium_woocommerce_filter_counts` | The numbers themselves, for a store that counts with a search service of its own |
| `kalium_off_canvas_shop_filters_max_viewport_width` | The widest screen, in pixels, on which the filters open as a drawer. 991 by default |
| `woocommerce_price_filter_widget_step` | WooCommerce's own: the step the price moves in, 10 by default |

```php
// Show 20 choices before "Show more".
add_filter( 'kalium_woocommerce_filter_choices_limit', function () {
	return 20;
} );
```

***

### Related pages

{% content-ref url="README.md" %}
[README.md](README.md)
{% endcontent-ref %}

{% content-ref url="../general-settings/swatches.md" %}
[swatches.md](../general-settings/swatches.md)
{% endcontent-ref %}

{% content-ref url="../../../general/sidebars/sidebar-styles.md" %}
[sidebar-styles.md](../../../general/sidebars/sidebar-styles.md)
{% endcontent-ref %}
