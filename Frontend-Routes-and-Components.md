## Components:
* `Root`
     * `App`
       * `NavBar`
       * `MainComponent`
       * `Footer`


***
## Routes:

* `/`
* `/items/{searchInput}`
  * `SearchProduct`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/feed`
   * `ItemIndex`
* `/users/:userId`
   * `UserInfo`
   * `ProfileComponent`
   * `CartComponent`
* `/items/:itemId`
   * `ItemDetails`
   * `ItemIndex`
   * `ReviewIndex`
* `/reviews/:reviewId/edit`
   * `ReviewForm`
* `/carts/:cartId`
   * `CartShow`