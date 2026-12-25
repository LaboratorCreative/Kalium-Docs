---
description: >-
  Let visitors narrow a Posts List by category, tag or another taxonomy,
  without loading the page.
---

# Taxonomy Filter Block

The **Taxonomy Filter** block lists the terms of a taxonomy, such as your categories, as links. A click narrows a [Posts List](posts-list.md) on the same page to that term.

An archive's own filter is an element of its layout. See [Taxonomy Filter](../../post-types/post-features/taxonomy-filter.md).

### Add a filter to a list

1. Edit the page that has the **Posts List**.
2. Click the **+** button and add **Taxonomy Filter** from the **Kalium** category. It can stand above, below or beside the list, in a column too.
3. With one list on the page, the filter connects to it. With several, choose the **List** in the **Connection** panel.
4. Choose the **Taxonomy**.
5. Save the page.

<figure><img src="../../.gitbook/assets/taxonomy-filter-block.png" alt="A selected Taxonomy Filter in the editor, with a dashed outline labeled Connected list: Books around the list below it and the Connection and Display panels in the sidebar"><figcaption><p>A filter and the list it narrows</p></figcaption></figure>

On the page, the posts change in place. The address changes with them, so a filtered list can be shared, and the browser's Back button steps through the terms picked.

### Options

In the **Connection** panel:

* **List** and **Taxonomy**.
* **Other Filters**: **Keep** (the default) combines this filter with the list's other ones. **Reset** clears them on a click.

In the **Display** panel:

* **Label**: text before the terms.
* **Style**: **Plain**, **Animated** (the default) or **Buttons**.
* **Direction** and **Alignment**.
* **Show All**: a link first that clears the filter, on by default, with **Show All Text**.
* **Child Terms**, for a taxonomy with levels: a term with children opens their list. On by default.
* **Post Count**: the number of posts beside each term, off by default, with a **Count Style**.

The filter offers the terms the list's posts are in, and counts those posts. A term that would show nothing is left out.

### When a filter doesn't work

* **The filter is missing on the page.** Its list was removed or renamed, or is on another page. Select the filter in the editor: it says what is missing.
* **It narrows the wrong list.** Two lists share a name, as after copying one. Select the second list and click **Rename** in the notice.
* **A synced pattern with a list and its filter is on the page twice.** Both filters narrow the first list. Detach one of the patterns, then rename its list.

A list's name is in its **Advanced** panel, as **List name**. Rename it there and its filters follow.
