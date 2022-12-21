# Frontend Routes

* `/`
    * `splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/search`
    * `LessonDatesIndex`
        * `LessonDatesIndexItem`
* `/search/locations`
    * `LocationsIndex`
        * `LocationsIndexItem`
* `/lessons/location/:locationId`
    * `LocationShow`
        * `LessonDatesIndex`
        * `ReviewsIndex`
* `/settings/account`
    * `UserShow`
* `/profile/upcoming`
    * `ReservationsIndex`
* `/profile/past`
    * `ReservationsIndex`
* `/profile/favorites`
    * `FavoritesIndex`
* `/profile/reviews`
    * `ReviewsIndex`
