Welcome to the **Readest Custom CSS** guide! This page explains how to use custom CSS to style your reading experience in Readest. Whether you want to adjust fonts, tweak margins, or customize colors, CSS provides a powerful way to personalize your reading environment.

---

## What Is Custom CSS?

Custom CSS allows you to define your own styles for books displayed in Readest. By applying CSS rules, you can control how text, images, and other elements in your books are rendered. Readest provides two types of custom CSS:

1. **Custom Content Style**: Styles applied to the content of books themselves (text, images, etc.).

2. **Custom Reader UI Style**: Styles applied to the reading interface, such as toolbars, menus, and progress bars.

### Use Cases
- **Font Customization**: Change the font-family, size, or color.
- **Layout Adjustments**: Modify margins, line heights, or alignment.
- **Theme Styling**: Create dark mode, sepia tones, or any custom color scheme.
- **Accessibility**: Increase contrast or font size for better readability.

---

## How to Add Custom CSS

1. **Locate the Custom CSS Settings**:
   - Open the Readest app.
   - Navigate to **Reader > Menu > Font & Layout > Custom > Custom CSS**.

2. **Write or Paste CSS Code**:
   - Add your CSS rules in the provided editor.

3. **Apply**:
   - The reader should apply your custom styles instantly.

---

## CSS Examples

### 1. Change the Font Family

```css
body {
  font-family: 'Noto Sans SC', 'PingFang SC', 'Microsoft YaHei', 'SimSun', sans-serif !important;
}
```

This rule applies a custom font-family to all text in the book.

---

### 2. Adjust Margins and Line Height

```css
body {
  margin: 20px;
  line-height: 1.8 !important;
}
```

This increases the margin around the text and makes the lines more spaced out for a comfortable reading experience.

---

### 3. Create a Dark Mode Theme

```css
html, body {
  --theme-bg-color: #121212;
  color: #e0e0e0 !important;
}

a:any-link {
  color: #bb86fc !important;
}
```

This CSS creates a dark mode with light-colored text and highlighted links.

---

### 4. Highlight Quotes

```css
blockquote {
  color: #555 !important;
  border-left: 5px solid #ccc !important;
  padding-left: 10px !important;
  font-style: italic;
}
```

This styles blockquotes with a subtle left border and italic text.

---

### 5. Center Images

```css
img {
  display: block;
  margin: 0 auto !important;
  max-width: 100% !important;
}
```

This ensures all images are centered and responsive to the screen size.

---

### 6. Increase Font Size for Accessibility

```css
body {
  font-size: 18px !important;
}
```

This increases the base font size, making the text easier to read for users with visual impairments.

---

### 7. Add Background Image

```css
:root {
  --paper-opacity: 0.4;
  --paper-blend-mode: multiply;
}

* {
  position: relative;
}

body::before {
  content: "";
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: url('https://raw.githubusercontent.com/3-ark/obsidian-css-snippets/refs/heads/main/paper.png') repeat;
  /* You can change this image to anyone you want */
  background-size: auto;
  background-attachment: fixed;
  opacity: var(--paper-opacity);
  pointer-events: none;
  z-index: 999999; /* Ensure it is on top of everything */
  mix-blend-mode: var(--paper-blend-mode);
}
```

This overlays a paper texture background on top of the entire page to create a subtle, textured reading surface, while letting your existing content show through.

---

### 8. Style Full-Text Translation Text

When full-text (bilingual) translation is enabled, Readest inserts the translated text **directly into the book content**, right after each original paragraph. Because it lives inside the book, you can style it from the **Custom Content Style** area using these classes:

- `.translation-source` — the original paragraph. It stays in place; its text is hidden when *Show original text* is turned off.
- `.translation-target` — wraps the translated text. This class is present on every wrapper level, so it is best for **inherited** properties such as `color`, `font-style`, or `opacity`.
- `.translation-target-block` — the block that holds the translation. Best for **box** properties such as `margin`, `padding`, `border`, or `background`.
- `.target-inner` — the innermost element holding the translated string. Best for `font-family` and `font-size`, since it is a single element.

The translation wrapper also carries `lang` and `dir` attributes taken from the target language, so you can target a script direction with `.translation-target[dir="rtl"]`.

#### Give translated text its own color and style
```css
.translation-target {
  color: #4a6da7 !important;
  font-style: italic;
}
```

#### Use a different font and size for the translation
```css
.target-inner {
  font-family: 'Georgia', serif !important;
  font-size: 0.95em !important;
}
```

#### Dim the original text for bilingual reading
```css
.translation-source {
  opacity: 0.6;
}
```

#### Add an indented separator before each translation
```css
.translation-target-block {
  margin-top: 0.4em !important;
  padding-inline-start: 0.75em;
  border-inline-start: 3px solid #d0d0d0;
}
```

These styles only take effect while translation is active, and they update automatically as new paragraphs are translated. Use the logical `padding-inline-start` / `border-inline-start` properties (rather than `left`) so the layout stays correct for right-to-left target languages.

---

### 9. Customize the "Pages Left in Chapter" Label

Readest can display a "pages left in chapter" count at the bottom of the screen. You can replace the label text using the `.pages-left-number` and `.pages-left-label` selectors in the **Custom Reader UI CSS** area.

#### Number comes first (e.g. "8 pages left in chapter")
```css
.pages-left-label { display: none; }
.pages-left-number::after { content: ' whatever you want after the number'; }
```

#### Label wraps around the number (e.g. Japanese "章に8ページ残り")
```css
.pages-left-label { display: none; }
.pages-left-number::before { content: 'whatever you want before the number '; }
.pages-left-number::after { content: ' whatever you want after the number'; }
```

#### Handling singular vs. plural

Some languages distinguish between singular and plural (e.g. "1 page left in chapter" vs. "8 pages left in chapter"). You can target specific counts using the `aria-label` attribute. For instance, `aria-label*="<0>1</0>"` matches when there is exactly 1 page remaining, and `aria-label*="<0>5</0>"` when there are 5:
```css
.pages-left-label { display: none; }
.pages-left-number::after { content: ' screens left in chapter'; }
.progressinfo[aria-label*="<0>1</0>"] .pages-left-number::after { content: ' screen left in chapter'; }
```
This allows you to enforce singular and plural forms independently.

---

### 10. Customize the Section Info and Progress Info Fonts

Readest shows two small text widgets in the page margins:

- `.sectioninfo` — the chapter/section title along the **top** margin of the page.
- `.progressinfo` — the footer along the **bottom** margin that shows reading progress (percentage or page numbers), remaining time/pages, the clock, and the battery status.

Both live in the reader interface (outside the book iframe), so style them from the **Custom Reader UI CSS** area. Because `font-family`, `font-size`, and `font-weight` are inherited, setting them on these containers cascades to all the text inside.

```css
.sectioninfo {
  font-family: serif;
  font-size: 18px;
  font-weight: 600;
}

.progressinfo {
  font-family: monospace;
  font-size: 16px;
  font-weight: 400;
}
```

This gives the section title a bold serif font and renders the progress footer in a lighter monospace font. Adjust the values to taste — `font-family` accepts any installed or custom font, `font-size` any CSS length, and `font-weight` values from `100` (thin) to `900` (black).

If a rule doesn't take effect, add `!important` (e.g. `font-size: 18px !important;`) to override the app's built-in styles.

---

## Tips for Writing CSS

- **Test Incrementally**: Apply changes one at a time to see the effects.
- **Use Developer Tools**: Use browser dev tools (e.g., Chrome DevTools) to inspect and debug styles.
- **Be Specific**: Use specific selectors to avoid unintentional changes to other elements.

---

## Resetting Styles

If you want to reset your custom CSS:
1. Open the **Custom CSS Settings**.
2. Clear all code in the editor.
---

Note that by default the custom CSS settings are saved to global settings which apply to all books. You can uncheck the `Global Settings` option in the settings dialog. 

By using custom CSS, you can make Readest truly yours. Enjoy personalizing your reading experience! If you have any questions or need more examples, feel free to contribute to this wiki or contact the community.
