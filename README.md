# Everyday Store

A responsive, Apple-inspired general-store demo built with React and Vite. Browse and filter the catalog, search, view product details, save favorites, manage a persistent shopping bag, and try the clearly labeled demo checkout.

## Run locally

```sh
npm install
npm run dev
```

Build with `npm run build`.

## Architecture and production readiness

The current architecture is a client-side storefront: catalog data and presentation live in `src/main.jsx`; bag and favorites persist in browser local storage. The checkout and newsletter are demonstrations only: they do not submit, place orders, process payments, reserve stock, or send email. Product details, prices, images, and policies are illustrative.

Before selling, connect a commerce backend or platform for a managed catalog, inventory, authoritative pricing, taxes, shipping, orders, customer accounts and notifications. Use a reputable hosted payment provider; never collect raw card details yourself. Add real store policies, contact details, privacy/consent handling, authentication, server-side validation, security controls and end-to-end tests. Replace example catalog data and verify image licenses before commercial use.

Design research: [Apple Human Interface Guidelines — Design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles) and [ecommerce website structure](https://digitalcommerce.com/ecommerce-website-structure/). The design emphasizes clear hierarchy, familiar controls, feedback, responsive layouts, and content-first presentation.
