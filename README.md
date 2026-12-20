# ecommerce_sanity_stripe

A headphone store built with Next.js. Products and banners are managed in Sanity, and payment goes through Stripe Checkout.

## Features

- Home page with a hero banner, product list and footer banner, all loaded from Sanity
- Product pages with an image gallery, quantity selector and related products
- Cart panel with quantity changes, item removal and a subtotal
- Stripe Checkout session created in an API route
- Success page that clears the cart

## Built with

- Next.js and React
- Sanity client and Sanity Studio
- Stripe
- react-hot-toast, react-icons, canvas-confetti

## Project structure

- `pages/`: home, product and success pages
- `pages/api/stripe.js`: creates the checkout session
- `components/`: layout, banners, product card and cart
- `context/StateContext.js`: cart state
- `lib/`: Sanity client, Stripe loader and confetti
- `sanity_ecommerce/`: Sanity Studio with the product and banner schemas

## Getting started

1. Create a Sanity project and set its ID and dataset in `sanity_ecommerce/sanity.json`.
2. Start the Studio and add products and a banner. It needs the Sanity CLI (`@sanity/cli`):

```bash
cd sanity_ecommerce
npm install
npm start
```

3. In `pages/api/stripe.js`, replace the shipping rate IDs with ones from your Stripe account, and the project ID in the Sanity image address with your own.
4. Copy `.env.example` to `.env.local` in the root folder, fill it in and start the store:

```bash
npm install
npm run dev
```

The store uses http://localhost:3000 by default.

## Environment variables

- `NEXT_PUBLIC_SANITY_PROJECT_ID`: Sanity project ID
- `NEXT_PUBLIC_SANITY_DATASET`: Sanity dataset name
- `NEXT_PUBLIC_SANITY_TOKEN`: Sanity API token
- `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`: Stripe publishable key
- `NEXT_PUBLIC_STRIPE_SECRET_KEY`: Stripe secret key, used in the API route

Next.js can expose variables that start with `NEXT_PUBLIC_` to the browser. The Sanity token is used in code that runs there, so use a read-only token. Rename the Stripe secret key variable without the prefix before any real use.

## Status and limitations

- Learning project from 2022. It uses older library versions.
- Prices are taken from the cart data sent by the browser and are not checked on the server.
- The cancel address used for Stripe Checkout has no page.

## Credits

The "JSM Headphones" and "JS Mastery Store" branding comes from the JavaScript Mastery tutorial project that this follows.
