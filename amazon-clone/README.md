# ShopEasy.in — Amazon-Style E-Commerce Website (Pure HTML5 & CSS3)

A responsive, interactive e-commerce storefront inspired by Amazon, built using **only HTML5 and CSS3 (no JavaScript)** for the **B.Tech First Semester Web Designing Workshop (`25VA151`)** project submission.

## Live Demo

- **Deployed Site:** https://najeem-ali.github.io/amazon-clone/
- **Repository:** https://github.com/najeem-ali/amazon-clone

## Key Features (No JavaScript)

- **Sticky Navbar:** Brand logo, delivery location label, category search form, Sign-In trigger, and live Cart counter badge.
- **Category Filtering:** Sub-navigation tabs (`All`, `Electronics`, `Fashion`, `Home & Study`) and category cards filter product cards using HTML radio buttons and the CSS `:checked` sibling combinator.
- **2-Slide Hero Banner:** Pure CSS banner carousel with Previous/Next arrow controls.
- **Real Product & Category Images:** 4 category showcase cards and 8 product cards displaying discount badges, star ratings, MRP strikethrough, and `object-fit: cover` framing.
- **Interactive Shopping Cart Drawer:**
  - `Add to Cart` / `Added ✓ (Remove)` toggle on every product card.
  - Slide-out cart drawer showing only selected items, each with its own **Remove** button.
  - Live cart item count badge and `₹` subtotal calculated with **CSS Counters**.
  - **Proceed to Buy** button enables automatically when at least one item is selected (`:has(.cart-check:checked)`).
  - **Clear Cart** button resets all selected checkboxes using `<button type="reset" form="cart-form">`.
- **Sign-In Modal:** Popup login form with HTML5 `required` input validation, layered above the cart drawer.
- **Responsive Layout:** Adapts from 4 columns on desktop to 2 columns on tablet and 1 column on mobile.

## Technologies & Concepts Used

- **HTML5:** Semantic elements (`header`, `nav`, `section`, `main`, `article`, `aside`, `footer`), `<form>` & `form` attribute linking, radio/checkbox state controls, inline SVG icons, and `required` validation.
- **CSS3:** Flexbox, CSS Grid, CSS Box Model, `counter-reset` / `counter-increment` / `counter()`, `:checked` and `:has()` selectors, general sibling combinator (`~`), transitions, `position: sticky` / `fixed`, `object-fit`, and responsive media queries.

## Project Structure

```text
amazon-clone/
├── index.html
├── style.css
└── README.md
```
