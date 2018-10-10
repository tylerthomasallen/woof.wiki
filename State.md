```js
{
  entities: {
    dogs: {
      1: {
        id: 1,
        name: "yellow lab",
        hypoallegenic: false,
        sheds: true,
        goodWithKids: true,
        temperment: "Playful",
        addressLineOne: "2713 Folsom St",
        addressLineTwo: '',
        zipCode: '94110'
        city: 'San Francisco',
        lat: 31.239123989,
        lng: 29.192389121
     
      }
    },

    types: {
      5: {
        id: 5,
        name: "sporting",
        categoryId: 1
      }

      6: {
        id: 5,
        name: "labrador",
        categoryId: 3
      }

    },

     dogTypes: {
      12: {
        id: 12,
        dogId: 1
        typeId: 5
      }

      13: {
        id: 13,
        dogId: 1,
        typeId: 6
      }

    },

    reviews: {
      21: {
        id: 21,
        rating: 4.5,
        body: 'this dog is great',
        dogId: 1
        userId: 12
      },

      22: {
        id: 22,
        rating: 3.7,
        body: 'this dog was okay',
        businessId: 1
        userId: 11
      }

    },
    
    users: {
      11: {
        id: 11,
        firstName: 'tyler',
        lastName: 'allen',
        email: 'tyler@email.com'
      }
    }
  },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"]
  },

  session: { currentUserId: 11 }
}
```