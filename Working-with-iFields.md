# iFields Overview

Cardknox offers the iFields solution to allow the merchant to remain outside of the PCI compliance scope. Their documentation is a little lacking in certain areas and I had to figure it out through trial and error.

The way this solution works is the credit card number and CVV fields are actually `iframe`s so the card information never goes to the merchant's web server. Instead, there's a piece of JavaScript that sends the information to Cardknox's server and returns non-sensitive one-time-use tokens for each. These are then sent in place of the card number and CVV fields in the API call.