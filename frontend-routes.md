## Frontend Routes

Frontend components are organized as follows:
* `Root`
  + `App`
    - `NavBar`
    - `Main`
    - `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  + `Index`
    - `IndexItem`

* `/login`
  + `SessionForm`

* `/listings`
  + `ListingIndex`
    - `ListingIndexItem`

* `/listings/:listingId`
  + `ListingShow`
    - `ListingPhotos`
      - `ListingPhotosItem`
    - `ListingInfo`
      - `Amenities`
        - `AmenitiesItem`
    - `CreateBookingForm`
    - `ListingAvailability`
    - `ListingReview`
      - `ListingReviewItem`
    - `Map`


* `/search`
  + `SearchMain`
    - `SearchListings`
      - `SearchListingsItem`
    - `Map`

* `/users/:userId`
  + `UserProfile`
    - `UserProfileInfo`
    - `UserBookingInfo`
      - `UserBookingInfoItem`






