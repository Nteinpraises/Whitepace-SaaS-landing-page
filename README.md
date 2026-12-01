# Whitepace Landing Page

This is a responsive replica of the Whitepace SaaS landing page, built from a Figma design with HTML and CSS only. It is written mobile first, then enlarged for tablet and desktop screens.

## Overview

The project turns a Figma design into a single long page, from the header to the footer. Every section is built with real HTML and CSS. Only illustrations, logos and icons are images exported from Figma. There is no JavaScript, so the mobile menu and every other state change are done with CSS.

## Project Goals

- Rebuild every section of the Figma page, from the hero to the footer.
- Write the base CSS for mobile, then add `min-width` media queries for tablet (768px) and desktop (1024px and above).
- Use semantic HTML5 and meaningful alt text.
- Use Flexbox and Grid for layout, with colors and fonts stored as CSS custom properties.
- Work on a feature branch, open a pull request into `master` and deploy the page.

## Tech Stack

- HTML5 and CSS3 (Flexbox, Grid, custom properties and media queries)
- Google Fonts (Inter)
- Figma, for measuring the design and exporting assets
- Git and GitHub, with GitHub Pages for deployment
- GitHub Actions with Super-Linter
- Ubuntu terminal, VS Code with Live Server

## What Works

- Header with the logo and a mobile menu built with a hidden checkbox and a label. On desktop the links and buttons replace the hamburger.
- Hero section with the main heading, text, call to action button and the dashboard illustration.
- Project Management and Work Together sections, laid out as alternating rows on desktop.
- Use As Extension and Customise It To Your Needs sections with their illustrations.
- Pricing section ("Choose Your Plan") with three plan cards: Free, Personal and Organization. The cards are stacked on mobile and side by side on desktop.

## What Is Not Done

- The page matches the Figma frames closely, but not pixel for pixel.
- There is no JavaScript, so the testimonials have no slider and the navigation has no dropdown menus. The links go nowhere (`href="#"`).

## Testing

1. Open the page and use the browser device toolbar (`Ctrl+Shift+M`) at 320px, 375px, 768px, 1024px and 1440px.
2. Compare each section with the matching Figma frame.
3. Check that the page never scrolls sideways. In the console, `document.documentElement.scrollWidth === window.innerWidth` must be `true`.
4. At 375px and 768px, click the hamburger icon and check that the links and buttons appear under the logo.
5. Press `Tab` and check that buttons, links and the menu show a visible focus style.
6. Check that no image returns a 404 error in the console.
7. Push the branch and check that the lint workflow passes.

## Challenges Faced

- **A rule that styled the whole page.** `.section1, h1` uses a comma, which means "section1 or any h1", so it changed every h1 and paragraph. A space (`.section1 h1`) targets only the elements inside the section.
- **Header icons that would not sit at the two ends.** The flex rule was on `header`, but the icons were inside `nav`. Moving `display: flex` and `justify-content: space-between` to `nav` fixed it.
- **A menu with no JavaScript.** The hamburger is a label tied to a hidden checkbox. The checkbox must come before the links in the HTML, because the CSS selector `:checked ~ .nav-links` only reaches later siblings.
- **Grid areas that were never used.** The sections declared named areas, but no element was assigned to one, so the paragraph and the button landed in the wrong cells. Giving each child a `grid-area` fixed the gaps on desktop.

## What I Learned

- Choosing between a comma list and a descendant selector.
- Building mobile first, with `min-width` media queries added after the base styles.
- Using Flexbox for stacking and Grid with named areas for multi column sections.
- Building a toggle with HTML and CSS only.
- Storing colors and fonts in CSS custom properties.
- Exporting assets from Figma and linking them with relative paths.
- Writing semantic HTML with alt text that describes the image.

## Figma Link and live link

- Figma design: <https://www.figma.com/design/Ip0YLscX7e46Dxu1cVreDB/Whitepace---SaaS-Landing-Page-(Community)?node-id=9-100>

- <https://nteinpraises.github.io/Whitepace-SaaS-landing-page/>

## Screenshots

![Mobile view at 320px](assets/img/screenshot1.png)

![Tablet view at 768px](assets/img/screenshot2.png)

![Desktop view at 1440px](assets/img/screenshot3.png)

## Author

Ntein Praises, Full Stack Developer
