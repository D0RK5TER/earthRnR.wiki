```js
{
  Splash: {
    spots: {
      1: {
         ownerId: 1,
        address: 'left',
        city: 'Bay Area',
        state: 'CA',
        country: 'murica',
        lat: 42.03,
        lng: 54.56,
        name: 'Casa De La Dexta',
        description: 'big rooms and crying babies',
        price: 100.10
      },
      2: {
        ownerId: 2,
        address: 'left of right',
        city: 'Tinsel Town',
        state: 'OR',
        country: 'murica',
        lat: 7.03,
        lng: 1.56,
        name: 'Jacobs Couch',
        description: 'super plush bruh',
        price: 104.10
        }
    },
    reviews:  {
       1: { 
        spotId: 1,
        userId: 2,
        review: 'Faye is GOORRRgeous ',
        stars: 5}
      },
      {
       2: { 
        spotId: 3,
        userId: 1,
        review: 'Faye is GOORRRgeous, my mommy said so ',
        stars: 5}
      },
      {
       3: {
        spotId: 1,
        userId: 5,
        review: 'WHAAT A DUMPSTER FIRE!!!!',
        stars: 4}
      },
    images: {
       2: {
        spotId: 1,
        url: 'www.ilovemywife.com',
        preview: true
      },
       1: {
        spotId: 2,
        url: 'www.wwf.com',
        preview: false
      },
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["Validation errors"],
  },
  session: { currentUserId: null }
}
```