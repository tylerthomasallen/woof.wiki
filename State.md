```js
{
  entities: {
    businesses: {
      1: {
        id: 1,
        name: "business name",
        phone_number: '831-917-8179',
        website: 'google.com',
        more_business_info: { 'delivery': false, 'takeout': true }
      }
    },
   
    addresses: {
      10: {
        id: 10,
        address_line_one: "2713 Folsom St",
        address_line_two: '',
        zip_code: '94110'
        city: 'San Francisco',
        addressable_id: 1,
        addressable_type: 'Business'
      }
    },

    categories: {
      5: {
        id: 5,
        name: "mexican",
        business-id: 1
      }

      6: {
        id: 5,
        name: "italian",
        business-id: 1
      }

    },

    reviews: {
      21: {
        id: 21,
        rating: 4.5,
        body: 'this place was great',
        business-id: 1
        user-id: 12
      },

      22: {
        id: 22,
        rating: 3.7,
        body: 'this place was okay',
        business-id: 1
        user-id: 11
      }

    },

    likes: {
      44: {
        id: 44,
        useful: false,
        funny: false,
        cool: true,
        user-id: 11,
        review_id: 21
      }
    }
    
    users: {
      11: {
        id: 11,
        first-name: 'tyler',
        last-name: 'allen',
        email: 'tyler@email.com',
        zip-code: '94110'
     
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