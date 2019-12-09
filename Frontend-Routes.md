# Frontend Rouutes

The main structure of our app
* #### `Root`
  * `App`
     * `Main Header`
     * `NavBar`
     * `Main Content`   
     * `Main Footer` 

Content within `Main Content`
```javascript
*  / 
  * <SearchBarForm />
  * <RecentEvents />
  * <RecentEvents />
  * <EventIndexContainer />

* /search
  "List View"
     * <EventItems />
     * <FiltersComponent />
  "Map View"
     * <MapComponent />
     * <EventItems />
     * <FiltersComponent />


* /login
  * <SignInForm />

* /signup
  * <SignUpForm />

* /users/:id
  * <ReservationItems />
  * <ProfileDetails />
  * <ReviewItems />
  * <SavedEvents />

* /events/:id
  * <ReviewItems />
  * <ReservationForm />
  * <EventDetails />
      * <MapComponent />
      * <PhotosComponent />
      * <DisplayInfoComponent />
```