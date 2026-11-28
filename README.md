# Kasia Skoczylas — Portfolio

A responsive, single-page portfolio for Kasia Skoczylas, hosted with GitHub Pages. The site is built with plain HTML, CSS, and JavaScript; it has no build step or framework.

## What the site includes

- A visual introduction and biography with custom artwork and portrait images.
- Navigation links to Shorts, Music Videos, Corporate, Animation, Podcast, and CV/Contact.
- A sticky navigation bar that gains a light translucent background while scrolling.
- Responsive layouts for desktop and mobile, using Pixelify Sans for the page text.
- YouTube video embeds, rendered from the portfolio data file. The embeds use YouTube's privacy-enhanced domain.
- A light color scheme declaration to discourage browsers from automatically recoloring the site in dark mode.
- A contact form that opens the visitor's email app using `mailto:`; it does not send messages through a server.

## Repository map

| Path | Purpose |
| --- | --- |
| `index.html` | Page structure and the small script that loads video data and controls section visibility. |
| `styles.css` | Typography, layout, backgrounds, navigation, video presentation, and responsive styling. |
| `data/portfolio.json` | Video titles and links, plus visibility settings for the existing portfolio sections. |
| `.pages.yml` | Pages CMS configuration for editing the existing sections and their videos. |
| `images/` | Portfolio artwork, title graphics, portrait, background, and page icon. |

## Updating portfolio content

Pages CMS is configured to edit `data/portfolio.json`. It can be used to:

- Add, remove, or update videos in Shorts, Music Videos, Corporate, Animation, and Podcast.
- Change a video's title or YouTube link.
- Show or hide an existing section. Hiding a section also hides its navigation link.

The CMS configuration supports the sections already in the site; adding a brand-new section requires a code change. Use a full YouTube video link, Shorts link, or `youtu.be` link. The page extracts the video ID and builds the embed automatically.

To change the design, page text, or images, edit `index.html`, `styles.css`, or the files under `images/`. Keep image references in `index.html` in sync with the filenames in `images/`.

## Previewing locally

Because the page loads `data/portfolio.json` with `fetch`, preview it through a local web server instead of opening `index.html` directly. From the repository folder, run:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000> in a browser. Stop the server with `Ctrl+C` when finished.

## Deployment

The live site is published by GitHub Pages at <https://kasiaskoczylas.github.io/>. Changes merged into the repository's publishing branch (`main`) are deployed by GitHub Pages; allow a short time for the update to appear.

## Development milestones

This repository has evolved through design and feature updates. It does not currently use numbered software releases; these milestones summarize the main stages visible in the project history:

1. **Portfolio foundation** — created the single-page portfolio from the supplied visual design, with biography, project sections, contact area, and image assets.
2. **Visual refinements** — added the Pixelify Sans typography and title artwork, refined the grid background, colors, spacing, alignment, mobile layout, and floating decorative forms.
3. **Navigation and video presentation** — added the scrolling navigation treatment and embedded videos in the existing portfolio sections, including portrait and landscape layouts.
4. **Pages CMS editing** — moved video titles, links, and section visibility into `data/portfolio.json` and configured Pages CMS to edit that content without changing the page layout code.
5. **Light color scheme support** — declared the site's light color scheme in HTML and CSS to reduce unwanted automatic dark-mode recoloring.
