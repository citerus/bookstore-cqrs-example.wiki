## Story
As a consumer I want to add items to the cart one at a time, so that I can continue browsing and add more items later.

The different items are shown as two individual items in the cart.

### Acceptance criteria
* The total price of the items in my cart so that I don't accidentally add more to the cart than I can afford.
* Should be possible to add a high number of items for the same book.
* Should also be possible to clear the cart

### Technical design
The server side of the cart features are implemented as a REST-like resource but the implementation is not using CQRS or Event Sourcing. We're basically storing the carts in an in-memory cache.

The biggest part of this feature is the client-side Javascript/HTML that supports the presentation and updating the cart to the user using AJAX-calls.