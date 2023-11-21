```js
store = {
  session: { user: null },
  spots: {
    // be sure to normalize your spot data
    [spotId]: {
      id: number,
      ownerId: number,
      address: string,
      city: string,
      state: string,
      country: string,
      lat: float,
      lng: float,
      name: string,
      description: string,
      price: float,
      createdAt: string,
      updatedAt: string,
      numReviews: number,
      avgRating: float,
      SpotImages: [
        {
          id: number,
          url: string,
          preview: boolean,
        },
        {
          id: number,
          url: string,
          preview: boolean,
        },
      ],
      Owner: {
        id: number,
        firstName: string,
        lastName: string,
      },
    },
  },
  // Again the idea here is to have separate slices for different categories of resources from your API. Organize your spot and user reviews how you see fit, but here is an example. An alternative would be nesting review data under `user` and `spot` slices, respectively.
  reviews: {
    bySpot: {
      [spotId]: [
        {
          id: number,
          userId: number,
          spotId: number,
          review: string,
          stars: number,
          createdAt: string,
          updatedAt: string,
          User: {
            id: number,
            firstName: string,
            lastName: string,
          },
          ReviewImages: [
            {
              id: number,
              url: string,
            },
          ],
        },
      ],
    },
    // When on the user's reviews, use the user slice.
    byUser: {
      [reviewId]: {
        id: number,
        userId: number,
        spotId: number,
        review: string,
        stars: number,
        createdAt: string,
        updatedAt: string,
        User: {
          id: number,
          firstName: string,
          lastName: string,
        },
        Spot: {
          id: number,
          ownerId: number,
          address: string,
          city: string,
          state: string,
          country: string,
          lat: float,
          lng: float,
          name: string,
          price: number,
          previewImage: string,
        },
        ReviewImages: [
          {
            id: number,
            url: string,
          },
        ],
      },
    },
  },
  bookings: {
    bySpot: {
      [spotId]: [
        {
          User: {
            id: number,
            firstName: string,
            lastName: string,
          },
          id: number,
          spotId: number,
          userId: number,
          startDate: string,
          endDate: string,
          createdAt: string,
          updatedAt: string,
        },
      ],
    },
    byUser: {
      [spotId]: {
        id: number,
        spotId: number,
        Spot: {
          id: number,
          ownerId: number,
          address: string,
          city: string,
          state: string,
          country: string,
          lat: float,
          lng: float,
          name: string,
          price: float,
          previewImage: string,
        },
        userId: number,
        startDate: string,
        endDate: string,
        createdAt: string,
        updatedAt: string,
      },
    },
  },
};
```