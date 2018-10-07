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
* `/signup`
  * `SessionForm`
* `/biz`
  * `HeaderContainer`
    * `HeaderIndex`
      * `HeaderBizInfo`
      * `HeaderInteractiveBar`
  * `MapIndex`
  * `PhotosIndex`
  * `ReviewsContainer`
    * `ReviewsIndex`
      * `ReviewerInfo`
      * `ReviewContent`
* `/search`
  * `SearchFiltersContainer`
    * `SearchFiltersIndex`
  * `BizContainer`
    * `BizIndex`
      * `BizIndexItems`
  * `MapIndex`
* `/writeareview`
  * `ReviewsContainer`
    * `ReviewIndex`
* `/profile`
  * `ProfileContainer`
    * `ProfileIndex`
      * `ProfileInfo`
      * `ProfileEditInfo`
      * `ProfileSideBar`
      * `ProfileNewsFeed`
  




