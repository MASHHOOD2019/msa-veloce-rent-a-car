# MSA VELOCE Rent-a-Car

Luxury and hypercar rental website for MSA VELOCE, as a single static HTML file.

Author: Mashhood Ali

This is the same MSA VELOCE showroom site as `msa-veloce-aict`, rebuilt as
one file, `code.html`, with no build step. Open that one file in a browser
and you get the same three parts: a full-screen hero with the line
"Velocity Luxury Legacy at Your Command", a fleet of 14 cars with a photo,
a daily price, a top speed and a power figure each, and a "Founders"
section with three people. There is no booking system and no payment step.
Picking a car builds a pre-written WhatsApp message for that car and opens
it in WhatsApp. That is the whole booking flow.

Read this before you open it: **`code.html` is the site. `index.html` is
not.** The `index.html` in this repo is a Vite shell that points at
`/src/main.jsx`, and there is no `src/` folder in this repo, so opening
`index.html` gives you an empty page.

## Screenshots

Real renders of `code.html` served locally, captured 11 Dec 2026 in
headless Chromium on this VM. The page returned HTTP 200. The fleet shot
is the proof of the warning below: the first 7 cars show empty black
photo areas, and only the cars with remote photos show pictures.

![Home page, desktop 1280px](../screenshots/msa-veloce-rent-a-car/homepage-1280.png)

![Home page, phone 390px](../screenshots/msa-veloce-rent-a-car/homepage-390.png)

![Fleet grid, desktop 1280px](../screenshots/msa-veloce-rent-a-car/fleet-1280.png)

The car photos stored in this repo are real files at the repo root - for
example `rolls-ghost.jpg`, `porsche-911.jpg`, `koenigsegg-regera.jpg` and
`mclaren-720s.jpg`. Note the warning in "What is real" below: `code.html`
does not point at most of them the way they are stored, so some fleet
photos will not load as the repo stands.

## What is real, and what is not

Real: the 14-car fleet list inside `code.html`, with the same names, prices,
top speeds and power figures as the Vite version (see the table below).
The page structure is real: hero, fleet grid, founders, footer, all in the
one file, with React 18, Tailwind and Framer Motion loaded from CDNs and the
app code compiled in the browser by Babel.

Not real, and this is the honest part: as stored, this version will not
show the fleet properly. Verified by running it on 11 Dec 2026: of the
15 images on the page, 8 were broken (the hero background plus 7
placeholders), and the browser logged 404 errors for the missing files.

- The first 7 cars in `code.html` point at `assets/lexus_lx600.jpg`,
  `assets/mercedes_e63.jpg` and similar paths, but there is no `assets/`
  folder in this repo. The matching photos exist at the repo root under
  different names (`lexus-lx600.jpg`, `mercedes-e63.jpg`, and so on), so
  those 7 photos will fail to load and fall back to
  `assets/placeholder.svg`, which also does not exist in this repo.
- The other 7 cars (Bentley Flying Spur, Rolls Ghost, Koenigsegg Regera,
  Mercedes C63, Aston Martin DB11, Nissan GTR, BMW M5) point at remote
  `lh3.googleusercontent.com` image links, not at the matching `.jpg`
  files at the repo root. They load only while those remote links stay up.
  Verified on 11 Dec 2026: all 7 remote photos did load in the run.
- The hero background is set to `assets/hero-bg.jpg` and the logo to
  `assets/logo.mp4`. Neither file is in this repo, so the hero has no
  background image and the logo video will not play.
- The `package.json`, `package-lock.json`, `vite.config.js`,
  `tailwind.config.js` and `postcss.config.js` in this repo are leftover
  copies from the Vite version. There is no `src/` folder, so `npm run dev`
  and `npm run build` have nothing to build. Do not run them here.
- The page description names Ferrari and Bugatti, but there is no Ferrari
  and no Bugatti in the 14-car fleet.
- There is no booking, no availability check and no payment. The prices,
  top speeds and power figures are text written in `code.html`; nothing
  checks them against a real rental business. No performance claim is made
  here: the site was run and screenshotted (see Screenshots), but load time
  was not measured.

## The fleet

All 14 cars, exactly as listed in `code.html`. Prices are the daily prices
shown on the site.

| Car | Price per day | Top speed | Power |
|---|---|---|---|
| Lexus LX600 | PKR 75,000/day | 210 km/h | 409 hp |
| Mercedes E63 | PKR 150,000/day | 300 km/h | 603 hp |
| Audi R8 | PKR 220,000/day | 330 km/h | 562 hp |
| Porsche 911 | PKR 190,000/day | 308 km/h | 443 hp |
| Huracan STO | PKR 240,000/day | 325 km/h | 640 hp |
| McLaren 720S | PKR 420,000/day | 341 km/h | 710 hp |
| Mercedes G63 | PKR 160,000/day | 220 km/h | 577 hp |
| Bentley Flying Spur | PKR 350,000/day | 333 km/h | 626 hp |
| Rolls Ghost | PKR 450,000/day | 250 km/h | 563 hp |
| Koenigsegg Regera | PKR 2,500,000/day | 402+ km/h | 1500 hp |
| Mercedes C63 | PKR 110,000/day | 250 km/h | 469 hp |
| Aston Martin DB11 | PKR 200,000/day | 300 km/h | 503 hp |
| Nissan GTR | PKR 95,000/day | 315 km/h | 600 hp |
| BMW M5 | PKR 120,000/day | 305 km/h | 600 hp |

## Usage

| Action | What it does |
|---|---|
| Open `code.html` | Hero, fleet and founders load from the one file |
| Explore Fleet | Scrolls smoothly to the fleet grid (`#fleet`) |
| Hover a car card | Card lifts, photo zooms, "Reserve via WhatsApp" appears |
| Reserve via WhatsApp | Opens WhatsApp with a pre-written message for that car |
| Owners in the nav | Scrolls to the founders section (`#owners`) |
| Home / Contact in the nav | Shown in the nav; neither goes anywhere (no link is set on them) |
| Start Reservation / Book Now | Buttons are shown; neither opens a booking form |

## How it works

`code.html` (608 lines) is the whole site. There is no build step and no
server code. The page loads React 18.3.1, ReactDOM, Babel Standalone
7.29.0 and Framer Motion 11.11.17 from unpkg, and Tailwind from its CDN,
then runs the app from a `<script type="text/babel">` block that Babel
compiles in the browser. That is why the first load is slower than the
Vite version: the browser downloads the libraries and compiles the code
on every visit.

Inside that one script, the same parts as the Vite version are defined as
plain functions:

- `PersistentBackground` - a fixed full-screen background using
  `FadingVideo` with the hero image. In this version the source is the
  still image `assets/hero-bg.jpg`, not a video, and the file is missing
  (see above).
- `FadingVideo` - fades the background media in over 500 ms with
  `requestAnimationFrame`. It handles both video and image sources.
- `BlurText` - the hero headline, shown word by word with a blur-in
  effect, driven by `IntersectionObserver` and Framer Motion.
- `Fleet` - the 14 cars in a grid (1 column on mobile, up to 4 on wide
  screens). Each card shows the photo, name, price, top speed and power,
  and builds the WhatsApp link for that car. A failed photo falls back to
  `assets/placeholder.svg`.
- `Navbar` and `LogoWithParticles` - the fixed top bar. The logo is a
  video in a circle with 18 small white particles drawn on a canvas
  around it, orbiting and pushed away from the mouse pointer.
- `Owners` - three founder cards: Mashhood Ali (CEO & Owner), Shayan
  (CEO & Deal Maker) and Aryan (CEO & Investor - note this version says
  Investor, where the Vite version says Operations Partner).
- The "liquid glass" look is the same hand-written CSS as the Vite
  version: near-transparent white backgrounds, `backdrop-filter: blur`,
  and a thin gradient border. Fonts are Instrument Serif for headings and
  Barlow for body text, loaded from Google Fonts.

## Build and run

There is no build step. Verified on this VM on 11 Dec 2026: the folder
was served with `python3 -m http.server` (port 18001, because port 8000
was already in use on this VM) and `code.html` returned HTTP 200 and
rendered. The command below uses port 8000, which works on a clean
machine.

```bash
# Serve the folder (any static server works), then open code.html:
python3 -m http.server 8000
# then open http://localhost:8000/code.html
```

Or open `code.html` directly from the folder with a double-click. The CDN
links (React, Tailwind, Google Fonts, and the 7 remote car photos) need
internet access; without it the page will not render. Do not use
`index.html` - it points at a `src/main.jsx` that does not exist here -
and do not run `npm run dev` or `npm run build` in this repo.

## Requirements

- A modern browser with JavaScript on. Without JavaScript the page shows
  only the "This application requires JavaScript" message.
- Internet access for the React, Babel, Tailwind and Framer Motion CDNs,
  Google Fonts, and the 7 remote car photos.
- To fix the fleet photos as stored, the 7 local `assets/...` paths in
  `code.html` need to point at the matching `.jpg` files at the repo root,
  and the missing `assets/hero-bg.jpg`, `assets/logo.mp4` and
  `assets/placeholder.svg` need to be added. That fix has not been made
  here.
