# Little Lemon Restaurant Website

## Project Overview
Little Lemon is a website I made for a family-owned Mediterranean restaurant in Chicago using React, JavaScript, HTML, and CSS. People can look through the menu, order food, and book a table on the `#reservations` page. I split the site into components like `Header`, `Nav`, `Main`, and `Footer` so everything stays organized and works well on different screen sizes.

## How I Made It
* **Setup:** I started with Create React App and planned out the main components for the navbar, header, menu/reservations section, and footer.
* **Design & Coding:** I built the layout with JSX and styled it using CSS, adding the Little Lemon branding, food pictures, and a "Reserve a Table" button.
* **Features & Testing:** I connected the menu and `#reservations` section so users can interact with the page, then tested it locally on `localhost:3000`.

## Bugs I Fixed
* **Missing Packages (`react-scripts: command not found`):** At first `npm start` wouldn't run because `node_modules` wasn't installed yet, so I ran `npm install` to get the server working.
* **Header Image & Typo:** In `Header.js`, the image pointed to a `.png` instead of `restauranfood.jpg` and had a spelling error in the description, so I fixed both and changed `<Header>` to `<header>`.
* **Link Warnings:** React showed accessibility warnings for empty `<a>` links in `Nav.js` and `Footer.js` plus an unused import, which I cleaned up so the code ran cleaner.

<img width="867" height="440" alt="Screenshot 2026-11-29 at 9 46 53 PM" src="https://github.com/user-attachments/assets/f13e224b-4087-470b-a06d-405c9273cd5c" />
<img width="872" height="607" alt="Screenshot 2026-11-29 at 9 46 41 PM" src="https://github.com/user-attachments/assets/19271cf3-a836-4ef2-88be-9f7ca69d619b" />


Website Walkthrough: https://youtu.be/nFihQ_WZwGo?si=6Z-0ZIc8TlIkge1J



