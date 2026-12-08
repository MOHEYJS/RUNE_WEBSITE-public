# RUNE Website

## Project Overview

RUNE is a static, multi-page website for a contemporary footwear brand presented in the source metadata as a Qatari brand. It introduces the brand and its footwear collections, displays sample product cards, and provides informational pages for sizing, shoe care, frequently asked questions, and contacting the brand.

The site is intended for prospective customers looking to learn about RUNE and browse its on-page footwear presentation. It is a frontend-only website: product cards are presentation content, not a connected store, and the repository does not include order processing, a backend, or a database.

## Screenshots

The following supplied screenshots show desktop page views. They are included as provided and are stored beside this README.

### Homepage and footwear presentation

![RUNE homepage](<Screenshot From 2026-12-08 15-40-03.webp>)

![Homepage introduction and collection preview](<Screenshot From 2026-12-08 15-40-19.webp>)

![Footwear collection cards](<Screenshot From 2026-12-08 15-40-24.webp>)

![Sample product cards](<Screenshot From 2026-12-08 15-40-31.webp>)

![Brand campaign section](<Screenshot From 2026-12-08 15-40-35.webp>)

![Customer testimonials and promotional section](<Screenshot From 2026-12-08 15-40-39.webp>)

### About RUNE

![About RUNE, vision, and mission](<Screenshot From 2026-12-08 15-40-54.webp>)

![RUNE story and values](<Screenshot From 2026-12-08 15-40-58.webp>)

### Customer information pages

![Size guide](<Screenshot From 2026-12-08 15-41-10.webp>)

![Shoe care guidance](<Screenshot From 2026-12-08 15-41-17.webp>)

### Contact page

![Contact page introduction](<Screenshot From 2026-12-08 15-41-25.webp>)

![Contact form](<Screenshot From 2026-12-08 15-41-28.webp>)

There is no supplied screenshot of the FAQ page; it is documented from its HTML source below.

## Features

- Homepage with brand messaging, collection artwork, sample sneaker cards, testimonials, and promotional sections.
- Separate About, FAQ, Size Guide, Shoe Care, and Contact pages.
- Shared navigation and footer markup across the HTML pages.
- Responsive layout built with Bootstrap utilities and custom CSS breakpoints.
- Responsive offcanvas navigation, scroll-sensitive navbar styling, and smooth scrolling to valid page anchors.
- Swiper-based announcement ticker, collection and testimonial carousels, and a mobile product-card slider on the homepage.
- AOS entrance animations and a page-loading overlay.
- Contact form fields for name, email, phone number, and message, with browser-native required-field validation.

The product cards, prices, collection links, search, bag, profile, language selector, and several footer links are not connected to store, account, search, or localization services. The contact form has no server-side processing, and the contact details on the page include `[To be added]` placeholders.

## Technologies Used

### Frontend

- HTML5
- CSS3
- Browser-side JavaScript

### Backend

- None. The repository contains no server-side application.

### Database

- None. No database configuration, schema, migrations, or seed data are present.

### Frameworks & Libraries

- Bootstrap 5.3.3 for layout and responsive UI components.
- Bootstrap Icons 1.11.3 for interface icons.
- jQuery 3.7.1 for the offcanvas navigation interaction.
- Swiper 12 for the page sliders.
- AOS 2.3.1 (Animate On Scroll) for entrance animations.
- Locally stored Gotham, Manrope, and Montserrat font files.

### Tools & APIs

- No application API or external data service is implemented.
- The frontend libraries and stylesheets are loaded from jsDelivr, unpkg, and code.jquery.com CDNs.
- The homepage hero video is served from the repository at `video/hero.mp4`.

## Project Structure

```text
.
├── index.html                 # Homepage and static product/collection presentation
├── about.html                 # Brand overview, story, vision, mission, and values
├── FAQ.html                   # Static customer questions and answers
├── size-guide.html            # Foot-measuring instructions and size table
├── shoe-care.html             # Static footwear care instructions
├── contuctUs.html             # Contact information and contact form (filename as provided)
├── css/
│   └── style.css              # Shared styles, fonts, and responsive adjustments
├── Fonts/                     # Locally hosted font files
├── images/                    # Brand, collection, product, and payment-logo assets
├── video/
│   └── hero.mp4               # Homepage hero video asset
├── js/
│   ├── 1-aos-random-animations.js # Adds AOS attributes to eligible elements
│   ├── 2-handleScrollTo.js        # Smooth scrolling to valid hash targets
│   ├── script.js                  # Runs page-level JavaScript initialization
│   └── script/
│       ├── 1-navbar-shrink.js     # Navbar styling on scroll
│       ├── 4-loading-overlay.js   # Loading overlay removal and AOS startup
│       └── slider.js              # Swiper slider setup
└── documentation/
    ├── README.md              # This documentation
    └── *.webp                 # Supplied website screenshots
```

## Application Architecture

This is a static multi-page frontend. Each HTML file contains its page content and shared site chrome, and loads local styles and scripts alongside browser libraries from CDNs. A static web server serves the files; there is no client-side application router or build-generated bundle.

The scripts expose some helpers on `window.App`. `js/script.js` invokes available initialization functions, while the feature scripts handle navbar scrolling, loading and animation setup, and Swiper instances. The product slider creates card copies for the mobile slider below 768 pixels and uses the regular card grid at wider widths. Browser-native HTML validation is used by the required contact form fields.

There are no backend routes, controllers, models, middleware, authentication, authorization, or database interactions in this repository.

## How It Works

1. A browser requests an HTML page from a static server rooted at the project directory.
2. The page loads its local images, video, fonts, stylesheet, and external frontend dependencies.
3. Visitors read the brand and product presentation or navigate to one of the static customer-information pages.
4. On smaller viewports, Bootstrap and custom CSS adapt the layout; JavaScript initializes the offcanvas menu and homepage mobile product slider.
5. Visitors can enter contact details in the form. It is marked as a `POST` form with `action="#"`, but there is no application endpoint to receive or process submissions.

## Installation & Setup

### Prerequisites

- Python 3 for the example local static server.
- A modern browser.
- Internet access to load the CDN-hosted libraries and stylesheets.

There is no `package.json`, Composer manifest, dependency installation step, or build command in the repository.

### Run locally

From the repository root, start Python's built-in static server:

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000> to view the homepage. Serve the repository root because the pages use root-relative paths such as `/css/style.css` and `/images/...`. Stop the server with `Ctrl+C`.

There is no database to create and no migration or seeding command.

## Configuration

The project does not define environment variables or use a `.env` file. Page copy, product-card content, prices, and metadata are written directly in the HTML. Styling is defined in `css/style.css`; the external library versions and CDN URLs are declared in the HTML pages.

No application credentials, API keys, or secrets are required by the source. Internet access is needed for the CDN dependencies.

## Main Features Explained

### Homepage and product presentation

`index.html` presents RUNE's brand messaging, three named collection cards, and static sneaker cards with descriptions and displayed QAR prices. Swiper is configured for the collection, announcement ticker, and mobile product presentation. These cards are not connected to product inventory, a checkout, or shopping-bag behavior.

### Brand information

`about.html` contains the “Who We Are” overview, brand story, vision, mission, and values as static page content.

### Customer information

`FAQ.html` contains a list of static questions and answers, `size-guide.html` shows foot-measuring instructions and a size table, and `shoe-care.html` provides written care steps. The current size table repeats the same `37` / `22.5 CM` pair in each displayed row; it should not be treated as a complete size conversion chart.

### Contact form

`contuctUs.html` displays contact information and a form with required first name, last name, email, phone number, and message fields. The HTML form posts to `#`; no backend or submission handler is included, so it does not deliver or store a message. The displayed email, phone/WhatsApp number, and customer service hours include placeholders.

### Responsive layout and motion

Bootstrap's responsive grid and offcanvas component are combined with custom CSS rules, including breakpoints at 500 and 768 pixels. The supplied screenshots show desktop views; mobile behavior is described from source code, not verified by supplied mobile screenshots. AOS attributes are applied by the local scripts, and a loading overlay is removed after page load or its fallback timeout.

## Database Design

No database is included. There are no tables, relationships, foreign keys, migrations, or seeders.

## API Documentation

No application API endpoints are implemented, so there are no request/response formats or API authentication requirements to document. The contact form's `POST` markup targets `#` and is not a backend API.

## Future Improvements

The following are suggestions, not implemented features:

- Connect the contact form to a real submission endpoint and provide clear success and error feedback.
- Implement product detail, search, account, shopping-bag, and checkout functionality if the site is intended to operate as an online store.
- Replace placeholder navigation, social destinations, and contact details with verified destinations and information.
- Populate the size chart with accurate, distinct size measurements.
- Add mobile screenshots and test responsive layouts on target devices.
- Include the missing stylesheet currently referenced by the HTML pages and the missing social-sharing image referenced in page metadata.

## Author

The page metadata names **RUNE** as the author/brand. No individual developer or maintainer is identified in the project files.

## Verification Notes

- The 12 WebP screenshots referenced above are present in `documentation/`.
- All six HTML pages reference `/css/about.css`, but that file is not present in the repository snapshot; the shared `css/style.css` file is present.
- The page metadata references `/images/logo_og.png`, which is not present in the repository snapshot.
- No FAQ screenshot was supplied. No screenshots were captured or altered for this documentation.
