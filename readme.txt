=== HDWebmobile Product Filters ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: product filter, shop filter, ajax filter, price filter, attribute filter
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.1
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Filter the shop by attribute, price, category, stock status and rating, with every filter applied through the WordPress and WooCommerce query APIs.

== Description ==

HDWebmobile Product Filters adds a filter panel to your shop and product-category pages. Shoppers narrow the product grid by price range, product category, product attributes (colour, size and so on), stock status, on-sale, and minimum rating. With JavaScript enabled the grid updates without a full page reload; with it disabled the same filters still work as ordinary links.

= Key Features =
* Filter by price range, category, product attributes, stock status, on sale, and minimum rating
* Choose which filters to show, from **WooCommerce > HDWebmobile > Product Filters**
* Grid updates without a page reload when JavaScript is available; degrades to plain link-based filtering when it is not
* Automatic placement above the shop grid, or the `[hdpf_filters]` shortcode anywhere
* Respects the current sort order, search term and pagination
* Works on the classic shop template and block-based shop/archive templates

= Technical & Security Highlights =
* **Built on WooCommerce's product query.** Filters become standard WordPress query arguments. The plugin never writes its own database queries.
* **Every value checked.** Categories and attributes must exist, prices are numbers, and stock status and rating come from fixed lists.
* **Read-only.** Filters never change anything on your site.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Filters the main shop / product-category / product-tag / product archive query only; it does not filter arbitrary custom product grids elsewhere on the page
* No filter result counts per option in this version
* Attribute filters cover global product attributes (the `pa_*` taxonomies), not per-product custom attributes

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-product-filters/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-product-filters/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-product-filters` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Product Filters** to choose which filters to show.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
It does not change the Cart or Checkout, so it works with either.

= Will it work with my theme? =
It works on the classic shop template and on block-based shop and archive templates.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Pick your filters =
On the Product Filters tab, tick the filters you want (price, category, attributes, stock, on sale, rating) and choose whether the panel is placed automatically above the shop grid.

= 2. Customers filter the shop =
The panel appears on the shop and product-category pages. Selecting options narrows the grid; the "Clear" link removes all filters. The current URL always reflects the active filters, so a filtered view can be bookmarked or shared.

== Screenshots ==

1. The filter panel on the shop page.
2. The Product Filters settings tab under WooCommerce > HDWebmobile.

== Changelog ==

= 1.0.1 =
* Change: the filter panel added above the shop now starts closed behind a Filters link, so products are visible straight away. It opens by itself when a filter is active. The hdpf_collapse_filters filter keeps it always open.

= 1.0.0 =
* Initial release: price / category / attribute / stock / on-sale / rating filters applied entirely through WP_Query, with a no-reload progressive enhancement.

== Upgrade Notice ==

= 1.0.1 =
The shop filter panel now starts closed so products stay in view.
