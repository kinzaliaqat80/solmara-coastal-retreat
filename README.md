# Solmara — Private Coastal Retreats

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-Mobile%20%7C%20Tablet%20%7C%20Desktop-BC4517?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-EAD9BE?style=flat-square)

A luxury coastal hotel landing page and booking website for **Solmara**, a private retreat of twelve suites above a secluded cove in Cala Serena, Menorca. The site is built logo-first around a custom arch-and-sun brand mark, with a richer terracotta, sand and cream palette, elegant serif headlines and real photographic imagery throughout.

It is designed the way a hotel client would commission it: one clear goal on every page — reserve a stay — supported by availability checking with itemised pricing, suite and experience catalogues, guest reviews and a booking flow that issues a reference.

> Portfolio demo project. Suite, experience, pricing and guest data shown in the interface is sample content created for demonstration.

## Live demo

GitHub Pages link to be added after publish.

To publish: repository **Settings → Pages → Build and deployment → Deploy from a branch**, select the `main` branch and the root folder, then add the generated Pages URL here and in the repository About section.

## Screenshots

### Home — landing page and booking bar

![Solmara home page with infinity pool hero and booking bar](screenshots/01-home.png)

### Stays — suite catalogue with filters

![Solmara stays page with guest filters, view filter, sort and search](screenshots/02-stays.png)

### Experiences

![Solmara experiences page with category filters](screenshots/03-experiences.png)

### Suite detail

![Solmara Cliff Suite detail view with amenities and nightly rate](screenshots/04-suite-reserve.png)

### Mobile home

![Solmara mobile home page with sticky reserve bar](screenshots/05-mobile-home.png)

## Features

### Home (landing page)

- Full-bleed coastal infinity-pool hero with the arch-and-sun logo, rating proof (4.98, 2,400+ guests) and a single reserve call to action
- Overlapping booking bar: check-in, check-out, guests and suite type
- Availability checking with date validation, night calculation and an itemised total including tourist tax
- Featured stays, experiences, dining and wellness sections, guest reviews slider, gallery with lightbox and FAQ
- Sticky reserve bar on mobile

### Stays

- Six suites with real photography, size, view, occupancy and nightly rate
- Guest-count filters, view filter, sort orders and live search with result count
- Suite detail view with description, amenities and reserve action

### Experiences

- Category filters (on the water, on land, wellness, food & wine)
- Experience booking with date, guests and total calculation

### The Retreat, Journal and Location

- Brand story, values and hosts
- Journal with category filtering and search
- Location guidance, airport transfer and contact forms with validation and reference numbers

### Booking and pricing

- Reserve flow that carries suite, dates and guests through from the booking bar
- Itemised breakdown: nightly rate × nights, tourist tax, total
- Booking reference issued on submission, saved in the browser
- EUR / USD currency toggle that reprices the whole catalogue

### Interface details

- Custom SVG arch-and-sun logo in header and footer
- Legal modals, toast confirmations and form validation throughout
- Fully responsive at mobile, tablet and desktop widths with no horizontal overflow
- State persisted in `localStorage`

## Tech stack

| Layer | Technology |
| --- | --- |
| Markup | HTML5, semantic sections and forms |
| Styling | CSS3 custom properties, grid and flexbox layouts |
| Behaviour | Vanilla JavaScript, no framework |
| State | `localStorage` for bookings, currency and form submissions |
| Typography | Lora serif headlines with italic accents, Karla for labels and UI |
| Imagery | Real photographic images embedded in the page |

## Design system

| Token | Value | Use |
| --- | --- | --- |
| Terracotta | `#BC4517` | Primary actions, accents, logo sun |
| Deep terracotta | `#97360E` | Hover states |
| Soft terracotta | `#D96F3C` | Logo waves, highlights |
| Cream | `#FAF3E8` | Page background |
| Sand | `#EAD9BE` | Panels and rules |
| Ink | `#2C2019` | Headlines and body text |
| Sea | `#175263` | Secondary accent |

Sharp, editorial corners, fine sand-coloured rules and letterspaced uppercase labels keep the interface calm and expensive rather than template-like. Each page has its own layout within the same brand system.

## Pages

| Page | Purpose |
| --- | --- |
| Home | Landing page: hero, booking bar, stays, experiences, reviews, gallery, FAQ |
| Stays | Suite catalogue with filters, search, sort and detail views |
| Experiences | Bookable guest experiences with category filters |
| The Retreat | Story, values, hosts and sustainability |
| Journal | Stories from the cove, with category filtering |
| Location & Contact | Directions, transfers, contact and enquiry forms |

## Run locally

No build step or dependencies. Clone the repository and open `index.html` in a browser, or serve the folder with any static server:

```bash
git clone <repository-url>
cd solmara-coastal-retreat
python3 -m http.server 8000
# then open http://localhost:8000
```

## Project structure

```text
solmara-coastal-retreat/
├── index.html        # Complete self-contained site (markup, styles, scripts, embedded photos)
├── README.md
├── LICENSE
├── .gitignore
└── screenshots/      # Checked desktop and mobile captures used above
```

The application ships as one self-contained `index.html` (about 6.1 MB): styles and scripts are inline and the photographic imagery is embedded as optimised, deduplicated data URIs — each photo is stored once and reused wherever it appears — so the page works from any static host or straight from disk with no asset pipeline. The only external request is the Google Fonts stylesheet for Lora and Karla, with serif and sans fallbacks if it is unavailable.

## Author

**Kinza L.** — WordPress Developer specialising in Elementor, WooCommerce and SEO.

Top Rated on Upwork · 100% Job Success

Services: WordPress website design and development, Elementor landing pages that convert, WooCommerce store setup and optimisation, website redesign and migration, speed optimisation and WordPress fixes.

## Licence

Released under the [MIT Licence](LICENSE).
