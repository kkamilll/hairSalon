# Atelier Nova

Responsive website for a women's hair salon in Polish, English and Ukrainian, built without frameworks or build tools.

## Features

- **Hero:** headline, booking and contact buttons, opening hours
- **About:** short introduction of the stylist
- **Services:** carousel with 8 cards, mouse and touch swipe, arrows and dots
- **Gallery:** asymmetric photo grid
- **Contact:** address, phone, email, Booksy link and Google Maps
- **Languages:** switcher in the footer, `?lang=pl|en|ua` in the address, the choice is remembered
- **Accessibility:** respects the reduced motion setting

## Getting started

Open `index.html` in a browser or run a local server:

```bash
npx serve .
```

## Configuration

All contact details and links are sample data.

| What | Where |
| --- | --- |
| Texts and translations | `index.html` and the `translations` object in `script.js` |
| Address, phone, email, links, map | `index.html` |
| Colors | CSS variables in `:root` in `styles.css` |
| Photos | Unsplash and Pexels links in `index.html` and `styles.css` |

## Deployment

Static files only, so any host works, including GitHub Pages and Netlify.

## Architecture

HTML, CSS and vanilla JavaScript.

```
index.html   page and default Polish content
styles.css   theme, layout, animations
script.js    menu, carousel, translations
favicon.svg  browser tab icon
```

## Author and license

[Kamil](https://github.com/kkamilll). Released under the [MIT license](LICENSE).
