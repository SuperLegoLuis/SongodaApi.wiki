Reviews are what people post on your resources to rate them and help other users choose if they want to use it.

## Getting a Review
You can get a review from a resource:
```java
resource.getReviewsList(0);
```

## Using Reviews
### getId()
Returns the ID of the review.
### getReviewer()
Returns the [User](https://github.com/SuperLegoLuis/SongodaApi/wiki/Users) that posted the review.
### getRating()
Returns the rating out of 5.
### getAgreements()
Returns the number of people who agreed with the reviewer.
### getDisagreements()
Returns the number of people who disagreed with the reviewer.
### getText()
Returns the message of the review.
### getCreatedAt()
Returns a `long` stating when the review was made.
### getUpdatedAt()
Returns a `long` stating when the review was last updated.
### getEditedAt()
Returns a `long` stating when the review was last edited.