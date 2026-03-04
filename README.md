# Stained Glass Website

This project is a static website for showcasing handcrafted stained‑glass gifts.
It contains a small collection of HTML, CSS and JavaScript files organised
into a simple structure under the `src/` directory. The goal is to make it
easy to extend or host the site anywhere—no build system required.

```
stained-glass-website/
├── README.md        # this file
├── src/             # all the site’s assets live under here
│   ├── index.html   # home page
│   ├── about.html   # about the artist
│   ├── products.html# product gallery
│   ├── contact.html # contact form
│   ├── styles/      # CSS definitions
│   │   ├── main.css       # dark (jewel‑tone) theme
│   │   └── main-light.css # light theme variant
│   └── scripts/    # small progressive enhancement helpers
│       └── main.js
├── images/         # site images (lighthouse, product photos, etc.)
│   └── harbor-town-lighthouse.jpg
└── data/
    └── products.json # placeholder JSON for products
```

The provided `index.html` and `main.css` implement a jewel‑toned dark theme
with a handmade feel. A corresponding light theme (`main-light.css`) is
available for comparison. JavaScript is used only for progressive
enhancements (mobile navigation and current year in the footer).
