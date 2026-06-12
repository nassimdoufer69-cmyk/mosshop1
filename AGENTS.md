# SIM_SHOP Premium Architecture

This is a static Netlify site with no build step.

## Key Files

- `index.html` contains the full page structure and content.
- `style.css` contains the responsive visual system, section layouts, cards, portfolio gallery, and contact styling.
- `script.js` controls the mobile menu and reveal-on-scroll behavior.
- `images/` is reserved for future local portfolio images. The current page uses remote imagery so the gallery renders immediately before custom work samples are added.

## Conventions

Keep the project dependency-free unless a new requirement clearly needs a framework. Prefer semantic HTML, accessible labels, responsive CSS grid layouts, and small progressive JavaScript enhancements. The site uses ASCII text in source content for broad compatibility.

## Netlify Notes

No Netlify Functions, forms, identity, database, or build command are required for the current implementation.
