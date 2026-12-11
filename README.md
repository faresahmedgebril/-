# Spark — Corporate Website

A responsive, bilingual (English / Arabic) corporate landing page built with plain HTML, CSS and JavaScript. No framework, build step or package installation is required.

## Preview locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

For a local web server, run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Before publishing for Spark Company

The project uses starter copy because the final company profile and brand assets were not included with the request. Replace all illustrative information with content approved by Spark:

- Confirm the company's industry, description and exact service list.
- Replace project placeholders with approved case studies, images and outcomes.
- Add real team members, roles and portraits.
- Add the official address, phone number, business email and social media links.
- Replace the temporary Spark mark and confirm the official brand palette.
- Confirm whether the production site should default to English or Arabic.

### Configure the contact form

Open `script.js` and update:

```js
const CONTACT_EMAIL = "replace-with-company-email@example.com";
```

The form validates required fields and opens the visitor's configured email application using a `mailto:` link. It does not send messages to a server. For direct submissions, connect a trusted form backend or serverless endpoint and update the form handler.

## Deploy with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/(root)` folder, then save.
4. GitHub Pages will publish the site and show its URL in the Pages settings.

## Project structure

```text
.
├── assets/
│   └── spark-mark.svg
├── index.html
├── script.js
├── styles.css
└── README.md
```

## Included

- Responsive desktop, tablet and mobile layouts.
- English / Arabic language switch with LTR / RTL layout direction.
- Mobile navigation with accessible expanded-state attributes.
- Contact form validation and email-app handoff.
- Reduced-motion support.
- Custom SVG brand mark.

## Production notes

This is a front-end website. Domain setup, hosting configuration, final company content, official brand assets and any production form backend remain launch tasks. Hero imagery currently loads from Unsplash and requires an internet connection.
