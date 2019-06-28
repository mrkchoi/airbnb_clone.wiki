## Sample State

```JS


{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'mrkchoi',
        email: 'kennethichoi@gmail.com',
        bio: 'SF-based Software Engineer who loves exploring! ...'
      },
      2: {
        id: 2,
        username: 'bluesteel19',
        email: 'bluesteel19@gmail.com',
        bio: 'Happy-go-lucky world traveler ...'
      }
    },
    spots: {
      11: {
        id: 11,
        title: "Grand and Cozy 1920's SF Studio",
        description: "Come enjoy our large studio ...",
        numGuests: 4,
        type: "Studio",
        numBeds: 2,
        numBaths: 1,
        price: 149,
        hostId: 5
      },
      25: {
        id: 25,
        title: "Garden Retreat steps from Haight St",
        description: "One bedroom sanctuary with a beautiful ...",
        numGuests: 3,
        type: "Entire house",
        numBeds: 2,
        numBaths: 1,
        price: 185,
        hostId: 83
      },
      37: {
        id: 37,
        title: "Downtown SF Studio Apartment Near Civic Center",
        description: "Explore the heart of San Francisco ...",
        numGuests: 3,
        type: "Studio",
        numBeds: 1,
        numBaths: 1,
        price: 150,
        hostId: 17
      }
    },
    location: {
      10: {
        id: 10,
        city: "San Francisco",
        lat: 37.773921,
        long: -122.431293,
        spotId: 21
      },
      11: {
        id: 11,
        city: 'Los Angeles',
        lat: 34.052235,
        long: -118.243683,
        spotId: 5
      },
      21: {
        id: 21,
        city: 'New York',
        lat: 40.758896,
        long: -73.985130,
        spotId: 16
      },
    },
    photos: {
      18: {
        id: 18,
        url: 'https://a0.muscache.com/im/pictures/4618836/d2a84479_original.jpg',
        spotId: 22
      },
      102: {
        id: 102,
        url: 'https://a0.muscache.com/im/pictures/4618836/d283744_original.jpg',
        spotId: 63
      },
    },
    amenities: {
      1: {
        id: 1,
        name: 'wifi',
      },
      2: {
        id: 2,
        name: 'tv',
      },
      5: {
        id: 5,
        name: 'parking',
      },
    },
    spots_amenities_joins: {
      19: {
        id: 19,
        amenity_id: 4,
        spot_id: 67,
      },
      33: {
        id: 33,
        amenity_id: 2,
        spot_id: 89,
      },
      27: {
        id: 27,
        amenity_id: 6,
        spot_id: 92,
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
        content: "This was a beautiful place in a great ...",
        rating: 5
      },
      28: {
        id: 28,
        userId: 22,
        spotId: 1,
        content: "I enjoyed my stay in San Francisco ...",
        rating: 4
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
    currentUser: {
      id: 25,
      username: 'mrkchoi',
      email: 'kennethichoi@gmail.com'
    } 
  }
}
```