# Frontend Routes
Our components are organized as follows:
* `Root`
    * `App`
        * `Navbar`
        * (main component goes here)
        * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`

* `/`
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/shops`
    * `ShopsIndex`
    * `ShopIndexItem`
* `/shops/:shopId/products`
    * `ProductsIndex`
    * `ProductIndexItem`
* `/shops/:shopId/products/new`
    * `ProductForm`
* `/shops/:shopId/products/:productId`
    * `ProductShow`
* `/shops/:shopId/products/:productId/edit`
    * `ProductForm`
* `/shops/:shopId/products/:productId/review/new`
    * `ReviewForm`
* `/shops/:shopId/products/:productId/review/:id/edit`
    * `ReviewForm`
* `/shops/:shopId/products/:productId/reviews`
    * `ReviewIndex`
* `/carts/new`
    * `CartForm`
* `/carts/:id/edit`
    * `CartForm`
* `/carts`
    * `CartsIndex`
    * `CartsIndexItem`
