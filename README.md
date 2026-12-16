# ShopVerse AI prototype

A responsive, standalone shopping prototype with interactive product models and browser-local catalogue management.

## Open it

Open index.html directly in a modern browser. No build or install step is needed.

## Admin portal

Choose Admin portal in the top-right role menu. Sign in with the credentials provided for this prototype. Add products with a photo, category, price, and available quantity. Added products appear in the marketplace and persist in this browser using local storage.

The admin credentials are hardcoded in the client-side prototype for convenience. This is not production authentication. Product data and photos stay in this browser and are not synced to a server.

## Files

- index.html — app pages and forms
- styles.css — responsive layout and visual design
- app.js — catalogue, interactions, product models, and admin management
- package.json — optional local-server command

## Product model interactions

Click a product image or title to open its procedural 3D model. Drag to rotate and scroll to zoom. Product photos uploaded in Admin are resized and displayed in catalogue cards. 3D models are category-based prototype geometry, not manufacturer CAD files.

Cart and wishlist persist in local storage. Checkout is a sandbox flow. Trend charts, orders, and warranty certificates are illustrative sample data. No payment, backend, authentication service, or blockchain is connected.
