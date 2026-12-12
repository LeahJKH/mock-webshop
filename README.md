# Mock webshop

A front-end-only webshop built as a practice project. It shows a small catalogue of vintage items as product cards (image, title, description, price and previous price) with a navigation bar and category section. The products come from a local JSON file, so there is no backend, cart or checkout.

**Live:** https://leahjkh.github.io/mock-webshop/

## Tech

- React 19 and React Router
- Vite
- CSS modules and plain CSS
- Deployed to GitHub Pages with `gh-pages`

## Run it locally

You need Node.js and npm.

```bash
git clone https://github.com/LeahJKH/mock-webshop.git
cd mock-webshop
npm install
npm run dev
```

Vite prints the local address (usually http://localhost:5173). Other scripts: `npm run build`, `npm run preview`, `npm run lint`, `npm run deploy` (builds and publishes to GitHub Pages).

## Project structure

- `src/routes/` pages (home, all items)
- `src/components/` navbar, product cards, categories
- `src/json/productsNew.json` the product data
- `public/images/` product images

## Notes

This is a learning project. The shop is fictional and nothing can be bought.
