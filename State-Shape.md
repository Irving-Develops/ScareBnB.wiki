# Store Examples for projects

## ScareBnb store shape:
<!-- store = {
    session: {},
    spots: {
        ...normalizedData, optionalOrderedList: []
        },
    reviewsForOneSpot: {
        ...normalizedData, optionalOrderedList: []
        },
    bookings: {
        ...normalizedData, optionalOrderedList: []
        },
    images: {
        ...normalizedData, optionalOrderedList: []
        }
} -->
```js
store = {
    session: {},
    spots: {
        spotId: {
            spotData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    }
    bookings: {
        bookingId: {
            bookingData,
            user: {userData of user that booked}.
            spot: {spotData for the booking}
        },
        optionalOrderedList: []
    }
}
```
### Notes
* when querying spot, include reviews, include images 
* when the user logs in, hydrate bookings slice of state for that user -an efficient way to add a review for example, would be to create the review in the database, json the created review to redux, and then just add that one review to the store by respreading the old state at the upper level and the nested levels, and then adding the the new review in the normalized data