# ShopVault — E-Commerce Product Catalog

A production-ready **Web Development Capstone** project: a modular React SPA with client-side routing, performance optimizations, and one-click deployment to modern hosting platforms.

## Live Demo

Deploy to get your public URL (see [Deployment](#deployment) below).

## Features

- **Modular architecture** — Pages, components, hooks, context, utils, and data layers
- **Client-side routing** — React Router v6 with nested layouts and dynamic product routes
- **Shopping cart** — Context API + useReducer for global cart state
- **Product catalog** — Search, category filters, and sorting
- **Performance** — Code splitting, minified bundles, lazy-loaded images with skeletons
- **Deployment ready** — Configs for Vercel, Netlify, and Render

## Tech Stack

| Layer      | Technology        |
|------------|-------------------|
| UI         | React 18          |
| Routing    | React Router v6   |
| Build      | Vite 5            |
| Styling    | CSS (design tokens) |
| Images     | Unsplash CDN (optimized query params) |

## Project Structure

```
src/
├── components/
│   ├── layout/      Header, Footer, Layout shell
│   ├── products/    ProductCard, ProductGrid, ProductFilters
│   ├── cart/        CartItem
│   └── ui/          OptimizedImage
├── pages/           Home, ProductList, ProductDetail, Cart, About, NotFound
├── routes/          AppRouter (route definitions)
├── context/         CartContext
├── hooks/           useProductFilters
├── data/            products.js
├── utils/           formatCurrency
└── styles/          variables.css, index.css
```

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

### Production Build

```bash
npm run build
npm run preview
```

## Deployment

### Vercel (Recommended)

1. Push this project to GitHub
2. Go to [vercel.com](https://vercel.com) → **Add New Project**
3. Import your repository — Vercel auto-detects Vite
4. Click **Deploy** — your live URL will be `https://your-project.vercel.app`

Or use the CLI:

```bash
npm i -g vercel
vercel
```

### Netlify

1. Push to GitHub
2. [app.netlify.com](https://app.netlify.com) → **Add new site** → Import repo
3. Build command: `npm run build` | Publish directory: `dist`

### Render

1. Push to GitHub
2. [render.com](https://render.com) → **New Static Site**
3. Connect repo — Render reads `render.yaml` automatically

All platforms use SPA fallback so client-side routes (`/products`, `/cart`, etc.) work on refresh.

## Routes

| Path              | Page              |
|-------------------|-------------------|
| `/`               | Home              |
| `/products`       | Product catalog   |
| `/products/:id`   | Product detail    |
| `/cart`           | Shopping cart     |
| `/about`          | Architecture docs |

## License

MIT — Built for educational capstone purposes.
