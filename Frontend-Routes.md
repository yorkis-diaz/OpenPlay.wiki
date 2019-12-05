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
  * `/login`
  * `/signup`
  * `/logout`
  * `/users/:id`
  * `/users/:id/reservations`
  * `/events/:id`

* /login
  * <SignInForm />

* /signup
  * <SignUpForm />

* /users/:id
  * <ReservationItem />
  * <ProfileDetails />
  * <ReviewItem />
  * <SavedEvents />

* /events/:id
  * `/events/:id/reviews`
  * <ReservationForm />
  * <EventDetails />
  * <ReservationForm />
```