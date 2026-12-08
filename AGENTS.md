# MageSuite_BuyboxRelatedProducts

## Overview

- Module: `MageSuite_BuyboxRelatedProducts`
- Namespace: `MageSuite\BuyboxRelatedProducts`
- Package: `creativestyle/magesuite-buybox-related-products`
- GitLab repo: `magesuite/buybox-related-products`
- Project: reusable MageSuite module
- Depends on (none declared in `etc/module.xml`):
  - `Magento_Catalog`: the parent block `\Magento\Catalog\Block\Product\ProductList\Related`, the `relatedProducts` JS widget and the `catalog_product_view` layout
  - `Magento_Eav`: the data patch and the boolean source model
  - theme-creativeshop (frontend only): styles in `src/components/buybox/related-products.scss` and the `cs-buybox__section` markup

## Summary

Shows a product's related products inside the PDP buybox, below the add-to-cart form, as a compact list with "add to cart" checkboxes and a "select all" button, so the related items are added to the cart together with the main product. Display is switched per product and store view by the boolean EAV attribute `include_related_products_in_buybox`. Headline, item limit and the visibility of checkboxes, select-all and add-to-cart buttons are set through layout block arguments.

## Features

### 1. Related products in the buybox

- Entry: `view/frontend/layout/catalog_product_view.xml`, block `product.info.buybox.related` (`Block/RelatedProductsBuybox.php`, template `view/frontend/templates/product/view/buybox-related.phtml`) in the new container `product.info.main.section.afterform`, moved after `product.info.main.section.form`
- DB: product attribute `include_related_products_in_buybox` (int, boolean, store scope, default `0`), added by `Setup/Patch/Data/AddIncludeRelatedProductsInBuyboxAttribute.php` to the `General` group of every attribute set
- Logic:
  - `canDisplayRelatedProductsSection()` returns the attribute value; with `0` the template outputs nothing at all, so the container renders no empty wrapper (MGS-5167)
  - items come from the parent `Related` block (product's related links, saleable, visible)
  - layout arguments: `headline`, `subheadline`, `items_limit` (`0` = no limit, applied by the `relatedProducts` JS through `data-limit`), `show_select_all`, `show_addtocart_button`, `addtocart_button_label`, `show_checkbox`, `checkbox_label`
  - checkboxes post `related_products[]` with the main add-to-cart form; only for simple, saleable items without required options
  - image id `related_products_buybox_list` (72x90 thumbnail) is defined in the module's `etc/view.xml`
- Gotchas:
  - items are rendered with `style="display: none;"` and shown by Magento's `relatedProducts` widget; without JS the list stays hidden
  - extension points for the theme: child blocks `buybox.related.after.image`, `buybox.related.additional.product.details`, `buybox.related.after.price`, `buybox.related.atc.icon`, `buybox.related.in.stock.icon`, `buybox.related.out.of.stock.icon`, `addto`
  - `magesuite-magefan-facebook-pixel` lists `Block/RelatedProductsBuybox` in its `skippableTypes` (etc/di.xml); renaming the class breaks that

## Known inaccuracies

- `etc/module.xml` declares no `<sequence>` although the module depends on `Magento_Catalog` and `Magento_Eav`
- commits for MGS-5167 (empty buybox space) are labelled `[MGS-5153]`, a ticket about Content Constructor CSS bundling
- `README.md` holds only a Confluence link

## Tests

- None
