# Sample State

```JS


{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'mrkchoi',
        email: 'kennethichoi@gmail.com',
        bio: 'SF-based Software Engineer who loves exploring! ...',
        joinedDate: 2014-08-16
      },
      2: {
        id: 2,
        username: 'bluesteel19',
        email: 'bluesteel19@gmail.com',
        bio: 'Happy-go-lucky world traveler ...'
        joinedDate: 2017-12-01,
      }
    },
    listings: {
      11: {
        id: 11,
        title: "Grand and Cozy 1920's SF Studio",
        description: "Come enjoy our large studio ...",
        numGuests: 4,
        type: "Studio",
        numBeds: 2,
        numBaths: 1,
        price: 149,
        selfCheckIn: true,
        parking: true,
        kitchen: true,
        washer: false,
        dryer: true,
        dishwasher: true,
        wifi: true,
        tv: true,
        bathroomEssentials: false,
        bedroomComforts: true,
        coffeeMaker: true,
        hairDryer: false,
        location: "San Francisco, California, United States",
        locationDescription: "The Marina is the liveliest, sunniest ...",
        lat: 37.773921,
        long: -122.431293,
        hostId: 5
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
        selfCheckIn: true,
        parking: true,
        kitchen: true,
        washer: true,
        dryer: true,
        dishwasher: false,
        wifi: true,
        tv: true,
        bathroomEssentials: false,
        bedroomComforts: true,
        coffeeMaker: true,
        hairDryer: true,
        location: "San Francisco, California, United States",
        locationDescription: "The beauty of the city awaits ...",
        lat: 37.779121,
        long: 112.495293,
        hostId: 17
      }
    },
    bookings: {
      18: {
        id: 18,
        checkIn: 2019-08-16,
        checkOut: 2019-08-21,
        numGuests: 3,
        listingId: 3,
        userId: 22
      },
      18: {
        id: 18,
        checkIn: 2019-09-01,
        checkOut: 2019-09-03,
        numGuests: 2,
        listingId: 16,
        userId: 8
      },
      18: {
        id: 18,
        checkIn: 2019-10-13,
        checkOut: 2019-10-19,
        numGuests: 1,
        listingId: 9,
        userId: 45
      },
    },
    reviews: {
      5: {
        id: 5,
        userId: 4,
        listingId: 26,
        review: "This was a beautiful place in a great ...",
        rating: 5,
        accuracy: 5,
        communication: 5,
        cleanliness: 5,
        location: 4,
        checkIn: 5,
        value: 4,
      },
      28: {
        id: 28,
        userId: 22,
        listingId: 1,
        content: "I enjoyed my stay in San Francisco ...",
        rating: 4,
        accuracy: 5,
        communication: 4,
        cleanliness: 5,
        location: 4,
        checkIn: 5,
        value: 5,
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
      id: 25
    } 
  }
}
```