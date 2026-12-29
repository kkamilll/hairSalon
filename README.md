# Atelier Nova

A responsive website for a women's hair salon in Polish, English and Ukrainian, built without frameworks or build tools.

**[Demo](https://kkamilll.github.io/hairSalon/)**: a sample salon, the contact details and booking links are placeholders.

![Atelier Nova home page](docs/screenshot.jpg)

## Features

- **Services:** carousel with touch and mouse swipe, arrows and dots
- **Languages:** Polish, English and Ukrainian, the choice is remembered
- **Gallery and contact:** photos, opening hours, contact details and Google Maps
- **Booking:** links to Booksy
- **Responsive layout:** phones, tablets and desktops
- **Accessibility:** translated image descriptions, support for reduced motion

## Getting started

Open `index.html` in a browser or run a local server (requires Node.js):

```bash
git clone https://github.com/kkamilll/hairSalon.git
cd hairSalon
npx serve .
```

## Configuration

| What | Where |
| --- | --- |
| Texts and translations | `index.html` and `script.js` |
| Address, phone, email, links, map | `index.html` |
| Colors | `styles.css` |
| Photos (Unsplash and Pexels) | links in `index.html` and `styles.css` |

## Hosting

Static files only, without a server or a database, so any host works. The demo runs on GitHub Pages.

## Architecture

HTML, CSS and vanilla JavaScript.

```
index.html   page structure and default Polish content
styles.css   colors, layout and animations
script.js    menu, carousel and translations
docs/        screenshot
```

## Author and license

[Kamil](https://github.com/kkamilll). [MIT](LICENSE) license.
