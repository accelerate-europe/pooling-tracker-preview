# Distributed Training Tracker, for Accelerate Europe's website

`index.html` on this branch is the whole tracker in one file, built for Accelerate Europe's website from the record of 27 November 2026. It is the same page as the team link, https://accelerate-europe.github.io/pooling-tracker-preview/, except that it does not ask search engines to leave it out.

Download: https://github.com/accelerate-europe/pooling-tracker-preview/raw/website/index.html

## Putting it on the website

1. Save `index.html` in a folder of its own on the site, for example `distributed-training-tracker/index.html`, so that the address reads accelerate-europe.org/distributed-training-tracker/.
2. Add that file to the website's upload list and deploy as usual.

## What the page needs

- One HTML file holds the tracker, its styles, its scripts and the record.
- It loads D3 7.9.0 from cdn.jsdelivr.net and the Inter and Source Sans 3 fonts from Google Fonts.
- It needs no database, no server code and no cookies. It keeps a few choices in the visitor's own browser: the appearance for the open tab, whether the introduction and the map key are open.
- It works on phones, tablets and desktops, in light and dark.

## Citations and updates

- The Cite sheet and the Method page link to the team link until the tracker's address on the website is settled. Once it is, the file is rebuilt with that address.
- The record is refreshed by rebuilding this file; a new `index.html` replaces the old one.
