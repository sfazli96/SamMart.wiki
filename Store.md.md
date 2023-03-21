## Redux Store Shape

```js
Store =  {
  Session: {user: {userData}},

  Cart: {
    {CartData}
},

Products: {
    allProducts: {
      [productId]: {
        productData,
        quality,
        value,
        pet_satisfaction
      },
      optionalOrderedList: []
    },
    singleProduct: {
      productData,
      productImages: [imagesData],
      User: {
         sellerData,
        },
    },
  },
{
  booking: {
    allBookings: [], 
    singleBooking: null, 
  }
}
Reviews: {
    productReviews: {
      [productId]: {
        [reviewId]: {
          reviewData,
          userData,
          reviewImages: [imagesData]
        },
        optionalOrderedList: []
      }
    },
    userReviews: {
      [reviewId]: {
        reviewData,
        productData,
        reviewImages: [imagesData]
      },
      optionalOrderedList: []
    }
  },

  Search:
{[productId]: {productData}}
}

```
