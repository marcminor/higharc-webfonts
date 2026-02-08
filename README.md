# higharc-webfonts

Self-hosted web fonts served via GitHub Pages.

## Usage

Link the stylesheet in your HTML:

```html
<link rel="stylesheet" href="https://marcminor.github.io/higharc-webfonts/css/fonts.css">
```

Or import in CSS/SCSS:

```css
@import url('https://marcminor.github.io/higharc-webfonts/css/fonts.css');
```

## Structure

```
fonts/          — Font files organized by family
css/fonts.css   — @font-face declarations
```

## Adding a font

1. Create a directory under `fonts/` named after the font family (lowercase, hyphenated).
2. Place `.woff2` and `.woff` files inside it.
3. Add `@font-face` rules to `css/fonts.css`.

## License

Font files are subject to their own licenses (typically SIL Open Font License or Apache 2.0). See individual font directories for details.
