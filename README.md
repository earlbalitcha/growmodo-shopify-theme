# SHOP.CO — Shopify theme (Growmodo assessment)

Online Store **2.0** theme built from the [SHOP.CO Figma community template](https://www.figma.com/community/file/1273571982885059508): homepage, collection, product (PDP), cart, search, pages, blog, policies, and supporting layouts. Sections are **editable in the theme editor**; storefront copy uses **locale** keys where applicable.

---

## Live demo URL (do this before you submit)

You need the theme **on a Shopify store** and a **shareable storefront URL**.

### A. Push the theme to your development store

1. Install [Shopify CLI](https://shopify.dev/docs/api/shopify-cli) and log in:  
   `shopify auth login`
2. In this project folder:  
   `shopify theme push`  
   Choose your **development store** and either **create a new unpublished theme** or update an existing one.

### B. Get a URL reviewers can open

**Option 1 — Theme preview (good for “unpublished” themes)**  

1. Shopify admin → **Online store** → **Themes**.  
2. On your pushed theme, open the **⋯** menu → **Preview** (or **View your store** if it’s published).  
3. Copy the URL from the browser. It will look like:  
   `https://YOUR-STORE.myshopify.com/?preview_theme_id=THEME_ID`  
   That is your **live demo URL** for an unpublished theme.

**Option 2 — Published storefront**  

1. In **Themes**, use **Publish** on this theme.  
2. Your demo URL is your normal store URL (custom domain or `https://YOUR-STORE.myshopify.com`).

**Option 3 — Local development only (not enough for submission)**  

`shopify theme dev` gives a tunnel/preview for **your machine**; for the assessment, still do **A + B** so anyone can open the store without your laptop.

> **Replace** `YOUR_DEMO_URL` in your submission text box with the real link from B.

---

## GitHub upload (first time from this folder)

If `git status` works here, skip `git init`.

1. **Create an empty repository** on GitHub (no README/license if you will push this repo as-is): e.g. `github.com/you/growmodo-shopify-theme`.
2. In PowerShell (this project root):

```powershell
git init
git add .
git commit -m "Initial commit: SHOP.CO Shopify theme"
git branch -M main
git remote add origin https://github.com/YOU/YOUR-REPO.git
git push -u origin main
```

3. Use **SSH** instead of HTTPS if you prefer:  
   `git remote add origin git@github.com:YOU/YOUR-REPO.git`

> **Secrets:** never commit API keys, `.env`, or private app tokens. This theme’s `.gitignore` already ignores `.shopify/` CLI metadata.

---

## What to paste in the assessment submission box

Use a short list like:

1. **Theme code:** `https://github.com/YOU/YOUR-REPO`  
2. **Live demo:** `https://YOUR-STORE.myshopify.com/?preview_theme_id=...` (or your published URL)  
3. **Note:** Collaborator email for the Shopify store *only if* they asked for staff access instead of a public preview.

---

## Development process (brief)

- **Design:** Figma SHOP.CO file as the visual reference; layout and components implemented as **sections** (`shopco-*`) and **snippets**, with **JSON templates** for OS 2.0 (Liquid-only where Shopify requires it, e.g. `templates/policy.liquid`).
- **Build:** Liquid + scoped `{% stylesheet %}` / `{% javascript %}`, shared layout in `layout/theme.liquid`, global rules in `assets/critical.css`.
- **Content:** Products, collections, menus, policies, and pages are **managed in Shopify admin**; the theme reads them dynamically.
- **Quality:** Responsive pass (mobile / tablet / desktop), keyboard-friendly mobile menu drawer, `shopify theme check` before pushes.

---

## Tools used

| Tool | Use |
|------|-----|
| [Shopify CLI](https://shopify.dev/docs/api/shopify-cli) | `theme dev`, `theme push`, store linking |
| Cursor / VS Code | Editing |
| [Shopify Liquid](https://shopify.dev/docs/storefronts/themes) docs | Templates, sections, objects |
| Theme Check | `shopify theme check` |

---

## Theme architecture (high level)

```text
assets/       Global CSS (e.g. critical.css), icons, images
blocks/       Reusable theme blocks
config/       Theme settings
layout/       theme.liquid
locales/      Translations (en.default.json, schema strings)
sections/     shopco-hero, shopco-product-main, header, footer, cart, …
snippets/     Breadcrumbs, nav, footer columns, …
templates/    JSON templates + policy.liquid
```

Notable sections: **`shopco-hero`**, **`shopco-product-row`**, **`shopco-product-main`** (PDP), **`shopco-collection`**, **`shopco-dress-style`**, **`shopco-testimonials`**, **`header`**, **`footer`** (with newsletter), **`cart`**, **`shopco-policy`**.

---

## Local preview

```bash
shopify theme dev
```

Follow the CLI URL to preview with live reload. This does **not** replace pushing a theme for a **public** demo link.

---

## Product / homepage notes

- **`templates/product.json`** → **`shopco-product-main`**. Ensure products have **images** and the correct product template is assigned in the theme editor.
- **`templates/index.json`** → product rows can use collection **`all`** with offsets; add enough products or adjust blocks in the editor.
- **Cart:** `sections/cart.liquid` — wallet / dynamic checkout buttons use Shopify’s own markup; global rounding is in `critical.css`.

---

## License

Theme licensing follows the project’s **[LICENSE](./LICENSE.md)** file (inherited from the starting skeleton where applicable). Update the license file if your employer or client requires a different license for submission.
