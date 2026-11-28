# E-Prova - Graduation Project

E-Prova is a fashion e-commerce platform with an AI virtual try-on feature: a shopper uploads a photo of themselves and sees how a garment looks on them before buying.

**Live demo:** https://e-prova-ten.vercel.app/e-prova/home

## Repository contents

| Path | What it is |
| --- | --- |
| `E-ProvaUI` | The web frontend: React 19 + Vite, Tailwind CSS, Material UI, Stripe payments |
| `Presentation - Virtual Try-On System.pdf` / `.pptx` | Graduation project presentation describing the system |

## Features

- Product browsing by brand and category, new arrivals, and search
- AI virtual try-on: upload your photo to preview a product on yourself
- Cart, wishlist, and checkout with Stripe
- User accounts and order history
- Admin area for managing the catalog

## Tech stack

React 19, Vite 6, Tailwind CSS 3, Material UI 6, TanStack Query, Axios, Formik + Yup, Framer Motion, Stripe

The frontend talks to a hosted REST API (`https://e-prova.vercel.app`). Setup instructions live in `E-ProvaUI/README.md`.
