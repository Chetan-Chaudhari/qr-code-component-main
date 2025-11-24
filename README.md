# QR Code Component

A clean, responsive QR code card built to solve the [Frontend Mentor - QR code component challenge](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). This repository contains a minimal, accessible HTML/CSS implementation and a short README to help you run and customise the project.

## Screenshot

![Screenshot of QR card](./Screenshot.png)

---

## Features

- Minimal, semantic HTML structure
- Responsive and mobile-first layout
- Uses the Google font _Outfit_
- Accessible image `alt` text and semantic `figure/figcaption`
- Easy to customise colours, spacing and sizes with CSS variables

---

## File structure

```
qr-code-component/
├─ index.html
├─ styles.css
├─ images/
│  ├─ image-qr-code.png
│  └─ favicon-32x32.png
└─ README.md
```

---

## Built with

- HTML5
- CSS3 (mobile-first)
- Google Fonts (Outfit)

---

## Installation / Usage

1. Clone this repository or download the ZIP.
2. Ensure the `images/` folder contains `image-qr-code.png` and `favicon-32x32.png`.
3. Open `index.html` in your browser.

## index.html

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link
      rel="icon"
      type="image/png"
      sizes="32x32"
      href="./images/favicon-32x32.png"
    />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;700&display=swap"
      rel="stylesheet"
    />
    <title>Frontend Mentor | QR code component</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <main class="page-wrapper">
      <figure class="card">
        <img
          src="images/image-qr-code.png"
          alt="QR code linking to Frontend Mentor"
          class="qr"
        />
        <figcaption class="card-body">
          <h1 class="card-title">
            Improve your front-end skills by building projects
          </h1>
          <p class="card-text">
            Scan the QR code to visit Frontend Mentor and take your coding
            skills to the next level.
          </p>
        </figcaption>
      </figure>

      <p class="attribution">
        Challenge by
        <a href="https://www.frontendmentor.io" target="_blank" rel="noopener"
          >Frontend Mentor</a
        >. Coded by <a href="#">Your Name</a>.
      </p>
    </main>
  </body>
</html>
```

---

## styles.css

```css
:root {
  --bg: hsl(212, 45%, 89%);
  --card-bg: hsl(0, 0%, 100%);
  --title: hsl(220, 13%, 13%);
  --text: hsl(216, 15%, 48%);
  --card-radius: 16px;
  --gap: 16px;
  --max-width: 320px;
}

* {
  box-sizing: border-box;
}

html,
body {
  height: 100%;
}
body {
  margin: 0;
  font-family: "Outfit", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue",
    Arial;
  background: var(--bg);
  color: var(--title);
  -webkit-font-smoothing: antialiased;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
}

.page-wrapper {
  text-align: center;
}

.card {
  margin: 0 auto;
  background: var(--card-bg);
  padding: calc(var(--gap) * 1.25);
  border-radius: var(--card-radius);
  width: 100%;
  max-width: var(--max-width);
  box-shadow: 0 10px 20px rgba(37, 39, 66, 0.1);
}

.qr {
  width: 100%;
  height: auto;
  border-radius: 12px;
  display: block;
}

.card-body {
  padding-top: var(--gap);
}

.card-title {
  font-size: 1.125rem;
  margin-bottom: 0.5rem;
  line-height: 1.2;
}

.card-text {
  margin: 0;
  color: var(--text);
  font-size: 0.95rem;
}

.attribution {
  margin-top: 1rem;
  font-size: 11px;
  color: var(--text);
}

.attribution a {
  color: hsl(228, 45%, 44%);
}

/* Responsive tweak */
@media (min-width: 520px) {
  body {
    padding: 4rem;
  }
}
```

---

## Accessibility notes

- `alt` text is provided for the QR image describing its purpose.
- Semantic `figure` + `figcaption` used for grouping image and caption.
- Contracted content: short headings and paragraph for screen reader clarity.

---

## Customisation ideas / Continued development

- Add hover / focus states for interactive elements if you add links or buttons.
- Replace the static `image-qr-code.png` with a generated QR using a JS library or external API.
- Create a React version and publish as a reusable component.

---

## Author

- Your Name — [https://your-site.example](https://your-site.example)
- Frontend Mentor — @yourusername

---

## License

This project is open source and available under the MIT License. Feel free to use it and adapt it to your needs.
