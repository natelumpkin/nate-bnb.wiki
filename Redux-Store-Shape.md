 REDUX STORE SHAPE

    store = {
      session: {
        user: {
          userData
        }
      },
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
        userSpots: {
          [spotId]: {
             spotData
          }
        }
      },
      reviews: {
        spot: {
          [reviewId]: {
            reviewData,
            User: {
              userData,
            },
            reviewImages: [reviewImageData]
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
            reviewImages: [reviewImageData]
          },
        },
      },
    };
