 REDUX STORE SHAPE

    store = {
    session: {},
        spots: {
          allSpots: {
            [spotId]: {
              spotData,
          },
        },
        singleSpot: {
          spotData,
          SpotImages: [imagesData],
          Owner: {
            ownerData,
          },
        },
      },
      reviews: {
        spot: {
          [reviewId]: {
            reviewData,
            User: {
              userData,
            },
          },
        },
        user: {
          [reviewId]: {
            reviewData,
            User: {
              userData,
            },
            Spot: {
              spotData,
            },
          },
        },
      },
    };
