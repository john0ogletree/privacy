# privacy.jao.life

The privacy policy for [jao.life](https://jao.life) and its sites, at [privacy.jao.life](https://privacy.jao.life).

## What this is

Three files: `index.html`, `sw.js` and `manifest.webmanifest`. Its styles come from the shared stylesheet at `css.jao.life`, with the page colours and print rules (`.page-privacy`) as utility classes on the page elements. The page loads the shared helper script from `js.jao.life/site.js?v=1`, the common banner from `banner.jao.life`, and its tip dialog from `tip.jao.life` only when you open it. The helper script adds the Auto, Light and Dark buttons to the footer and saves the theme choice in this browser only, under `jao-theme` in local storage. A small service worker keeps the page, the shared stylesheet and the helper script in the browser, so the page also opens with no network, and clears the banner's saved hide choice so the strip shows again on each visit. The page shows a notice under the title that the site is a work in progress, using the `.site-wip` rule in `kernel.css`, and a line in the footer. The footer has an About note, the updated date and links to `jao.life`, `updates.jao.life` and `privacy.jao.life`, plus the contact email. The 404 page is a copy of the shared `css/404.html`. The tab icon, app icons and share card are in the `media` repo, served at `media.jao.life`, at `privacy/favicon.svg`, `privacy/icon-192.png`, `privacy/icon-512.png`, `privacy/apple-touch-icon.png` and `privacy/og.png`. The SVG tab icon follows the light or dark setting of the device; the app icons stay black on white. A web manifest lets a visitor add the policy to a phone home screen and open it full screen, with a preview of the policy in the install prompt.

It opens from a smartwatch, a phone, a tablet or a TV, follows the light or dark setting of the device or the footer theme switch, and has no analytics, no cookies and no tracking.

## What the policy says

- The policy covers jao.life and its sites: calc.jao.life, check.jao.life, resume.jao.life, review.jao.life, search.jao.life, map.jao.life, updates.jao.life, midnight.jao.life and privacy.jao.life.
- The sites set no cookies, use no analytics and run no trackers.
- Files and picture links on check.jao.life are handled in the browser. They are not uploaded to me.
- The search page at search.jao.life searches the MCU film lineup in the browser and keeps its MCU film list in the service worker cache.
- The map page at map.jao.life loads the Leaflet library from unpkg.com and map tiles from tile.openstreetmap.org, with no cookies, no referrer and nothing saved in the browser.
- The footer theme switch can save a theme choice in local storage under `jao-theme`. The banner can save a hide choice in local storage. Service workers keep copies of pages, the shared stylesheet and the shared helper script for offline use.
- The tip dialog opens payment providers on their own sites. I do not receive card or bank details.
- GitHub Pages hosts the files and handles its own server logs under GitHub's privacy statement.

## Screen sizes

The page reads from a 200 px watch to a wide TV. Below 300 px the heading, text and padding shrink, and the policy boxes get less padding.

## Share card

<img src="https://media.jao.life/privacy/og.png" width="520" alt="The share card for the page">

This is `privacy/og.png` in the `media` repo, 1200 × 630. It is the image that other sites show when a link to privacy.jao.life is shared.

## Files

`index.html`, `sw.js`, `manifest.webmanifest`, `404.html` and `CNAME`. The page colours and print rules (`.page-privacy`) are utility classes in `kernel.css`. The cache is named `privacy-page-v35`; change that name when the page changes in a way the old copy must not keep.
