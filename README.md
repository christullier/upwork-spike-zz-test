# Rolling Bean Coffee — demo landing page

A one-page website for a mobile coffee cart, built as a working demo for the "Simple landing page for a coffee cart" Upwork job.

## What the demo shows

- **Menu** — 3 categories and 12 items with descriptions and prices.
- **Weekly locations** — a 7-day schedule (Monday first) with times, addresses, "Map" links, and an automatic "Today" badge on the current day.
- **Contact form** — client-side validation (name, email, message of 10+ characters, optional event date) with a success message. It sends nothing in the demo; a note in the code shows where a form service such as Formspree connects.
- Clean, fast, mobile-first layout with a warm cream/coffee palette, sticky header, and smooth scrolling.

## How it is built

One plain static file: `index.html` at the project root. All CSS and JavaScript are inline, with no frameworks, no build step, no external fonts or scripts, no API keys, and no login. The menu and the schedule live in two small arrays at the top of the `<script>` tag under the comment "Edit the menu and the schedule here."

## Deploy

Vercel serves `index.html` from the project root with no settings and no build command.
