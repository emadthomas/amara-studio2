# Amara Studio

A single-page e-commerce site (storefront + password-protected admin panel) built with React, Vite, Tailwind CSS, and Lucide icons. No backend, no database, no sign-ups required — just a static site you can host anywhere for free.

## 1. Run it on your laptop (VS Code)

**Requirements:** [Node.js](https://nodejs.org) installed (LTS version).

1. Open this folder in VS Code and open a terminal (`` Ctrl+` ``).
2. Install dependencies:
   ```
   npm install
   ```
3. Start the local dev server:
   ```
   npm run dev
   ```
4. Open the printed link (usually `http://localhost:5173`).

Tap **Admin** in the top nav (password `amara2026` — change it in `src/App.jsx` by editing the `ADMIN_PASSWORD` constant near the top of the file) to add products or view orders.

## 2. Upload it to GitHub

1. Create a free account at [github.com](https://github.com) if needed.
2. Click **+ > New repository**, name it, keep it public, don't add a README, click **Create repository**.
3. In VS Code's terminal (make sure you're inside this project folder, the one with `package.json` in it):
   ```
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
   git push -u origin main
   ```

## 3. Deploy it for free

### Vercel (recommended)
1. Go to [vercel.com](https://vercel.com), sign up with GitHub.
2. **Add New... > Project**, select your repo.
3. Leave settings as default (it auto-detects Vite), click **Deploy**.
4. You get a free live link like `your-project.vercel.app`, which redeploys automatically every time you push to GitHub.

### Netlify
1. [netlify.com](https://netlify.com), sign up with GitHub.
2. **Add new site > Import an existing project**, choose your repo.
3. Build command: `npm run build` — Publish directory: `dist`.
4. Deploy — free link like `your-project.netlify.app`.

## How this version works — important to understand

There's no server or database behind this site. Everything — the product catalog, the cart, and every order — lives only in the browser's memory for as long as that tab stays open. In practice that means:

- **Refreshing the page resets everything** — the catalog goes back to the 6 starter products, and any orders placed disappear.
- **Nothing is shared between visitors or devices.** If you add a product from your laptop, a customer on their phone will not see it — they're each running their own independent copy of the site in their own browser.
- **Orders customers place don't reach you anywhere** — there's no way for you to actually receive or see them from a different device than the one that placed them.

This setup is great for showing off the design and demoing how it works, but it isn't yet usable as a real running store, since a store needs the catalog and orders to be the same for everyone who visits.

**When you're ready for a real live store** (same products for every visitor, orders that actually reach you from any customer, on any device), the site needs a small shared database behind it. I can wire that back in whenever you want — either Firebase (fastest, but Google now requires linking a card to use its photo storage, though it stays free within normal use) or a combination like Firestore + Cloudinary that avoids needing a card at all. Just let me know.
