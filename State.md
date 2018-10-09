```js
{
  entities: {
    dogs: {
      1: {
        id: 1,
        name: "yellow lab",
        hypoallegenic: false,
        sheds: true,
        goodWithKids: true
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
        addressableType: 'Dog'
      }
    },

    types: {
      5: {
        id: 5,
        name: "sporting",
        dogId: 1
      }

      6: {
        id: 5,
        name: "labrador",
        dogId: 1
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

    saves: {
      62: {
        id: 62,
        userId: 11,
        dogId: 1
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