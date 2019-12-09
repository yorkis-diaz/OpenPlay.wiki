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
              eventCity: "New York City",
              state: "New York",
              eventZipcode: "10003",
              type: "Volleyball",
              participationOpenTime: 09:00:00
              participationCloseTime: 05:00:00
              eventDuration: 1.00
              startTime: 02:00:00,
              phone: "212-222-2200", 
              skillLevel: "Beginners",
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
              eventCity: "Pasadena",
              state: "California",
              eventZipcode: "91104",
              type: "Trading Card",
              participationOpenTime: 10:00:00
              participationCloseTime: 10:00:00
              eventDuration: 4.00
              startTime: 12: 00: 00,
              phone: "626-000-000",
              skillLevel: "Advanced",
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
              numParticipants: 1,
              date: 2019-12-22,
              participantId: 2,
              eventId: 2
          },
          2: {
              id: 2,
              time: 03:00:00,
              numParticipants: 3,
              date: 2019-12-22,
              participantId: 1,
              eventId: 1
          }
      },
      users: {
          1: {
              id: 1,
              email: "jolly@gmail.com",
              firstName: "Eric",
              lastName: "Mac",
          },
          2: {
              id: 2,
              email: "happy@gmail.com",
              firstName: "Hall",
              lastName: "Tent",
          },
          3: {
              id: 3,
              email: "skip@gmail.com",
              firstName: "Skip",
              lastName: "Sall",
          },
      },
      reviews: {
          1: {
              id: 1,
              title: "Great atmostphere",
              body: "The venue is very clean and well maintained",
              rating: 5,
              reviewerId: 3,
              eventId: 1,
              reservationId: 7
          },
          2: {
              id: 2,
              title: "Enjoyed it",
              body: "Had a great time. Will definitely be back",
              rating: 5,
              reviewerId: 5,
              eventId: 3,
              reservationId: 1
          },
      },
      savedEvents: {
          1: {
              id: 1,
              userId: 1
              eventId: 4
          },
          2: {
              id: 2,
              userId: 4
              eventId: 3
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