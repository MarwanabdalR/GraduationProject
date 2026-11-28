# E-Prova UI

The web frontend for E-Prova, a fashion e-commerce platform with AI virtual try-on. Built with React 19 and Vite.

**Live demo:** https://e-prova-ten.vercel.app/e-prova/home

## Features

- Browse products, brands, and new arrivals with search
- AI virtual try-on: upload a photo of yourself and preview how a product looks on you
- Cart and wishlist
- Checkout with Stripe
- Authentication and order history
- Admin pages for catalog management

## Tech stack

- React 19 + Vite 6 (JavaScript)
- Tailwind CSS 3 + Material UI 6 + Flowbite
- TanStack Query + Axios for data fetching
- Formik + Yup for forms and validation
- Framer Motion, Swiper, react-hot-toast
- Stripe (`@stripe/react-stripe-js`) for payments

## Getting started

```bash
npm install
npm run dev
```

The app expects the E-Prova backend API at `https://e-prova.vercel.app` (see `src/Pages` for the endpoint usage).

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server with HMR |
| `npm run build` | Production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |
