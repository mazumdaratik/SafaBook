<<<<<<< HEAD
# SafaBook-inspired bilingual book landing page

A responsive, static HTML/CSS/JavaScript landing page with four sections: bestseller combo, two featured titles, a 2x2 individual-book grid, and order details. Bengali and English copy are included.

## Project structure

```text
safabook-landing-project/
├── index.html
├── README.md
└── assets/
    ├── favicon.svg
    ├── css/
    │   └── styles.css
    ├── js/
    │   └── script.js
    └── images/
        └── README.txt
```

## Run locally

No build tools or dependencies are required. Open `index.html` in a modern browser, or serve this folder with any static web server.

## Customize products and prices

Edit the `products` object near the top of `assets/js/script.js`. The sample names and prices are placeholders. Adjust the default cart quantities in the `cart` object if needed.

## Add book images

Place images in `assets/images/` and follow the instructions in `assets/images/README.txt`. Replace the corresponding `.image-slot` markup in `index.html` with an `<img>` element.

## Configure order receiving

The checkout is currently a front-end demo. It calculates totals and downloads an order summary text file. In `assets/js/script.js`, set the `whatsapp` variable to your WhatsApp number in international format (digits only, including country code) to open a pre-filled WhatsApp order message. For production use, connect a trusted order backend or e-commerce checkout and validate orders server-side.

## Notes

- Responsive desktop and mobile layouts.
- Google Fonts are loaded remotely; a system-font fallback is provided.
- Sample prices, delivery fees, page branding, and book details should be reviewed before publishing.
=======
# SafaBook
Book Selling Website for Safabook
>>>>>>> 45779912316383dbb28ed81ace3e497050a369be
