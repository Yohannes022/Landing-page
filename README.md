# Landing Page

A clean, responsive-minded landing page built with **HTML5** and **CSS3**, based on the classic Odin Project landing-page layout. The page demonstrates a familiar marketing-page structure: a navigation header, hero section, information cards, testimonial, call-to-action banner, and footer.

> **Project type:** Static front-end website  
> **Status:** Layout implemented; interactive functionality is not included yet.

## Preview

Add a screenshot of the page to `assets/landing-page-preview.png`, then uncomment or adapt the image reference below:

<!-- ![Landing page preview](assets/landing-page-preview.png) -->

The current design uses a dark navy hero/header, a white information section, a light-gray testimonial area, and blue call-to-action elements.

## Features

- **Header navigation** with a text-based logo and three navigation links.
- **Hero section** with a prominent headline, supporting copy, sign-up button, and image placeholder.
- **Information section** containing four illustration/image placeholders with supporting captions.
- **Testimonial section** with an italicized quotation and attribution.
- **Call-to-action banner** with supporting text and a second sign-up button.
- **Footer** with copyright text.
- **Reusable visual styling** for buttons, colors, spacing, typography, and content sections.

## Built With

- **HTML5** — page structure and content.
- **CSS3** — layout, colors, typography, spacing, borders, and alignment.
- **Flexbox** — alignment and distribution of page sections and card content.
- **Google Fonts import** — the stylesheet imports the Roboto font family. To use it consistently, set the global `font-family` to `Roboto, sans-serif`.

No JavaScript, framework, package manager, or build tool is required for the current implementation.

## Project Structure

A simple project structure is sufficient:

```text
landing-page/
├── index.html
├── style.css
└── assets/
    └── landing-page-preview.png   # Optional project screenshot
```

The HTML document links to `style.css`. Keep both files in the same directory unless you update the stylesheet path in `index.html`.

## Getting Started

### 1. Get the project

Clone your repository, or download the project files into a local directory.

```bash
git clone <your-repository-url>
cd landing-page
```

Replace `<your-repository-url>` with the URL of your repository.

### 2. Open the page

No dependency installation or compilation is needed. Open `index.html` directly in a browser.

Alternatively, run a local development server from the project directory:

```bash
python3 -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

Stop the server with `Ctrl+C`.

## Page Sections

| Section | Purpose |
|---|---|
| Header | Displays the site logo and primary navigation. |
| Hero | Introduces the page with a headline, short description, sign-up button, and visual placeholder. |
| Information | Presents four pieces of supporting information in a card-style layout. |
| Testimonial | Highlights a quotation and its speaker. |
| Call to action | Encourages visitors to sign up using a prominent banner and button. |
| Footer | Displays the copyright notice. |

## Design and Styling

The implementation uses a small, consistent color palette:

| Usage | Color |
|---|---|
| Header, hero, and footer background | `#1f2937` |
| Primary button and accent | `#3882f6` |
| Main light text | `#f9faf8` |
| Supporting light text | `#e5e7eb` |
| Muted text | `#c1c4ca` |
| Testimonial background | `#e5e7eb` |
| Information-card captions | `#5d5d5d` |

Flexbox is used to arrange the header, hero content, information cards, testimonial, and call-to-action content. The page is intentionally built without a CSS framework so the layout and styling can be understood and customized directly.

## Current Limitations

The current version is a visual landing-page implementation. The following items are placeholders or are not implemented:

- The sign-up buttons do not submit a form or navigate to a registration page.
- The navigation items do not yet have destination URLs.
- The hero image and four information-card visuals are empty placeholders.
- There is no JavaScript or back-end integration.
- Dedicated responsive breakpoints for smaller screens have not yet been added.

These are useful next steps if the page is to be developed into a production-ready website.

## Possible Improvements

1. Add responsive CSS breakpoints for mobile, tablet, and desktop layouts.
2. Replace the image placeholders with optimized, meaningful images or illustrations.
3. Connect navigation links to real page sections or routes.
4. Implement a sign-up form with appropriate validation and feedback.
5. Improve accessibility with clear link destinations, semantic landmarks, visible keyboard focus states, and descriptive alternative text for meaningful images.
6. Use the imported Roboto font consistently, or remove the unused font import.
7. Review spacing, contrast, and typography across different viewport sizes.

## Learning Outcomes

This project provides practice with:

- Structuring a multi-section page using semantic HTML.
- Linking an external CSS stylesheet.
- Using Flexbox for two-dimensional page composition and alignment.
- Applying a consistent color palette and typographic hierarchy.
- Organizing repeated content into reusable card patterns.
- Translating a visual reference into a working static webpage.

## Acknowledgements

- [The Odin Project](https://www.theodinproject.com/) — inspiration and landing-page practice.
- [Google Fonts](https://fonts.google.com/) — Roboto font family.

## License

No license has been specified for this project. Add a `LICENSE` file if you intend to publish it for reuse by others.
