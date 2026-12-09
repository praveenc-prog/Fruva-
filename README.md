# FRUVA — Real fruit smoothies

A single-page smoothie shop: a flavour slider (Berry, Kiwi, Banana, Strawberry),
customer registration, a cart in Indian rupees, and checkout that sends the order
to the shop on WhatsApp.

## Run it

Serve the folder with any static server, for example:

    python -m http.server 5178

then open http://localhost:5178. Add `?test` to the address
(http://localhost:5178/?test) to try orders without sending anything.

## Set the shop's WhatsApp number

In `index.html`, set `SHOP_WHATSAPP` to the number with country code, digits only
(for India: 91 followed by the 10-digit number). While it is empty, every order shows
the test preview instead of opening WhatsApp.

## Notes

- Accounts and carts are saved in the visitor's browser only (the password is not stored).
- Payment is cash on delivery; no online payment is taken.
