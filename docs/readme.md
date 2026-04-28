
# Presentation - Build & Export Notes

## Files

| File                                                                                                     | Purpose                                  |
|----------------------------------------------------------------------------------------------------------|------------------------------------------|
| 📄[`index.html`](index.html)                                                                             | Reveal.js slide deck                     |
| 📄[`poster.html`](poster.html)                                                                           | A0 print poster                          |
| 📄[`patrick-kennedy-pi-iot-gateway-image-poster.pdf`](patrick-kennedy-pi-iot-gateway-image-poster.pdf)   | A0 Poster PDF                            |
| 📄[`patrick-kennedy-pi-iot-gateway-image-poster.png`](patrick-kennedy-pi-iot-gateway-image-poster.png)   | A0 Poster image                          |
| 📄[`patrick-kennedy-pi-iot-gateway-image-poster.pptx`](patrick-kennedy-pi-iot-gateway-image-poster.pptx) | A0 Poster PowerPoint                     |
| 📄[`patrick-kennedy-pi-iot-gateway-image-slides.pdf`](patrick-kennedy-pi-iot-gateway-image-slides.pdf)   | Slides PDF                               |
| 📁[`src/images/`](src/images/)                                                                           | All images referenced by both HTML files |
| 📄[`src/css/presentation.css`](src/css/presentation.css)                                                 | Reveal.js slide styles                   |
| 📄[`src/css/poster.css`](src/css/poster.css)                                                             | A0 Poster styles                         |
| 📄[`src/css/shared.css`](src/css/shared.css)                                                             | Shared styles                            |

## Viewing the Slides

The presentation is hosted at:

- <https://patrickmkennedy.github.io/pi-iot-gateway-image-fyp-poster/>

## Exporting the slides to PDF

Do this any time you finish making changes to `poster-reveal.html`.

### 1. Open the print URL

Open the following URL in Chrome:

- <https://patrickmkennedy.github.io/pi-iot-gateway-image-fyp-poster/index.html?print-pdf>

The `?print-pdf` at the end of the URL triggers Reveal.js's print stylesheet, which optimizes the layout for PDF export. The slides will reflow into a print-friendly format.

The slides will reflow into print layout. Then:

### 2. Print to PDF

1. Open the print dialog: `Ctrl+P` (Windows / Linux) or `Cmd+P` (Mac)
2. Set **Destination** to `Save as PDF`
3. Set **Layout** to `Landscape`
4. Set **Paper size** to `A4` (or match your target print size)
5. Set **Margins** to `None`
6. Enable **Background graphics**
7. Click **Save**

### 3. Name and place the file

Save the file as:

```filename
patrick-kennedy-pi-iot-gateway-slides.pdf
```

Place it in the `[docs/](/docs)` folder alongside `index.html` replacing the existing file.

> **Tip:** The browser's Save As dialog defaults to the page `<title>`. The title is already set to the correct filename so you will need to change it to match the above.

## Exporting the poster to PDF

The poster (`poster.html`) is set to A0 landscape (1189mm x 841mm) via `@page` CSS.

- Open `poster.html` in Chrome
- Open the print dialog: `Ctrl+P` / `Cmd+P`
- Set **Destination** to `Save as PDF`
- Set **Paper size** to `A0`
- Set **Margins** to `None`
- Enable **Background graphics**
- Set **Scale** to `100%`
- Click **Save**

Save as:

```filename
patrick-kennedy-pi-iot-gateway-image-poster.pdf
```

Place in the `[docs/](/docs)` folder, replacing the existing file.

---

## Editing notes

- Colour tokens are in `src/css/shared.css` - change them once, both files update
- Images live in `src/images/` - replace any image there and both HTML files pick it up
- Do not rename image files without updating the `src` attributes in both HTML files

---
