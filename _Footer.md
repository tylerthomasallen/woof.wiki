# Frontend Routes

Our components are organized as follows:

* `Root`
  * `App`
     * NavBar
     * (main component goes here)
     * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/biz`
  * `HeaderContainer`
    * `HeaderIndex`
      * `HeaderBizInfo`
        * `HeaderBizInfo-title`
        * `HeaderBizInfo-reviews`
        * `HeaderBizInfo-categories`
      * `HeaderInteractiveBar`
        * `HeaderInteractiveBar-add-review`
        * `HeaderInteractiveBar-photo-share-save`
  * `map`
  * `photos`
  * `ReviewsContainer`
    * `ReviewerInfo`
    * `ReviewContent`



