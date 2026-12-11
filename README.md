# SDC260 4.3 Guided Practice: Cookie Collection

**Golden Crumb Bakery** is an artisan bakery storefront with a shopping cart that is saved in a browser cookie. The cart stays filled after the page is refreshed, or closed and reopened, for up to one week.

- **Live site:** https://carrnellb.github.io/SDC260-4.3-Cookie-Collection/
- **Course:** SDC260 Web Interface Design, ECPI University (Prof. Bethany Gottschall)
- **Student:** Carrnell Baskerville (carbas9620)

## What the page does

- Builds the product cards from a JavaScript array: the 6 starter products plus 3 new ones (Lemon Tart, Blueberry Muffin, Strawberry Danish)
- Shows a floating cart with the item count, line totals, a grand total and a Remove button for each item
- Bounces the cart when an item is added, so the change is easy to notice
- Saves the cart as JSON in a cookie named `bakeryCart` (`path=/`, `max-age=604800`, one week) and reads it back when the page loads

## Files

| File | What it holds |
|---|---|
| `index.html` | Home page: header, menu grid and floating cart (Steps 1–2) |
| `GP_Cookie-Collection_StarterFile.css` | Styles, floating cart and the bounce animation (Step 3) |
| `GP_Cookie-Collection_StarterFile.js` | Products, cart logic and cookie save/load (Steps 4–13) |
| `about.html`, `contact.html` | Supporting pages |
| `images/` | Product photos; the three new ones were made in Gamma |

## Check the cookie (Step 14)

1. Open the live site and add a few items to the cart.
2. Open Developer Tools (F12) and go to the **Console** tab.
3. Type `document.cookie` and press Enter. The result looks like `bakeryCart=[{"name":"Lemon Tart","price":5.25,"quantity":1}]`.
4. Refresh the page, or close it and open it again. The cart is still there.

A cookie needs a page served by a web server, which is why the site is published with GitHub Pages instead of opened as a local file.
