```javascript
{
  entities: {
      events: {
          1: {
              id: 1,
              name: "Volley Tournament",
              info: "Teams of two compete to end top prices",
              lat: 40.735091,
              lng: -73.990801
              event_city: "New York City",
              state: "New York",
              event_zipcode: "10003",
              type: "Volleyball",
              participation_open_time: 09:00:00
              participation_close_time: 05:00:00
              event_duration: 1.00
              start_time: 02:00:00,
              phone: "212-222-2200", 
              skill_level: "Beginners",
              rating: 4,
              address: "E 10th Street",
              capacity: 12,
              cost: 20
          },
          2: {
              id: 2,
              name: "Yu-Gi-Oh Tournament",
              info: "Players compete with each other for a chance at the top prices",
              lat: 34.164000,
              lng: -118.130781
              event_city: "Pasadena",
              state: "California",
              event_zipcode: "91104",
              type: "Trading Card",
              participation_open_time: 10:00:00
              participation_close_time: 10:00:00
              event_duration: 4.00
              start_time: 12: 00: 00,
              phone: "626-000-000",
              skill_level: "Advanced",
              rating: 4.5,
              address: "E Villa Street",
              capacity: 24,
              cost: 10
          }
      },
      reservations: {
          1: {
              id: 1,
              time: 04:00:00, 
              num_participants: 1,
              date: 2019-12-22,
              participant_id: 2,
              event_id: 2
          },
          2: {
              id: 2,
              time: 03:00:00,
              num_participants: 3,
              date: 2019-12-22,
              participant_id: 1,
              event_id: 1
          }
      },
      users: {
          1: {
              id: 1,
              email: "jolly@gmail.com",
              firstname: "Eric",
              lastname: "Mac",
          },
          2: {
              id: 2,
              email: "happy@gmail.com",
              firstname: "Hall",
              lastname: "Tent",
          },
          3: {
              id: 3,
              email: "skip@gmail.com",
              firstname: "Skip",
              lastname: "Sall",
          },
      },
      reviews: {
          1: {
              id: 1,
              title: "Great atmostphere",
              body: "The venue is very clean and well maintained",
              rating: 5,
              reviewer_id: 3,
              event_id: 1,
              reservation_id: 7
          },
          2: {
              id: 2,
              title: "Enjoyed it",
              body: "Had a great time. Will definitely be back",
              rating: 5,
              reviewer_id: 5,
              event_id: 3,
              reservation_id: 1
          },
      },
      savedEvents: {
          1: {
              id: 1,
              user_id: 1
              event_id: 4
          },
          2: {
              id: 2,
              user_id: 4
              event_id: 3
          },
      } 
  },
  ui: {
      loading: true,
  },
  errors: {
      login: ["Invalid Email/Password"],
      signup: ["Must fill all fields"],
      reservartionForm: ["Phone Number can't be blank"]
  }
}
```