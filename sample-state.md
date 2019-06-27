## Sample State

```JS

{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'mrkchoi',
        email: 'kennethichoi@gmail.com'
      },
      2: {
        id: 2,
        username: 'bluesteel19',
        email: 'bluesteel19@gmail.com'
      }
    },
    spots: {
      11: {
        id: 11,
          title: "Grand and Cozy 1920's SF Studio",
          description: "Come enjoy our large studio in San Francisco's charming and convenient Bernal Heights! You'll enjoy your own cozy and private lodging with a romantic gas fireplace, wood and stone floors and artistic decor. You will be close to world class views of San Francisco and it's beautiful bay. Bus lines are close by and and parking is very easy!",
        numGuests: 4,
        type: "Studio",
        beds: 2,
        baths: 1,
        price: 149,
        amenitiesIds: [1,3,5,6,7,8,10,15]
      },
      25: {
        id: 25,
          title: "Garden Retreat steps from Haight St",
          description: "One bedroom sanctuary with a beautiful garden view and cozy fireplace. Comes with it's own entrance just steps from bus lines, train, and all that Haight Street has to offer. Complete privacy with a separate bedroom, bathroom, and breakfast bar. There is a pull-out twin bed in the living room as well.",
          numGuests: 3,
        type: "Entire house",
        beds: 2,
        baths: 1,
        price: 185,
        amenitiesIds: [1,2,3,4,5,8,13,17]
      },
      37: {
        id: 37,
          title: "Downtown SF Studio Apartment Near Civic Center",
          description: "Explore the heart of San Francisco from this designer studio. Unwind in this boutique, open-concept space with carefully selected decor or gaze out across the city from the rooftop terrace with 360-degree views, a BBQ, and a seating area.",
          numGuests: 3,
        type: "Studio",
          beds: 1,
        baths: 1,
          price: 150,
        amenitiesIds: [2,3,4,6,7,8,9,14,16]
      }
    },
    location: {
      10: {
        id: 10,
        city: "San Francisco",
        lat: 37.77392,
        long: -122.431297,
        spotId: 21
      },
      11: {
        id: 11,
        city: ,
        lat: 34.052235,
        long: -118.243683,
        spotId: 5
      },
      21: {
        id: 21,
        city: ,
        lat: 40.758896,
        long: -73.985130,
        spotId: 16
      },
    },
    bookings: {
      18: {
        id: 18,
        startDate: 2019-08-16,
        endDate: 2019-08-21,
        listingId: 3,
        userId: 22
      },
      18: {
        id: 18,
        startDate: 2019-09-01,
        endDate: 2019-09-03,
        listingId: 16,
        userId: 8
      },
      18: {
        id: 18,
        startDate: 2019-10-13,
        endDate: 2019-10-19,
        listingId: 9,
        userId: 45
      },
    },
    reviews: {
      5: {
        id: 5,
        userId: 4,
        spotId: 26,
        content: "This was a beautiful place in great location and the hosts were incredible"
      },
      28: {
        id: 28,
        userId: 22,
        spotId: 1,
        content: "I enjoyed my stay in San Francisco. The unit was well appointed with high-end amenities and all the creature comforts you could want while traveling. The high tech parking facilitiy was a huge bonus."
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    bookingForm: ["Booking dates are not valid"]
  },
  session: {
    currentUserId: 25
  }
}
```