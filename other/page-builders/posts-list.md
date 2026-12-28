---
description: >-
  Show blog posts, products, pages or a custom post type on any page, as a grid
  or a carousel, with pages of posts and filters visitors can use.
---

# Posts List

The **Posts List** block shows posts of one type on any page: the latest from your blog, products on sale, coming events. Each post shows in a card you pick, the same cards you design in the Customizer.

<figure><img src="../../.gitbook/assets/posts-list-filter-pagination.png" alt="Six books in three columns, with a filter by format and its counts above them and page numbers below"><figcaption><p>A posts list with a filter and pagination</p></figcaption></figure>

It's for regular pages. The blog, the shop and a post type's archive have a layout of their own in the Customizer. See [Archive Page](../../post-types/blog/archive-page.md) and [Product Catalog](../../post-types/woocommerce/product-catalog/README.md).

New to the block? [Build a Page with Posts Lists](https://kaliumtheme.com/docs/tutorials/build-a-page-with-posts-lists/) walks through it with pictures.

### Add a posts list

1. Edit a page, click the **+** button and add **Posts List** from the **Kalium** category.
2. Click what the list shows, such as **Blog Posts** or **Products**.
3. Click a card.
4. Save the page.

<figure><img src="../../.gitbook/assets/posts-list-cards.png" alt="The second step of the Posts List block, with the blog archive card first, the ready-made cards, your templates and the Back link"><figcaption><p>Pick a card for the posts</p></figcaption></figure>

**Archive card** is the card the type's own archive uses. Change that one in the Customizer and the list follows. The other cards are the **Ready-made cards** and **Your templates**, the ones you saved in the builder. Products offer **Grid cards**, and **List cards** that show one product per row.

The posts in the editor are a preview, so their links do nothing there.

### Choose the posts

In the **Query** panel:

* **Source**: **Query** (the default) shows the posts of the type. **Related to the current post** shows posts that share terms with the one being viewed, and nothing on any other page. **Hand-picked** shows the ones you choose, in the order you pick them.
* **Number of posts**: 1 to 100. It starts at 6, and at 8 for products.
* **Offset**: how many posts to skip from the start. It shows for the **Query** source.
* **Order**: **Newest first** is the default. Products also have **Price low to high**, **Price high to low**, **Best selling** and **Top rated**. **Random** changes the order once a day. **Custom field** orders by a field's value and leaves out posts without it.

The **Filters** panel, shown for the **Query** source, narrows the posts. **Categories**, **Tags** and **Exclude current post** show from the start. Products show **Product categories** and **Product tags**, and a custom post type its first two taxonomies.

<figure><img src="../../.gitbook/assets/posts-list-query-filters.png" alt="The Query panel with Number of posts and Offset side by side, and the Filters panel below it with Categories, Tags and Exclude current post" width="280"><figcaption><p>Offset beside the number of posts, and the filters that show from the start</p></figcaption></figure>

The other filters are in the menu of the panel, the three dots. Click one to add it. Click it again to remove it, which clears it.

| Filter | What it does |
| --- | --- |
| **Categories**, **Tags** and the type's other taxonomies | **Is any of**, **Is all of** or **Is none of** the terms you pick. Once you pick a category, **Include child terms** (on by default) counts its subcategories too |
| **Exclude current post** | Leaves out the post the list is on. On by default |
| **Exclude posts** | Leaves out the posts you pick |
| **Author**, **Search words** | Posts by an author, or with the words |
| **Published** | The last 7, 30 or 90 days, the last 12 months, or between two dates |
| **Parent** | The children of one page, or of the current page |
| **Sticky posts** | Blog posts only: **First**, **Only sticky posts** or **Left out** |
| **Skip posts shown above** | Leaves out posts that lists higher on the page already show, except lists with pagination or a filter |
| **Custom field** | A field's name, a **Condition** and a **Value** |
| **On sale**, **Featured**, **In stock only**, **Price** | Products only |

Drafts, private posts and posts with a password never show. Products hidden from the shop stay hidden too.

#### Show coming events

A date in a custom field can be compared with words, so the list stays current:

1. In **Filters**, add **Custom field** and type the field's name.
2. Set **Condition** to **Greater than**, **Read as** to **Date** and **Value** to `today`.
3. In **Query**, set **Order** to **Custom field**, type the same name in **Order by field** and set **Read as** to **Date**.

### Layout

* **View**: **Grid** or **Carousel**.
* **Columns** (per device), named **Slides to Show** for a carousel. A tablet left unset shows up to 2 and a phone 1.
* **Gap** (per device): the space between cards.
* **Masonry**, for a grid of any card but a list card: **Off** (the default), **Automatic** or **Pattern**. **Automatic** packs cards of different heights into the columns, and **Image Size** below it can replace the size and shape of the image in the card: **Medium**, **Large** and **Full Size** show each image whole, so the cards differ in height. It starts on **Same as the Card**. **Pattern** shows the posts in tiles of different sizes.

A carousel has the **Navigation** and **Motion** panels of [the Carousel block](block-editor.md).

### Show posts in tiles of different sizes

A pattern gives some posts a large tile and others a small one, and the tiles together fill the grid with no empty space.

<figure><img src="../../.gitbook/assets/posts-list-pattern.jpg" alt="Eight blog posts in two rounds of one pattern: a large tile, two small ones and a wide one below them, each filled by the post's photo with its title on it"><figcaption><p>Eight posts in the Feature pattern</p></figcaption></figure>

1. In the **Layout** panel, set **Masonry** to **Pattern**.
2. Click a pattern: **Feature**, **Zigzag**, **Large and Two**, **Hero**, **Magazine**, **Tall Side**, **Towers** or **Mosaic**. It repeats for as many posts as the list has.
3. The line below says how many posts complete the pattern. With another number, the last posts fill even rows. Click the button under it, such as **Show 8 Posts**, to complete the pattern.

**Tile Shape** is the shape of a small tile a quarter of the grid wide: **Square (1:1)** (the default), **4:3**, **3:2**, **4:5** or **Custom**. A wider shape makes the whole pattern lower. **Gap** is the space between the tiles, and **Columns** is hidden.

A card with its text on the image, such as **Venice**, fills each tile with the photo. With text below the image, a tile grows when the text needs more room. A card with the image beside the text, such as **Oslo**, needs wide tiles.

#### Make your own pattern

Click **Custom**. It starts from the pattern you had, drawn as a small map under **Tiles**.

<figure><img src="../../.gitbook/assets/posts-list-pattern-settings.png" alt="The Masonry setting on Pattern, the pattern pictures with Custom selected, and the map of four tiles with its buttons above and the width and height of the fourth below" width="279"><figcaption><p>A custom pattern with its fourth tile selected</p></figcaption></figure>

* Click a tile to select it, then set its **Width**, from 1/4 to **Full**, and its **Height**: **Small**, **Medium** or **Large**.
* Click the selected tile again to go to the next width. Option-click a tile (Alt-click on Windows) to go to its next height.
* The buttons above the map move the tile earlier or later, duplicate it or remove it.
* **Add Tile** adds one, up to 24.
* Dashes on the map mark a space no tile fills. Change the size of a tile or add another.

#### Tablets and phones

A tablet shows the desktop's pattern, and a phone one post per row. To give either a pattern of its own, switch the editor's preview to **Tablet** or **Mobile** and pick one.

### Pages of posts

In the **Pagination** panel, set **Type** to **Numbers** or **Load More**. With **Load More**, **Infinite Scroll** loads the next posts as the page scrolls. The colors are on the **Styles** tab.

The posts change without loading the page, and the page's address says which page of the list shows. Pagination needs a grid and the **Query** source.

**View All Link** puts a button below the list, such as one to your blog page.

### Change the type or the card

In the **Content** panel, **Change** picks another type and **Replace** another card. A new type keeps your layout and every setting it has too. A message names what was removed, and one Undo brings it back.

### Turn a Blog Posts block into a list

**Blog Posts** is no longer in the inserter. The blocks already on your pages keep working. To turn one into a Posts List, select it, click its icon on the toolbar and choose **Posts List** under **Transform to**. Its card, layout and query come along.

A Posts List counts sticky posts in its number of posts, and shows 100 posts at most where the block had **Show All Posts**.

### For developers

`kalium_posts_list()` prints a list from a template. It's pluggable, and its arguments are the block's settings:

```php
kalium_posts_list( [
	'post_type' => 'event',
	'columns'   => [ 'desktop' => 3 ],
	'query'     => [ 'postsPerPage' => 9 ],
] );
```

`pattern` takes the name of a ready pattern, such as `large-and-two`, or tiles by their width in 12 columns and their height:

```php
kalium_posts_list( [
	'post_type' => 'post',
	'pattern'   => [
		'tiles' => [
			[ 'width' => 8, 'height' => 'large' ],
			[ 'width' => 4, 'height' => 'small' ],
			[ 'width' => 4, 'height' => 'small' ],
		],
		'ratio' => '4/3',
	],
] );
```

The `kalium_posts_list_query_vars` filter changes the query of every list, and `kalium_posts_list_query_vars_{name}` that of one, by its **List name**:

```php
add_filter( 'kalium_posts_list_query_vars_news', function ( $query_vars ) {
	$query_vars['author__not_in'] = [ 3 ];

	return $query_vars;
} );
```

`kalium_posts_list_post_types` filters the types a list can show. After a visitor pages or filters a list, its element dispatches `kaliumListUpdated`, which bubbles.

Next, let visitors narrow the list:

{% content-ref url="taxonomy-filter-block.md" %}
[taxonomy-filter-block.md](taxonomy-filter-block.md)
{% endcontent-ref %}
