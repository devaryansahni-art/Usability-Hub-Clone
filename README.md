# UsabilityHub – HTML & CSS Landing Page

A static, single-page clone/redesign of the **UsabilityHub** marketing site (a user-research and usability-testing platform), built with plain **HTML** and **CSS** only. No build tools, frameworks or JavaScript of its own.

## Preview

The page tagline is **"Design confidently."** and includes the following sections, top to bottom:

1. **Navigation bar**
2. **Hero / header** – headline and call to action
3. **Companies section** – logos of companies that use the product
4. **Feature section** – "Your user research Swiss Army knife", a grid of six test-type cards (e.g. Card Sorting)
5. **Big feature sections** (3) – image + text blocks aimed at different audiences (e.g. Design professionals)
6. **Example section** – "One platform, endless possibilities", four question cards
7. **Call to action** – "Start testing today"
8. **Footer**

## Project Structure

```
UsabiltyHub/
├── index.html    # Page markup
├── style.css     # All styling
└── images/       # Logos, icons (SVG/PNG) and photos (JPG/WEBP)
```

## Getting Started

1. Download or clone the repository.
2. Open `UsabiltyHub/index.html` in any modern browser.

That is all you need. Optionally, serve it locally:

```bash
cd UsabiltyHub
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Tech Stack

- **HTML5** – semantic structure (`nav`, `header`, `section`, `footer`)
- **CSS3** – custom styling and layout
- **Google Fonts** – Poppins and Roboto
- **Font Awesome** (kit script) – icons

> Fonts and icons load from external CDNs, so an internet connection is required for them to display correctly. Without one, the page falls back to system fonts.

## Customization

- **Text and content:** edit `index.html`.
- **Colors, fonts, spacing:** edit `style.css`.
- **Images:** replace files in `images/`, keeping the same filenames or updating the `src` paths in `index.html`.

## Known Issues / Possible Improvements

- Page `<title>` is still the placeholder "My website".
- Several `<h3>` tags are closed with `</h1>` (the "Design professionals" blocks), which is invalid HTML.
- Card text and headings are repeated placeholder content (e.g. every card reads "Card Sorting").
- Image filenames contain spaces (e.g. `asset 7.svg`); renaming them would make paths more robust.
- No `@media` queries, so the layout is not fully responsive on mobile.
- Add `alt` text to images for accessibility.

## Credits

Design inspiration and branding belong to [UsabilityHub](https://usabilityhub.com). This project is for learning and practice purposes only.
