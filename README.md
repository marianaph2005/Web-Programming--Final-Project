# KOCHA | Online Beverage Ordering Web Application

**Course:** Web Programming (100458-11001)  
**University:** Seoul National University of Science & Technology  
**Semester:** September 2026  

---

## Group Members & Student IDs

| Name | Student ID | Primary Role |
| :--- | :--- | :--- |
| **Yu Shen** | `26170123` | HTML Structure & CSS Styling |
| **Mariana Portillo Hernandez** | `26170195` | HTML Structure & CSS Styling |
| **Iida** | `26170209` | JavaScript: Menu description toggle, search/filter, rating system, and product detail modal |
| **Zhi Min** | `26170144` | JavaScript: Shopping cart, cart sidebar, quantity management, and checkout simulation |
| **Cheau Si** | `26170140` | JavaScript: Dynamic date/time footer, contact form validation, and user feedback |

---

## Project File Structure

```text
GA Final/
├── index.html          # Semantic HTML5 structure and page content
├── styles.css          # Custom CSS variables, Flexbox/Grid layouts, modal/cart UI, and responsive rules
├── script.js           # Client-side interactivity, DOM updates, validation, cart & checkout logic
├── README.md           # Project report: planning, design, implementation, testing, and task division
├── images/             # Brand logo and beverage product photos
│   ├── logo.png
│   ├── Matcha Latte.png
│   ├── Signature Milk Tea.png
│   ├── Signature Coco.png
│   ├── Taro Milk Tea.png
│   ├── Black Sesame.png
│   ├── Matcha Mousse.png
│   └── Hojicha Mousse.png
└── screenshots/        # Functional and responsive testing evidence
    ├── 01-desktop-home-menu.png
    ├── 02-description-and-search.png
    ├── 03-product-modal-rating.png
    ├── 04-cart-sidebar.png
    ├── 05-checkout-receipt.png
    ├── 06-contact-validation.png
    └── 07-mobile-responsive.png
```

---

## 1. Website Planning and Requirements Analysis

### 1.1 Project Overview & Scope
**KOCHA ("Sip Good. Feel Good.")** is a multi-file Online Beverage Ordering web application built with semantic HTML5, modern CSS3, and vanilla JavaScript. Extending the mid-term project, KOCHA models a specialty tea house focusing on matcha, hojicha, milk teas, and cocoa drinks. The application integrates brand storytelling, menu discovery, real-time search, interactive product ratings, a slide-out shopping cart with simulated checkout, and a validated contact form into a single cohesive user journey.

### 1.2 Project Objectives
1. **Apply Semantic HTML5 & Accessibility:** Structure content clearly using meaningful landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<figure>`, `<address>`, `<footer>`) and accessible form labels/ARIA attributes.
2. **Design a Responsive Café Interface:** Build a clean, inviting, mobile-friendly layout using CSS custom properties, Flexbox, CSS Grid, and responsive media queries.
3. **Deliver Full Client-Side Interactivity:** Implement all mandatory JavaScript features (description toggle, live footer clock, contact form validation) plus three value-adding features (real-time search filter, interactive star rating system, and slide-out cart with checkout).
4. **Maintain Clean Multi-File Organization:** Separate structure (`index.html`), presentation (`styles.css`), behavior (`script.js`), and assets (`images/`) professionally for collaborative team development.

### 1.3 Target Users
* **University Students & Young Professionals in Seoul:** Users looking to quickly browse specialty tea beverages, check prices in KRW, read ingredients, and place an online drink order from either a laptop or smartphone.
* **First-Time Visitors:** Customers who want to discover best sellers, check customer ratings, learn about KOCHA's brand values, or send inquiries via the contact form.

### 1.4 Sitemap & User Flow

```text
KOCHA Single-Page Web Application (index.html)
│
├── <header> Sticky Navigation Bar
│   ├── Brand Logo (#home)
│   └── <nav> Anchor Links: Home (#home) | Menu (#menu) | Cart(count) (#cartToggle) | Contact (#contact) | About Us (#about)
│
├── <main>
│   ├── 1. Welcome / Hero (#home) ──[Explore Menu]──▶ #menu
│   ├── 2. Brand Benefits (.benefits) ── 3 Value Proposition Cards
│   ├── 3. Best Sellers (.featured) ── 3 Popular Drinks ──[View Details]──▶ #productModal
│   ├── 4. Full Beverage Menu (#menu)
│   │   ├── Real-Time Search Bar (#searchInput + #searchResultCount)
│   │   └── 7 Drink Cards (#menuGrid)
│   │       ├── [View / Hide Description] ──▶ Toggles inline drink description
│   │       └── [Order Now] ──▶ Opens #productModal
│   │
│   ├── 5. Product Detail Template (#product), displayed inside the Product Detail Modal (#productModal)
│   │   ├── Drink Image, Name, Price, Full Description
│   │   ├── Interactive 1–5 Star Rating (#starButtons + #detailRating)
│   │   └── Quantity Selector (#quantity) + [Add to Cart] ──▶ Opens #cartSidebar
│   │
│   ├── 6. Slide-Out Cart & Checkout Drawer (#cartSidebar)
│   │   ├── Step 1 (#cartStepCart): Itemized Cart, Quantity Inputs, Remove Button, Subtotal/Delivery/Total
│   │   ├── Step 2 (#cartStepCheckout): Delivery & Payment Form (#checkoutForm)
│   │   └── Step 3 (#cartStepSuccess): Order Confirmation & Receipt (Order ID + Summary)
│   │
│   ├── 7. Contact Us (#contact) ── Store <address> + Validated Message Form (#contactForm)
│   └── 8. About Us & Mission/Vision (#about, .mission-section)
│
└── <footer> Brand Summary, Quick Anchor Links, Copyright & Live Clock (#datetime)
```

### 1.5 Functional & Non-Functional Requirements

#### Functional Requirements
| ID | Requirement | Description | Status |
| :--- | :--- | :--- | :---: |
| `FR-01` | Navigation Menu | Smoothly scroll to `#home`, `#menu`, `#contact`, and `#about`, and open the cart sidebar via `#cartToggle`. | Implemented |
| `FR-02` | Featured Menu | Display at least 5 beverages (7 implemented) with image, name, KRW price, description, and action buttons. | Implemented |
| `FR-03` | Interactive Description | Toggle each menu item's description visibility on click and update button label (`View Description` / `Hide Description`). | Implemented |
| `FR-04` | Dynamic Footer Clock | Automatically display and refresh the current date and time every second. | Implemented |
| `FR-05` | Contact Form Validation | Verify Name, Email, and Message are non-empty and validate email format before showing success feedback. | Implemented |
| `FR-06` | Search / Filter Menu *(Bonus)* | Filter menu cards in real time as the user types and display matching drink counts. | Implemented |
| `FR-07` | Food Item Rating *(Bonus)* | Allow users to rate drinks from 1 to 5 stars and dynamically compute average rating and review count. | Implemented |
| `FR-08` | Shopping Cart & Checkout *(Bonus)* | Add items with quantity, edit/remove items in a slide-out sidebar, calculate KRW 5,000 delivery + total, and generate an order receipt. | Implemented |

#### Non-Functional Requirements
* **Responsiveness:** Must adapt cleanly across desktop (`>768px`), tablet (`≤768px`), and mobile (`≤540px`) viewports without horizontal overflow.
* **Accessibility:** Must support keyboard navigation (`Tab`, `Escape`), visible focus outlines, form label associations, and reduced-motion preferences.
* **Performance & Portability:** Runs directly in any modern browser with zero build tools, frameworks, or external JavaScript libraries.

---

## 2. HTML Structure and Content Design

### 2.1 Semantic HTML5 Architecture
Rather than relying on generic `<div>` containers, [index.html](index.html) uses semantic HTML5 elements to clearly communicate document structure to browsers, developers, and assistive technologies:

* `<header class="site-header">`: Contains the brand logo link inside `.brand-container` and the primary `<nav aria-label="Main Navigation">` menu.
* `<nav>`: Used both in the sticky header and in the footer (`.footer-links`) to group navigation anchor links.
* `<main>`: Wraps all primary page content sections:
  * `<section id="home" class="hero">`: Welcome banner with tagline badge, `<h1>` headline, brief introduction, CTA button, and `<figure class="hero-image">`.
  * `<section class="benefits">`: Three `<article>` cards highlighting *Premium Ingredients*, *Freshly Prepared*, and *Great Taste*.
  * `<section class="featured">`: Three Best Seller `<article class="product-card">` items (*Matcha Latte*, *Hojicha Mousse*, *Signature Milk Tea*) with quick `View Details` triggers.
  * `<section id="menu" class="menu-section">`: Real-time search bar and `#menuGrid` containing 7 beverage `<article class="product-card">` items (*Matcha Latte*, *Signature Milk Tea*, *Signature Coco*, *Taro Milk Tea*, *Black Sesame Mousse*, *Matcha Mousse*, *Hojicha Mousse*). Each card places its photo inside `<figure class="card-image">`, item name in `<h3>`, price in `.price`, hidden description (`hidden` attribute), and action buttons.
  * `<section id="product" class="product-detail" aria-labelledby="detailName">`: Product detail template dynamically promoted into `#productModal` when a beverage is selected. Includes `<figure class="product-detail-image">`, interactive `#starButtons`, `#detailRating`, `#quantity` input, and `Add to Cart` / `Close Details` controls.
  * `<aside id="cartSidebar" class="cart-sidebar">` (inside `#cartOverlay`): Houses the three-step cart experience (`#cartStepCart`, `#cartStepCheckout`, and `#cartStepSuccess`).
  * `<section id="contact" class="contact-section">`: Pairs store contact metadata inside an `<address class="contact-details">` element with `<form id="contactForm" novalidate>`.
  * `<section id="about" class="about-section">` & `<section class="mission-section">`: Brand story with `<figure class="about-image">` and two `<article>` blocks for *Our Mission* and *Our Vision*.
* `<footer>`: Brand wordmark, tagline, quick links, copyright notice, and `<p id="datetime"></p>` for the live JavaScript clock.

### 2.2 Heading Hierarchy & Content Organization
To maintain strict semantic document structure (`<h1>` → `<h2>` → `<h3>`) without visually duplicating the "KOCHA" wordmark already displayed in `images/logo.png` in the header, the single page-level `<h1>` is placed on the Hero headline (`<h1>Sip Good. Feel Good.</h1>`). Subsequent section titles use `<h2>`, and card or sub-panel headings use `<h3>`. Sections follow a top-to-bottom user conversion funnel: **Brand Introduction → Trust Benefits → Best Sellers → Full Menu & Ordering → Contact → Brand Story**.

### 2.3 Navigation Design
The sticky header provides one-click anchor links (`#home`, `#menu`, `#contact`, `#about`) paired with `html { scroll-behavior: smooth; scroll-padding-top: 90px; }` (`130px` on `≤768px`) so scrolled sections land cleanly below the header. The `#cartToggle` link displays a live item counter (`Cart(<span id="cartCount">0</span>)`) and opens the slide-out cart sidebar without leaving the page.

### 2.4 Accessibility Considerations
* **Explicit Form Labels:** Every form control (`#quantity`, `#checkoutName`, `#checkoutEmail`, `#checkoutPhone`, `#checkoutAddress`, `#paymentMethod`, `#name`, `#email`, `#message`) uses `<label for="...">`, and `#searchInput` uses `<label for="searchInput" class="visually-hidden">` so screen readers announce the search field without cluttering the UI.
* **Image Alternatives:** Every `<img>` carries descriptive `alt` text (and `#detailImage` updates its `alt` dynamically when switching products).
* **ARIA Landmarks & Live Feedback:** Includes `aria-label="Main Navigation"` on `<nav>`, `aria-labelledby="detailName"` on `#product` and `#productModal`, `role="dialog"` / `aria-modal="true"` / `aria-hidden` on `#productModal`, `aria-label="Close product details"` on `#closeProductDetail`, `aria-label="Rate this drink"` on `#starButtons`, `aria-live="polite"` on `#formMessage`, and dynamic `aria-invalid="true"` on invalid contact form inputs.
* **Keyboard & Motion Support:** Visible `:focus-visible` outlines on links, buttons, inputs, textareas, and selects; `Escape` key closes the active modal or cart sidebar; and `@media (prefers-reduced-motion: reduce)` disables transitions and animations.

---

## 3. CSS Design and User Interface Development

### 3.1 Color Scheme (`:root` CSS Variables)
All colors, shadows, radii, and transitions are centralized in `:root` at the top of [styles.css](styles.css) to reflect an organic matcha tea house aesthetic with strong foreground-background contrast:

| Variable | Hex / Value | Usage |
| :--- | :--- | :--- |
| `--green-dark` | `#2C3E28` | Headings, hover buttons, footer background, high-contrast badges |
| `--green` | `#40543A` | Primary buttons, prices, interactive links, active borders |
| `--green-mid` | `#8FA37E` | Subtle borders, focus outlines, search input border |
| `--green-light` | `#DCE3D0` | Card borders, dividers, hero gradient start |
| `--green-tint` | `#EBF0E4` | Alternating section backgrounds (Menu, About), price pills |
| `--cream` | `#F7F3EB` | Primary page background, input surfaces, modal canvas |
| `--surface` | `#FFFFFF` | Product cards, forms, order summary, detail card |
| `--accent` | `#B08248` | Section category pills (`.section-tag`) and rating star buttons (`.star-btn`) |
| `--text` / `--text-muted` | `#242820` / `#525B4C` | Body copy and secondary descriptions |

### 3.2 Typography
* **Font Pairing:** Imports **DM Serif Display** for expressive `<h1>` and `<h2>` headings and **Plus Jakarta Sans** for clean, legible body copy, navigation links, prices, and buttons.
* **Fluid Sizing & Readability:** Uses `clamp()` (e.g., `clamp(40px, 5vw, 56px)` on `.hero-content h1` and `clamp(32px, 4vw, 40px)` on section titles) alongside `line-height: 1.65` on `body` for comfortable reading across screen sizes.

### 3.3 Layout Implementation (Flexbox & CSS Grid)
Both modern CSS layout systems are combined intentionally according to each component's structure:

* **Flexbox:**
  * `.site-header` (`justify-content: space-between; align-items: center`) keeps the cropped brand logo and navigation aligned.
  * `.hero` and `.about-section` place text and media side by side with equal `flex: 1` columns.
  * `.product-container` uses `display: flex; flex-wrap: wrap; justify-content: center; gap: 28px` so both the 3 Best Sellers and the 7 Menu items center cleanly on multi-row layouts.
  * `.product-card` uses `flex-direction: column` with `.card-actions { margin-top: auto }` so action buttons always align along the bottom edge regardless of description state.
  * `.cart-sidebar`, `.cart-item`, `#checkoutForm`, and `.detail-actions` align controls vertically and horizontally inside overlays.
* **CSS Grid:**
  * `.benefits` uses `grid-template-columns: repeat(3, 1fr)` for balanced feature cards.
  * `.contact-section` (`1fr 1.1fr`) and `.mission-section` (`1fr 1fr`) align two-column editorial/form blocks.
  * `.product-modal-content #product.modal-product-detail` uses `grid-template-columns: minmax(0, 1fr) minmax(0, 1fr)` to prevent overflow inside the popup modal.

### 3.4 Responsive Design
Two consolidated breakpoints at the end of [styles.css](styles.css) adapt every layout smoothly:
* **Tablet (`@media screen and (max-width: 768px)`):** Stacks `.site-header`, `.hero`, and `.about-section` vertically; adjusts `scroll-padding-top` to `130px`; collapses `.benefits`, `.contact-section`, `.mission-section`, and the product modal into single-column grids (`1fr`); adjusts `.product-card` to 2-up (`calc(50% - 14px)`).
* **Mobile (`@media screen and (max-width: 540px)`):** Expands `.product-card` and `.cart-sidebar` to `100%` width, stacks `.cart-item` vertically, and wraps `.footer-links a` for comfortable tapping.

### 3.5 User Experience & Micro-Interactions
* **Compact Frosted Sticky Header:** Uses `backdrop-filter: blur(12px)` and crops excess transparent padding around `logo.png` inside a `52px` `.logo` container so the sticky bar stays compact (~77px) and never obscures anchored sections.
* **Hover & Interactive States:** Menu cards lift (`translateY(-7px)`) while their images zoom (`scale(1.06)`); buttons lift and darken smoothly; navigation links reveal an underline border; modal entrance uses `@keyframes productModalIn`; and scroll locking (`body.cart-open`, `html.product-modal-open`) prevents background scrolling when overlays are open.

---

## 4. JavaScript Functionality and Interactivity

### 4.1 Data Architecture
All beverage catalog data is stored in the `products` dictionary in [script.js](script.js), mapping each of the 7 drink names to its `price`, `description`, `image`, and `ratings` array. Cart state is managed via the `cart` object (`{ [productName]: { quantity } }`) alongside a constant `DELIVERY_FEE = 5000`.

### 4.2 Required Features
1. **Interactive Menu Description (`toggleDescription(descId)`):**
   Locates the target description paragraph by ID (`desc1`–`desc7`) and its card's `.btn-outline` button via `.closest(".card-content")`. Toggles the native `hidden` attribute and updates the button label between `"View Description"` and `"Hide Description"`.
2. **Dynamic Footer (`updateDateTime()`):**
   Reads `new Date()` formatted with `toLocaleString("en-GB", ...)` (weekday, full date, and 2-digit time) into `#datetime`. Runs immediately on load and refreshes every 1,000 ms via `setInterval(updateDateTime, 1000)`.
3. **Contact Form Validation (`#contactForm`):**
   Uses `novalidate` on `<form id="contactForm">` so validation behaves consistently across browsers:
   * Trims `#name`, `#email`, and `#message` values on `submit`.
   * Marks empty fields with red borders and `aria-invalid="true"` via `setFieldError(field, true)`, displaying `"Please fill in all fields."` in `#formMessage`.
   * Validates email syntax with `isValidEmail()` (`/^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/`) and focuses `#email` if invalid.
   * Clears field errors dynamically on `input` events, shows `"Thank you, <name>! Your message has been sent."` in green on success, and resets the form.

### 4.3 Additional Features (3 Implemented)
4. **Real-Time Search & Result Counter (`#searchInput`):**
   Listens for `input` events, compares each card's `<h3>` text against the trimmed lowercase query, hides non-matching cards (`display = "none"`), and updates `#searchResultCount` (`""`, `"No drinks found."`, `"1 drink found!"`, or `"X drinks found!"`). Also closes `#productModal` automatically if the open drink no longer matches the active search query.
5. **Dynamic Product Detail Modal (`selectProduct()`, `openProductModal()`, `closeProductDetail()`):**
   On startup, `script.js` stores a DOM `Comment` placeholder (`productDetailPlaceholder`), hides `#product`, and constructs `#productModal` (`role="dialog"`, `aria-modal="true"`). Clicking *View Details* or *Order Now* populates `#detailName`, `#detailPrice`, `#detailDescription`, `#detailImage`, resets `#quantity` to `1`, refreshes the star rating display, locks page scroll, and presents `#product` inside the centered modal. Users can close via `×`, `Close Details`, clicking the dark backdrop, or pressing `Escape`.
6. **Interactive Star Rating System (`rateProduct(stars)`, `updateRatingDisplay(productName)`):**
   Validates integer ratings from `1` to `5`, appends the score to `products[currentProduct].ratings`, computes the arithmetic mean using `.reduce()`, updates the 5 `.star-btn` icons (`★` vs `☆`) based on `Math.round(avg)`, and prints `"X.X/5 (N review/reviews)"` in `#detailRating`.
7. **Shopping Cart Sidebar & 3-Step Checkout (`addToCart()`, `updateCartDisplay()`, `showCartStep()`, `placeOrder()`):**
   * **Cart Management:** `addToCart()` adds the selected quantity (minimum `1`), updates the navbar `#cartCount` badge, switches to the cart view, and slides open `#cartSidebar`. `updateCartDisplay()` dynamically builds each `.cart-item` with its image, unit price, live quantity `<input>` (`change` listener), line total, and `Remove` button, and recalculates `#subtotal`, `#deliveryFee` (`KRW 5,000`), and `#total` using `formatKRW()`.
   * **Checkout & Receipt:** `showCheckout()` validates that the cart is non-empty and displays `#checkoutTotal`. On `#checkoutForm` submission, `placeOrder(event)` checks HTML5 validity (`checkValidity()` / `reportValidity()`), generates an order ID (`"KOCHA" + Date.now().toString().slice(-8)`), renders an itemized receipt inside `#cartStepSuccess`, clears `cart`, updates the display, and resets the checkout form.

### 4.4 Technical Justification
* **`defer` Script Loading:** `<script src="script.js" defer></script>` ensures the DOM is fully parsed before element queries run, without blocking HTML rendering.
* **Safe DOM Manipulation:** Cart and receipt items are built using `document.createElement()` and `.textContent` instead of interpolating user input into `innerHTML`, preventing XSS issues when displaying customer names or order details.
* **Zero External Dependencies:** Pure vanilla JavaScript keeps the codebase lightweight, easy to inspect, and directly aligned with Web Programming course objectives.

---

## 5. Testing, Evaluation and Reflection

### 5.1 Functional Testing Summary
The table below records the team's reported test results. Re-run these checks using the exact files and folder structure included in the final ZIP before submission, and update any status that does not pass.

| Test ID | Feature Tested | Test Steps | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `T01` | Anchor Navigation | Click `Home`, `Menu`, `Contact`, and `About Us` in `<nav>` | Smoothly scrolls to each section without header overlap | Scrolls cleanly below sticky header | Pass |
| `T02` | Show/Hide Description | Click `View Description` then `Hide Description` on a menu card | Description reveals/hides and button text toggles | Toggles smoothly on all 7 cards | Pass |
| `T03` | Search & Filter | Type `"Matcha"` then `"Coffee"` in `#searchInput` | Shows 2 cards (`"2 drinks found!"`), then 0 (`"No drinks found."`) | Filters cards and updates counter live | Pass |
| `T04` | Product Modal & Close | Click `Order Now`, then close via `×`, backdrop click, and `Escape` | Modal opens centered with scroll locked; closes cleanly on all 3 triggers | Opens and restores scroll position cleanly | Pass |
| `T05` | Star Rating System | Open a drink modal, click 5 stars, then click 4 stars | Stars light up (`★`) and rating updates to `4.5/5 (2 reviews)` | Average and pluralization update accurately | Pass |
| `T06` | Add to Cart & Edit Qty | Add 2× Matcha Latte, change qty to 3, then click `Remove` | Navbar count updates (`2` → `3` → `0`); totals and empty message update | Totals (`KRW 12,600` + `5,000` delivery) and badge update | Pass |
| `T07` | Checkout & Receipt | Proceed to checkout, fill delivery form, and submit `Place Order` | Displays `Order Successful!` with `KOCHA...` ID, itemized receipt, and clears cart | Receipt generates and cart resets to `0` | Pass |
| `T08` | Contact Validation (Error) | Submit empty form; then enter `test@invalid` as email | Highlights empty/invalid fields in red (`aria-invalid`) and shows red error text | Displays field highlight and specific error messages | Pass |
| `T09` | Contact Validation (Valid) | Fill Name, valid Email (`user@example.com`), and Message, then submit | Shows green thank-you message with user's name and resets inputs | Success message appears and form clears | Pass |
| `T10` | Dynamic Clock & Responsive | Observe `#datetime` for 5 seconds; resize viewport to `768px` and `375px` | Clock updates every second; grids stack cleanly with no horizontal overflow | Clock ticks live; mobile layout adapts cleanly | Pass |

### 5.2 Testing Evidence (Screenshots)
Confirm that each screenshot file listed below is included in the submitted `screenshots/` folder. Remove any image reference for a screenshot that is not included.

1. **Desktop Home, Hero & Full Menu with Live Footer Clock**  
   ![Desktop Home and Menu](screenshots/01-desktop-home-menu.png)

2. **Interactive Menu Description Toggle & Real-Time Search Filter**  
   ![Menu Description and Search](screenshots/02-description-and-search.png)

3. **Product Detail Popup Modal & Interactive Star Rating**  
   ![Product Modal and Rating](screenshots/03-product-modal-rating.png)

4. **Slide-Out Shopping Cart Sidebar with Live Subtotal & Delivery Calculation**  
   ![Shopping Cart Sidebar](screenshots/04-cart-sidebar.png)

5. **Simulated Checkout & Order Confirmation Receipt**  
   ![Checkout and Order Receipt](screenshots/05-checkout-receipt.png)

6. **Contact Form Validation (Error Highlighting & Success Feedback)**  
   ![Contact Form Validation](screenshots/06-contact-validation.png)

7. **Mobile Responsive View (`≤540px` Viewport)**  
   ![Mobile Responsive Layout](screenshots/07-mobile-responsive.png)

### 5.3 Evaluation of Functionality & Usability Analysis
* **Functionality Evaluation:** All 3 mandatory JavaScript requirements and 3 bonus features work together without console errors. State transitions between the menu grid, product modal, and 3-step cart sidebar feel seamless, and input validation prevents invalid submissions in both the contact and checkout forms.
* **Usability Analysis:** The soft cream/matcha palette (`#F7F3EB` / `#40543A`) creates strong visual hierarchy and readability. Immediate feedback cues—such as live search counts, badge counters on `Cart(N)`, `Escape` key support, and inline validation messages—reduce user friction.
* **Iterative Refinements Performed:** During final testing and code review, we restored a single semantic `<h1>` on the Hero headline (avoiding visual duplication with the logo), cropped excess transparent padding around the header logo via CSS so anchored sections are never covered by the sticky bar, consolidated ~333 lines of duplicate/obsolete CSS, added `select:focus-visible`, and fixed a hover style conflict on the cart's `Remove` button.

### 5.4 Limitations
* **No Data Persistence:** Cart contents and customer ratings live only in JavaScript memory (`cart` and `products[name].ratings`), so refreshing the browser resets the cart and review counts.
* **Simulated Backend Operations:** Both the checkout order placement and the contact form run entirely client-side without connecting to a server, database, email API, or real payment gateway.
* **Unlimited Ratings per Session:** Without user accounts or session tracking, a single visitor can submit multiple ratings for the same drink.
* **Fixed Beverage Options:** Drinks do not currently include size, ice level, sweetness, or topping customization options.

### 5.5 Recommendations for Future Improvements
* **Persistence with `localStorage` or Backend API:** Save cart items and user ratings in `localStorage` (or a REST API + database) so data survives page reloads.
* **Drink Customization:** Add radio/checkbox options inside `#productModal` for cup size, sweetness, ice level, and toppings (e.g., tapioca pearls, extra cheese foam) with dynamic price adjustments.
* **Category Filters & Dark/Light Mode:** Add quick category filter pills (*Matcha*, *Milk Tea*, *Mousse*) and a CSS variable-powered Dark/Light theme toggle.
* **User Accounts & Order History:** Allow logged-in customers to track past orders and restrict ratings to one verified review per purchase.

---

## 6. Division of Tasks

| Team Member | Assigned Responsibilities |
| :--- | :--- |
| **Yu Shen & Mariana Portillo Hernandez** | • Planned website architecture, sitemap, user flow, and requirements.<br>• Built semantic HTML5 structure (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<figure>`, `<address>`, `<footer>`) and accessibility attributes (`for`, `alt`, ARIA attributes).<br>• Designed and refined `styles.css`: color palette variables, Google Fonts typography, Flexbox/Grid layouts, hover animations, responsive breakpoints (`768px`, `540px`), and CSS cleanup/optimization. |
| **Iida** | • Built `toggleDescription()` for menu descriptions and `selectProduct()` for product selection.<br>• Implemented the `#searchInput` real-time drink filter and `#searchResultCount` feedback.<br>• Built the interactive 1–5 star rating system (`rateProduct()`, `updateRatingDisplay()`) and the `#productModal` popup experience. |
| **Zhi Min** | • Built the slide-out shopping cart sidebar (`#cartSidebar`) and live navbar `#cartCount` badge.<br>• Implemented `addToCart()`, `updateCartDisplay()` (dynamic items, quantity updates, item removal, subtotal + KRW 5,000 delivery fee).<br>• Implemented the 3-step checkout simulation (`showCheckout()`, `placeOrder()`) with Order ID generation and itemized receipt. |
| **Cheau Si** | • Implemented the live footer clock (`updateDateTime()`, `setInterval`) showing current date and time.<br>• Built `#contactForm` validation (`isValidEmail()`, `setFieldError()`, `showFormMessage()`), highlighting invalid fields in red, displaying live feedback, and resetting on valid submission. |

---

## 7. How to Run the Project

1. Download and extract the project `.zip` archive.
2. Keep `index.html`, `styles.css`, `script.js`, `README.md`, `images/`, and `screenshots/` together in the same root folder.
3. Double-click `index.html` (or open it with Live Server) in any modern browser (Chrome, Edge, Firefox, or Safari).
