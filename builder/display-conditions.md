---
description: >-
  The rules that decide where a template part, a view, a custom header or
  footer, a sidebar style or a builder element shows, with every group and
  choice.
---

# Display Conditions

A display condition is a rule such as "on the front page" or "for logged-in visitors". Kalium uses one rule editor everywhere something shows on some pages only, so what you learn here works in all of these places.

### Where you'll find it

| Feature | Where the rules are | With no conditions |
| --- | --- | --- |
| [Template part](../template-parts/what-are-template-parts.md): section, header, footer, page, popup | **Display Conditions** in the part's settings sidebar | Shows nowhere |
| [Snippet](../template-parts/creating-template-parts/code-snippets/README.md) | **Execute Conditions** in the snippet's settings sidebar | Runs wherever its scope allows |
| [View](views.md) | **Display Conditions** in the view's settings | Shows nowhere |
| [Custom header](../general/header/custom-headers.md) or [custom footer](../general/footer/custom-footers.md) | **Display Conditions** in its settings | Shows nowhere |
| [Sidebar style](../general/sidebars/sidebar-styles.md) | **Display Conditions** in the style's settings | Applies nowhere |
| [Transparent Header](../general/header/transparent-header.md) | **Display Conditions** under **Transparent Header** | Transparent nowhere |
| [Builder element](element-settings.md) | **Show When** on the element's **Advanced** tab | Always shows |

A section placed at **Size Guide** is the one template part that works without conditions: it's the [size guide](../post-types/woocommerce/general-settings/size-guide.md) of every product no other guide matches.

### Build a rule

1. Click **Add Condition**. The new condition reads **General Page** -> **Is** -> **Entire Site**, which is every page.\
   ![](../.gitbook/assets/conditions.jpg)
2. In the first field, choose a group, for example **Singular Content**.\
   ![](../.gitbook/assets/conditions-1.jpg)
3. In the second field, choose the operator: **Is** or **Is Not**.
4. In the third field, choose what to match, for example **Single Page**.
5. If the choice asks for more, such as which pages, fill in the fields that appear below it. Left empty, most of them mean "any".
6. Save.

{% hint style="warning" %}
Screenshot needed: any template part's Display Conditions panel with one finished condition, Singular Content -> Is -> Single Page, and the page picker below it holding one page. Show: the whole condition with its three fields and the picker. Crop out the rest of the sidebar. Caption: "A condition that matches one page".
{% endhint %}

### Join conditions with AND and OR

Every condition after the first has an **OR** / **AND** toggle above it. **OR** is the default.

<div align="left"><figure><img src="../.gitbook/assets/logical-conditions.jpg" alt="" width="112"><figcaption></figcaption></figure></div>

* **AND**: this condition and the one above it must both match. *Cart Page AND Logged In.*
* **OR**: this condition starts a new alternative, and one matching alternative is enough. *Front Page OR Blog Page.*

Conditions joined by **AND** form a run that has to match as a whole, and each **OR** starts the next run. Four conditions joined AND, OR, AND read as "(1 and 2) or (3 and 4)".

### Operators

**Is** matches the target. **Is Not** matches everything else. Pick several items in one condition, three categories for example, and the condition asks whether the page is any of them, so **Is Not** excludes all three.

Some choices offer more, once you've picked them in the third field:

| Choices | Operators |
| --- | --- |
| What a post or product has: **Featured Image**, **Term**, **Category** and the like | **Has**, **Has Not** |
| Numbers: **Price**, **Comments**, **Results Found** and the like | **At Least**, **At Most**, **More Than**, **Less Than** |
| **Specific Date**, **Specific Time** | **Before**, **After**, **On or Before**, **On or After** |
| **Meta**, **URL Query String**, **Referrer URL** | **Starts With**, **Ends With**, **Matches Regex**, **Not Matches Regex** |
| **Meta** | The number operators, and **Has a Value** and **Has No Value**, which need only the meta key |

### The ten groups

The tabs follow the order of the first field. **Current Product** is listed while WooCommerce is active.

{% tabs %}
{% tab title="General Page" %}
| **General Page** | **Where it applies** |
| --- | --- |
| Entire Site | Every page of your site |
| Front Page | The homepage |
| Blog Page | The page that lists your latest posts |
| 404 Error Page | The "Page Not Found" screen |
| Search Page | Search results pages |
| Any Single Entry | Any single post, page, portfolio item, product or other entry. **Is Not** matches every other page: archives, the search page, the 404 page |
| Maintenance Mode Page | The maintenance page, while Maintenance Mode is on |
{% endtab %}

{% tab title="Archive" %}
| **Archive** | **Where it applies** |
| --- | --- |
| Blog Archive | The blog page and the blog's category, tag, date and author archives |
| Date Archive | Archives by day, month or year |
| Author Archive | Pages listing posts by an author |
| Custom Post Type Archive | The archive of a post type you choose, for example Portfolio or Products |
| First Page | The first page of the blog, an archive or search results. **Is Not** matches page 2 and on |
| Results Found | How many entries the whole list has, on all its pages. For example, **At Most** 3 |
| Filtered Shop | The shop, or a product category, tag or brand, while an attribute, price or rating filter is on. With Kalium's [Product Filters](../post-types/woocommerce/product-catalog/product-filters.md), a category, brand, tag or availability filter counts too. Listed while WooCommerce is active |

**First Page** and **Results Found** match only on the blog, archives and search results, and **Filtered Shop** only on the shop and its archives. Anywhere else they don't match, with either operator.
{% endtab %}

{% tab title="Taxonomy" %}
| **Taxonomy** | **Where it applies** |
| --- | --- |
| Category Archive | Blog category archives. Choose categories, or leave the field empty for any |
| Tag Archive | Blog tag archives. Choose tags, or leave the field empty for any |
| Custom Taxonomy Archive | Choose a taxonomy, such as Product Categories or Portfolio Categories, then the terms, or leave them empty for any |
{% endtab %}

{% tab title="Singular Content" %}
| **Singular Content** | **Where it applies** |
| --- | --- |
| Single Post | Single blog posts. Choose posts, or leave the field empty for any |
| Single Page | Single pages. Choose pages, or leave the field empty for any |
| Custom Post Type Single | Choose a post type, for example Portfolio or Products, then entries, or leave them empty for any |
| Attachment | Media attachment pages |
| Child of Page | Pages under the ones you choose, at any depth. Leave the field empty for any page that has a parent |

Singular Content matches only on a single entry. On an archive it doesn't match with either operator, so **Single Page** **Is Not** "Contact" leaves out the blog's archive too. For "every page that isn't a single entry", use **General Page** -> **Is Not** -> **Any Single Entry**.
{% endtab %}

{% tab title="Current Post" %}
| **Media** | **Where it applies** |
| --- | --- |
| Featured Image | Whether the current post has a featured image |
| Featured Video | Whether it has a featured video |
| Featured Slider | Whether it has a featured slider |

| **Post** | **Where it applies** |
| --- | --- |
| Type | The post type of the current post |
| Meta | A custom field (meta key and value) on the current post |
| ID | A specific post ID |
| Format | The post format |
| Status | The post status |
| Author | The post's author |
| Term | A taxonomy term on the current post. A term also matches its child terms |
| Sticky | Whether the post is sticky |
| Excerpt | Whether the post has an excerpt written for it |
| Position in List | The post's place on the page of the list it shows in, counted from 1 |

| **Activity** | **Where it applies** |
| --- | --- |
| Published in the Last | Whether the post was published within the number of days you set |
| Updated in the Last | Whether the post was changed within the number of days you set |
| Comments | How many comments the post has |

Current Post reads the post being shown at that moment. On a single post that's the page's own entry. Inside a list it's each card's post, so an element in a card with **Current Post** -> **Is** -> **Sticky** shows on sticky posts' cards only, while Singular Content still tests the page.

**Position in List** starts at 1 again on every page of a list. To reach only the blog's first post, join it with **AND** **Archive** -> **Is** -> **First Page**.
{% endtab %}

{% tab title="Current Product" %}
| **Stock** | **Where it applies** |
| --- | --- |
| In Stock | Products in stock. Those on backorder don't count |
| Out of Stock | Products out of stock |
| On Backorder | Products on backorder |
| Low in Stock | Products whose quantity is down to their **Low stock threshold**. A product without its own takes the one in **WooCommerce** -> **Settings** -> **Products** -> **Inventory** |
| Stock Quantity | How many are in stock |

| **Price** | **Where it applies** |
| --- | --- |
| On Sale | Products on sale |
| Discount | How much the price is reduced, in percent |
| Price | The price as your shop shows it. For a variable product, its lowest |

| **Product** | **Where it applies** |
| --- | --- |
| Featured | Products marked as featured |
| Published in the Last | Products published within the number of days you set |
| Type | Simple, grouped, external, variable, virtual or downloadable products |
| Category, Tag, Brand, Shipping Class | Products with the ones you choose, or leave the field empty for any. A category also matches the products of its subcategories |
| Attribute | Products with an attribute, for example Size. Choose its values, or leave the field empty for any value |

| **Popularity** | **Where it applies** |
| --- | --- |
| Rating | The average rating of a product that has been rated |
| Reviews | How many reviews the product has |
| Total Sales | How many were sold |

Current Product reads the product being shown at that moment: each product of a list, or the page's own on a product page. Where there's no product, such as in the header of the shop page, its conditions don't match with either operator.

* **Stock Quantity** and **Low in Stock** need **Stock management** on in the product's **Inventory** tab. For a variable product, they add up its variations.
* The conditions read the whole product, not the variation a shopper picks.

For example, a **Text** element in the [product card](../post-types/woocommerce/product-catalog/product-card.md) can say *Only a few left* on products low in stock.
{% endtab %}

{% tab title="User" %}
| **User** | **Where it applies** |
| --- | --- |
| Logged In | Visitors who are logged in |
| Logged Out | Visitors who are not logged in |
| User Role | Logged-in users with a role you choose, such as Administrator, Editor, Subscriber or Customer |

**User Role** never matches a logged-out visitor, with either operator. **User Role** -> **Is Not** -> **Administrator** means "logged in, and not an administrator". To include logged-out visitors, add **OR** **User** -> **Is** -> **Logged Out**.
{% endtab %}

{% tab title="WooCommerce" %}
| **WooCommerce** | **Where it applies** |
| --- | --- |
| Product Page | Single product pages |
| Shop Archive | The main shop page |
| Product Category Archive | Product category archives. Choose categories, or leave the field empty for any |
| Product Tag Archive | Product tag archives. Choose tags, or leave the field empty for any |
| Cart Page | The cart page |
| Checkout Page | The checkout page, and the order received page after it |
| Order Received Page | The page a customer sees once the order is placed |
| My Account Page | The customer account area |

**Product Category Archive** and **Product Tag Archive** match the pages that list products. For the products themselves, use **Current Product** -> **Has** -> **Category** or **Tag**.

The group is listed without WooCommerce too, but its conditions then match nothing, with either operator. **Cart Page** **Is Not** would hide the part everywhere.
{% endtab %}

{% tab title="Date & Time" %}
| **Date & Time** | **Where it applies** |
| --- | --- |
| Specific Date | Compares today with the date you pick. **Is** for that day only, or **Before**, **After**, **On or Before** and **On or After** for a range |
| Specific Time | Compares the time of day with the time you set. Use **Before** and **After**: **Is** matches that exact minute only |
| Specific Days | The weekdays you choose, for example Saturday and Sunday |

Dates and times use your site's timezone from **Settings** -> **General**.
{% endtab %}

{% tab title="Custom Condition" %}
| **Custom Condition** | **Where it applies** |
| --- | --- |
| PHP Callback | Enter the name of a PHP function. The condition matches when it returns true |
| URL Query String | A query key and value in the page address, for example `utm_campaign` and `summer` for `?utm_campaign=summer` |
| Referrer URL | The address of the page or site the visitor came from |
{% endtab %}
{% endtabs %}

A condition that reads **This condition is not available** needs a plugin that's off, or names something that's gone, such as a post type. It stays saved as you set it. Turn the plugin back on, or remove the condition.

### When two things match the same page

* Sections and popups don't compete. Every matching section prints, and every matching popup can open.
* Header, Footer and Page template parts do: one shows, and there's no setting for which. Give each its own pages.
* Views, custom headers, custom footers and sidebar styles go by the order of their list, which you can drag. [Views](views.md) explains which one wins.
