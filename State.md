```js
{
  entities: {
    businesses: {
      1: {
        id: 1,
        name: "business name",
        phonenNumber: '831-917-8179',
        website: 'google.com',
        moreBusinessInfo: { 'delivery': false, 'takeout': true }
      }
    },
   
    addresses: {
      10: {
        id: 10,
        addressLineOne: "2713 Folsom St",
        addressLineTwo: '',
        zipCode: '94110'
        city: 'San Francisco',
        addressableId: 1,
        addressableType: 'Business'
      }
    },

    categories: {
      5: {
        id: 5,
        name: "mexican",
        businessId: 1
      }

      6: {
        id: 5,
        name: "italian",
        businessId: 1
      }

    },

    reviews: {
      21: {
        id: 21,
        rating: 4.5,
        body: 'this place was great',
        businessId: 1
        userId: 12
      },

      22: {
        id: 22,
        rating: 3.7,
        body: 'this place was okay',
        businessId: 1
        userId: 11
      }

    },

    likes: {
      44: {
        id: 44,
        useful: false,
        funny: false,
        cool: true,
        userId: 11,
        reviewId: 21
      }
    }
    
    users: {
      11: {
        id: 11,
        firstName: 'tyler',
        lastName: 'allen',
        email: 'tyler@email.com',
        zipCode: '94110'
     
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
  },
  session: { currentUserId: 11 }
}
```