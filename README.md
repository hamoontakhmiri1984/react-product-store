# React Product Store

A frontend case study for browsing a product catalogue using the public [DummyJSON Products API](https://dummyjson.com/docs/products).

> **Project scope:** This repository contains the client application. Product data comes from DummyJSON; this is not a custom commerce backend and does not implement order processing or payments.

## What it demonstrates

- Product search with a debounced query.
- Category and brand filters, sorting, price range, and stock filtering.
- Paginated product results and a product detail modal.
- A persistent shopping cart with quantity controls.
- Responsive desktop and mobile layouts, including a mobile filter drawer.
- Dark and light themes.

## Technical decisions

### Server state — TanStack Query

Product requests are isolated in `productService.ts`, with query keys centralized in `queryKeys.ts`. The products query uses a 60-second `staleTime` and `keepPreviousData` so cached results can be reused and the previous page remains visible while a new page is loading.

### URL-backed page state

`useProductsPageState` owns the search term, sort order, filters, and pagination. It initializes from URL parameters and keeps the URL synchronized with the current page state. Search is debounced before updating the query state to avoid issuing a request on every keystroke.

### Cart state — Zustand

The cart is managed independently from server data. The persist middleware stores only the cart items in localStorage. Total item count and total price are derived through selectors rather than duplicated in persisted state.

### Separation of concerns

API access, query keys, page state, selectors, UI components, and cart state live in separate modules. This keeps API concerns out of presentational components and makes the main state flows easier to follow.

## Tech stack

- **Frontend:** React 19.2, TypeScript, Vite 7, Tailwind CSS 4
- **Server state:** TanStack Query 5
- **Client state:** Zustand 5
- **HTTP:** Axios
- **UI components:** Material UI

## API

The application consumes the public DummyJSON API:

- `/products`
- `/products/search`
- `/products/category/:category`

The API is external to this repository. Filtering and page-state behavior should be understood in the context of the available DummyJSON endpoints and the client implementation.

## Run locally

Requirements: Node.js and npm.

```bash
npm ci
npm run dev
```

Useful checks:

```bash
npm run build
npm run lint
```

**Testing status:** The current package scripts provide build and lint checks; a dedicated automated test suite is not yet configured.

## Repository

https://github.com/hamoontakhmiri1984/react-product-store

## Demo

The previous README listed https://react-product-store-zeta.vercel.app/. Its current availability has not been verified, so it is not presented here as a confirmed live demo.
