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

## Included Fonts

| Family | Formats | Weights/Styles |
|--------|---------|----------------|
| Arial | TTF | Regular, Bold, Bold Italic, Narrow, Narrow Bold, Medium, Medium Italic, Black Italic |
| Circular | OTF, WOFF | Regular, Book, Medium, Bold (+ subset WOFF files) |
| Coming Soon | TTF | Regular |
| Courier Prime | TTF | Regular |
| Open Sans | TTF | Regular |
| PT Sans Narrow | TTF | Regular |
| Programme | OTF | Regular, Light, Bold, + Italics |
| Px Grotesk | WOFF | Thin, Light, Regular, Bold, Black, + Italics |
| Px Grotesk Mono | WOFF | Light, Regular, Bold, + Italics |
| Source Serif 4 | WOFF | Regular |

## Structure

```
fonts/          — Font files organized by family
css/fonts.css   — @font-face declarations
```

## Adding a font

1. Create a directory under `fonts/` named after the font family.
2. Place font files inside it.
3. Add `@font-face` rules to `css/fonts.css`.

## License

Font files are subject to their own licenses (typically SIL Open Font License). See individual font directories for license files.
