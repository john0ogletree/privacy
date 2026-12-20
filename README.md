# privacy.jao.life

The privacy policy for [jao.life](https://jao.life) and its sites, at [privacy.jao.life](https://privacy.jao.life).

## What this is

Three files: `index.html`, `sw.js` and `manifest.webmanifest`. Its styles come from the shared stylesheet at `css.jao.life`, with the page colours and print rules (`.page-privacy`) as utility classes on the page elements. The page loads the common banner from `banner.jao.life`, and its tip dialog from `tip.jao.life` only when you open it. A small service worker keeps the page and the shared stylesheet in the browser, so the page also opens with no network, and clears the banner's saved hide choice so the strip shows again on each visit. The tab icon, app icons and share card are in the `media` repo, served at `media.jao.life`, at `privacy/favicon.svg`, `privacy/icon-192.png`, `privacy/icon-512.png`, `privacy/apple-touch-icon.png` and `privacy/og.png`. The SVG tab icon follows the light or dark setting of the device; the app icons stay black on white. A web manifest lets a visitor add the policy to a phone home screen and open it full screen, with a preview of the policy in the install prompt.

It opens from a smartwatch, a phone, a tablet or a TV, follows the light or dark setting of the device, and has no analytics, no cookies and no tracking.

## What the policy says

- The policy covers jao.life and its sites: calc.jao.life, check.jao.life, resume.jao.life, midnight.jao.life and privacy.jao.life.
- The sites set no cookies, use no analytics and run no trackers.
- Files and picture links on check.jao.life are handled in the browser. They are not uploaded to me.
- The banner can save a hide choice in local storage, and service workers keep copies of pages and the shared stylesheet for offline use.
- The tip dialog opens payment providers on their own sites. I do not receive card or bank details.
- GitHub Pages hosts the files and handles its own server logs under GitHub's privacy statement.

## Screen sizes

The page reads from a 200 px watch to a wide TV. Below 300 px the heading, text and padding shrink, and the policy boxes get less padding.

## Share card

<img src="https://media.jao.life/privacy/og.png" width="520" alt="The share card for the page">

This is `privacy/og.png` in the `media` repo, 1200 × 630. It is the image that other sites show when a link to privacy.jao.life is shared.

## Files

`index.html`, `sw.js`, `manifest.webmanifest` and `CNAME`. The page colours and print rules (`.page-privacy`) are utility classes in `kernel.css`. The cache is named `privacy-page-v23`; change that name when the page changes in a way the old copy must not keep.
