# Frontend Mentor - Huddle landing page with alternating feature blocks

## Overview

This project recreates a promotional landing page for Huddle, a fictional community platform, as an HTML and CSS challenge from Frontend Mentor. The page includes a hero, three alternating feature blocks, a call to action, and a footer with contact details and social links.

The challenge is to match the supplied desktop and mobile designs, adapt the layout to the screen size, and provide hover feedback for interactive elements. This is a static layout exercise; the call-to-action and footer links currently use `#` placeholders.

### Links

- [Frontend Mentor challenge](https://www.frontendmentor.io/challenges/huddle-landing-page-with-alternating-feature-blocks-5ca5f5981e82137ec91a5100)
- [Solution repository](https://github.com/pettik/FrontendMentor--huddle-landing-page2)

A verified public live URL is not available yet. Use the local preview instructions below to view the solution.

## Solution

These screenshots from the repository show the implemented desktop and mobile layouts.

### Desktop

![Implemented Huddle desktop page with alternating text and illustration columns, call to action, and footer](./desktop-view.png)

### Mobile

<img src="./mobile-view.png" alt="Implemented Huddle mobile page with a single column, illustrations above feature text, and a stacked footer" width="300">

## Built with

- HTML5 for the page content and structure.
- CSS3 with custom properties, Flexbox, relative units, and media queries.
- A mobile-first layout with a desktop breakpoint at `48rem`.
- SVG illustrations and backgrounds supplied with the challenge.
- Google Fonts for Open Sans and Font Awesome 6.2 for social icons.

## What I learned

The main layout challenge was switching from stacked mobile content to two columns while keeping the alternating feature pattern on desktop. The base CSS uses `flex-direction: column` and places each feature illustration first with `order: -1`. At `min-width: 48rem`, the feature blocks switch to rows; the text in Grow Together and Your Users moves first, while Flowing Conversations keeps its illustration on the left. This lets the same HTML support both layouts.

The call-to-action card also overlaps the footer. Negative margins and stacking order create that effect, which requires care when changing the spacing between sections.

For interactive feedback, the existing hover rules change button colors, underline footer links, and highlight social icons. These rules sit inside the desktop breakpoint and `@media (hover: hover)`. Keyboard focus currently relies on browser defaults; a dedicated focus style is still an improvement to make.

## What I would improve

I would add clear `:focus-visible` styles and make hover feedback available at any screen width that supports it. I would also replace the footer's fixed desktop widths and mobile absolute positioning with a more flexible layout, then check intermediate widths and keyboard navigation. Giving the social links accessible names and replacing placeholder destinations would make the page more useful beyond the visual challenge.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a browser. No installation or build step is required.
3. Resize the browser to compare the stacked mobile layout with the desktop columns. Use a mouse to inspect hover feedback and Tab to check keyboard focus.

An internet connection is needed to load Google Fonts and the Font Awesome stylesheet.
