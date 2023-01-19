## ChillinBnb Store Shape:

```js
store = {
  session: {
    id,
    username,
    email,
    firstName,
    lastName
  },
  spots: {
      address,
      avgRating,
      city,
      country,
      description,
      id,
      lat,
      lng,
      name,
      ownerId,
      previewImage,
      price,
      state,
      createdAt
      updatedAt,
      SpotImages: [ {id, preview, url} ],
      Owner: {
        id,
        firstName,
        lastName
      },
    },
  reviews: {
        id,
        review,
        spotId,
        stars,
        userId,
        createdAt,
        updatedAt,
        User: {
          id,
          firstName,
          lastName
        },
        ReviewImages: [ {id, url} ]
  }
}
```