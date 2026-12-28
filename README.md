# Fashion Storefront

Browse a catalogue of 132 products, filter by preference, inspect sizes and reviews, then add items to a cart or wishlist. This project focuses on how a storefront coordinates navigation, shared state and a local mock API.

**React 18 · Redux Toolkit · React Router · Vite · Tailwind CSS · JSON Server**

## One shopping session

```mermaid
flowchart LR
  A["Search or filter"] --> B["JSON Server"]
  B --> C["Product detail"]
  C --> D["Cart"]
  C --> E["Wishlist"]
```

**Try it locally** — Open a product from the filtered list, select an available size and add it to the cart. Change the quantity and check that the subtotal changes with it. The [Redux store](Frontend/src/store.js) connects the cart, wishlist and account state.

## Start the storefront

Install Node.js and npm, then run these commands from the repository root.

```bash
cd Frontend
npm install
npm start
```

The [start script](Frontend/package.json) runs Vite and JSON Server together. Open the URL printed by Vite, typically [localhost:5173](http://localhost:5173/shop). Check [the products endpoint](http://localhost:8080/products) if the catalogue is empty. Keep port 8080 available.

The separate `Backend/` directory contains an experimental MongoDB script. The storefront uses JSON Server and runs independently of that script.

## Explore the code

| Try this | Follow the implementation |
| --- | --- |
| Narrow the product list and move between pages | [Shop](Frontend/src/pages/Shop.jsx) and [Filters](Frontend/src/components/Filters.jsx) |
| Inspect a product and select a size | [Product detail](Frontend/src/pages/SingleProduct.jsx) |
| Change the quantity and inspect totals | [Cart state](Frontend/src/features/cart/cartSlice.js) and [totals](Frontend/src/components/CartTotals.jsx) |
| Save a product for later | [Wishlist state](Frontend/src/features/wishlist/wishlistSlice.js) |

[App.jsx](Frontend/src/App.jsx) defines routes including `/shop`, `/search`, `/cart`, `/wishlist` and `/order-history`. Run `npm run build` in `Frontend` to build the client. It still needs the API at runtime.

## Demo data

Use fictional account details only. JSON Server writes records to `Frontend/src/data/db.json`, including unencrypted account fields. Keep the service local and review changes to that file before committing. The order flow demonstrates the UI and does not process a real payment.
