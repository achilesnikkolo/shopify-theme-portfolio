# Akipelago: A Custom Shopify Theme

**Coffee from across the islands.** Akipelago is a playful, branded Shopify storefront for a
Filipino coffee brand, built on Shopify's Skeleton theme with custom sections, JavaScript, and
four Shopify APIs.

> This is a portfolio project. Products, prices, and reviews are demo content.

## 🔗 Live demo

**Store:** https://aki-dev-store.myshopify.com
**Password:** `akipelago2026`

Shopify development stores always require a password. Try filtering the collection, adding a
coffee to the cart, and searching for "barako."

## ✨ Features

**Storefront**
- Branded header with announcement bar, navigation, cart count, and a slide-in mobile menu
- Homepage with hero banner, featured collection, "Our origins" story, testimonials, and FAQ
- Footer with link columns, newsletter signup, and policy links

**Shopping experience**
- Collection page with filters (size, grind, price, availability), sorting, and pagination,
  updating without page reloads
- Product page with variant picker, quantity selector, and add to cart without reloading
- Slide-in cart drawer with quantity updates and a free-shipping progress bar
- Sticky add-to-cart bar on mobile
- "You may also like" product recommendations
- Predictive search with instant suggestions, plus a styled search results page

**Merchant-friendly**
- Brand colors, fonts, and button styles as theme settings, so the whole store updates from one place
- Every section is editable in the theme editor, with blocks for FAQs, testimonials, origins, and footer links

## 🛠️ Technical highlights

- **Shopify APIs:** Cart API, Section Rendering API, Product Recommendations API, and Predictive Search API
- **Progressive enhancement:** add to cart, filters, and search all work without JavaScript
- **Modern JavaScript:** custom elements, `fetch` with `async`/`await`, `IntersectionObserver`,
  `MutationObserver`, `AbortController`, and browser history for shareable filter URLs
- **Modern CSS:** design tokens with CSS variables and `color-mix()`, `:has()`, scroll snap,
  and `@starting-style` animations
- **Native HTML:** `<dialog>` for the cart drawer and the `popover` attribute for menus and search

## ✅ Quality

| Check | Result |
|---|---|
| Lighthouse (mobile, homepage) | Performance 95 · Accessibility 92 · Best Practices 92 · SEO 92 |
| Theme Check | No offenses |
| Accessibility | Keyboard navigation, visible focus styles, screen reader labels, and reduced-motion support |

## 🔀 Workflow

Every feature was built on its own branch and merged through a pull request, with focused,
descriptive commits. See the [pull requests](../../pulls?q=is%3Apr+is%3Aclosed) for the full history.

## 🧰 Built with

Shopify Liquid · HTML · CSS · JavaScript · Shopify CLI · Git and GitHub · Shopify Search & Discovery

## 👤 About me

I'm Achiles (Aki) Calilung, a front-end developer and Shopify specialist with 5 years of
hands-on experience supporting Shopify merchants.

- Portfolio: https://achilesnikkolo.github.io
- LinkedIn: https://www.linkedin.com/in/achiles-calilung-28a228208

## 📄 License

Built on Shopify's Skeleton theme. See [LICENSE.md](LICENSE.md).