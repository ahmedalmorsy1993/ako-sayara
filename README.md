# Ako Sayara

Car marketplace front end in Nuxt 3 and TypeScript: a hero with search, category browsing, listing cards with a slider, and Arabic and English through `@nuxtjs/i18n`.

## What is in here

- `components/HeroSection.vue`, `SearchSection.vue` and `CategoriesSection.vue` for the landing page
- `components/CarCard.vue` and `CarCardSlider.vue` for listings, `CategoryCard.vue` for categories
- `components/CustomSelect.vue` for the filters, `AppNavbar.vue` and `AppFooter.vue` for the frame
- `pages/index.vue` assembles it
- Tailwind through `@nuxtjs/tailwindcss`, icons through `@nuxt/icon`

## Running it

```bash
npm install
npm run dev
```

```bash
npm run build
npm run preview
```

## Status

UI first. The listing and search components are built against static content, so the next step is a listing model and an API behind them.
