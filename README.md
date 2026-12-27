# Buffer Clone

## Description
A static clone of the Buffer landing page, built with only HTML and CSS. It was made to practise building a long, multi-section responsive page.

## Live Demo
[View the live demo](https://gudhka-naman.github.io/buffer-clone/)

## Screenshots
![Desktop view](docs/screenshots/desktop.png)

## Features
- Fixed navigation bar with hover effects
- Hero section with an email field and floating social media icons
- "Dev mode" toggle that restyles the API banner, using CSS only
- Sections for statistics, features, audience, customer support, resources and more
- Footer with link columns
- Responsive layout for desktop, tablet and mobile

## Tech Stack
- HTML5
- CSS3 (Flexbox, Grid, custom properties, `clamp()`, `:has()`, animations)

## Folder Structure
```
buffer-clone/
├── assets/
│   ├── icons/          # social media icons
│   └── images/         # logos, features, community and resource images
├── css/
│   ├── components/     # navbar, buttons, footer
│   ├── sections/       # one file for each page section
│   └── base.css        # imports, variables and resets
├── docs/screenshots/
├── index.html
└── README.md
```

## Installation
### Prerequisites
- A modern web browser
- Git (optional, for cloning)

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/gudhka-naman/buffer-clone.git
   ```
2. Open the `buffer-clone` folder.
3. Open `index.html` in your browser.

## Learning Outcomes
- Splitting a large page into component and section stylesheets
- Reusing colours and spacing through CSS custom properties
- Scaling text and spacing with `clamp()`
- Creating a toggle without JavaScript using a checkbox and `:has()`
- Animating elements with `@keyframes`
- Adapting the layout with media queries

## Credits and Acknowledgements
- Design and content are based on the Buffer website
- Logos and images belong to their respective owners
- This is a practice project and is not affiliated with Buffer