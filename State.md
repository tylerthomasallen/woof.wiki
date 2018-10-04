```js
{
  entities: {
    businesses: {
      1: {
        id: 1,
        name: "bluebirds like blueberries",
        phone-number: '831-917-8179',
        website: 'google.com',
        more-business-info: { 'delivery': false, 'takeout': true }
        address: { full-adress: '2713 Folsom St.', zipcode: 94110 }
        categories: [ 'mexican', 'bar']
        reviews: [ { id: 

      }
    },
    
     users: {
      11: {
        id: 11,
        email: "tyler@email.com",
        authoredChirpIds: [1, 3],
        likedChirpIds: [1],
      },
      25: {
        id: 25,
        username: "blue_toucan",
        authoredChirpIds: [2],
        likedChirpIds: [1, 3],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}






```