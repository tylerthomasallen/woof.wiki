# Frontend Routes

Our components are organized as follows:

* `Root`
  * `App`
     * `NavBar`
     * (main component goes here)
     * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/dogs/:dogId`
  * `HeaderContainer`
    * `HeaderIndex`
      * `HeaderDogInfo`
      * `HeaderInteractiveBar`
  * `MapIndex`
  * `PhotosIndex`
  * `ReviewsContainer`
    * `ReviewsIndex`
      * `ReviewerInfo`
      * `ReviewContent`
* `/search/:dogInput/:locationInput`
  * `SearchFiltersContainer`
    * `SearchFiltersIndex`
  * `DogContainer`
    * `DogIndex`
      * `DogIndexItems`
  * `MapIndex`
* `/writeareview/:dogId`
  * `ReviewsContainer`
    * `ReviewIndex`
  




