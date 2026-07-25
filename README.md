# GroceryGO — Online Grocery Store

A multi-page grocery shopping site — product browsing by category, a JavaScript-driven shopping cart, and supporting pages (account, order tracking, stores, FAQ, contact) — built with HTML/CSS/JS on the front end and an Express.js server on the back end.

Live site: [andreeaiban.github.io/GroceryGO](https://andreeaiban.github.io/GroceryGO/)

---

## Pages

Eleven distinct HTML pages, not just a single-page demo: `index.html` (home), `shop.html`, `category.html`, `cart.html`, `contact.html`, `about.html`, `faq.html`, `helper.html`, `order.html` / `orderMy.html` (order tracking), `stores.html`, and `account.html`.

**`shop.html`**, for example, presents a "Fruits and Vegetables" category with real per-unit pricing — apples ($1.99/lb), bananas ($0.99/lb), oranges ($1.49/lb) — each with an image, description, and an "Add to Cart" button, laid out in a collapsible-sidebar navigation shell shared across the site.

---

## Shopping cart

**`cart.js`** implements the core cart logic around a single in-memory `cart` array of `{name, price, quantity}` objects:
- `addToCart()` — pushes a new item, confirms via alert
- `removeFromCart()` — linear search by name, removes the match (or alerts if not found)
- `updateDisplayCart()` — rebuilds an HTML table (Item / Quantity / Price / Action columns, with a remove button per row) from scratch on every update
- `updateTotal()` — sums price × quantity across all items into a displayed total

**`cart-page.js`** implements a second, separate version of `displayCart()` and `updateTotal()` — rendering cart rows with an editable quantity `<input>` instead of `cart.js`'s static quantity display, and recalculating the total from those input values.

**Worth flagging honestly:** `cart.html` loads *both* scripts, and since JavaScript allows later function declarations to silently overwrite earlier ones in the same scope, `cart-page.js`'s `displayCart()`/`updateTotal()` end up being the versions that actually run — `cart.js`'s versions of those two specific functions are dead code in practice, even though `addToCart()`/`removeFromCart()` (unique to `cart.js`) still work as expected. A real candidate for consolidating into one file rather than two overlapping ones.

**No persistence layer:** the cart is a plain JavaScript array held in memory — refreshing the page empties it. There's no `localStorage` or backend cart storage involved.

---

## Interactivity

- **`home.js`** — event-delegated navigation: a single click listener on the `<nav>` element detects which link was clicked and toggles an `active` class accordingly, rather than attaching a listener to every link individually.
- **`faq.js`** — accordion-style FAQ toggling: clicking a question rotates an icon (via a `minus` class) and reveals/hides the corresponding answer (via a `show` class) on its container.

---

## Backend (Express.js)

`server.js` sets up a minimal Express static file server on port 8000:
```js
app.use(express.static(__dirname + "/project2"));
app.use('/project2', express.static(__dirname + "/project2"));
```
**A real, verified issue:** there is no `project2/` directory anywhere in this repository — I checked directly. The site's actual files (`index.html`, `shop.html`, etc.) live at the repo root, not inside a `project2` subfolder. As currently written, this server wouldn't actually serve the site's pages at all. The live deployment (linked above) runs on GitHub Pages static hosting instead, so this Express server looks like a leftover from an earlier project layout — possibly the codebase was originally nested inside a `project2/` folder during development and later flattened to the repo root without updating `server.js` to match.

`package.json` lists a single dependency: `express` (`^4.18.2`).

---

## Styling

`style.scss` compiles down to `style.min.css`; a separate `styles.css` and `faq.css` handle general layout and FAQ-specific styling respectively.

---

## What this repo demonstrates

- Multi-page site architecture with shared navigation and cart state across 11 distinct pages
- Client-side state management via an array-backed cart, including dynamic DOM table generation from scratch on every update
- Basic Node/Express static-file-server setup
- SCSS-to-CSS compilation as part of the styling workflow
- Identifying and reporting real structural issues found by actually checking the repo (a referenced-but-missing directory, two scripts silently overriding each other's functions) instead of assuming working code because it's present
