# privacy.jao.life

The privacy policy for [jao.life](https://jao.life) and its sites, at [privacy.jao.life](https://privacy.jao.life).

## What this is

Two page files: `index.html` and `sw.js`. Its styles come from the shared stylesheet at `css.jao.life`. The page loads the common banner from `banner.jao.life`, and its tip dialog from `tip.jao.life` only when you open it. A small service worker keeps the page and its stylesheet in the browser, so the page also opens with no network, and clears the banner's saved hide choice so the strip shows again on each visit. The tab icon and share card are in the `media` repo, served at `media.jao.life`, at `privacy/favicon.svg` and `privacy/og.png`.

It opens from a smartwatch, a phone, a tablet or a TV, follows the light or dark setting of the device, and has no analytics, no cookies and no tracking.

## What the policy says

- The sites set no cookies, use no analytics and run no trackers.
- Files and picture links on check.jao.life are handled in the browser. They are not uploaded to me.
- Phone numbers and email addresses on scam.jao.life stay in the browser for the local check. They are not sent, saved or logged. Optional database links include the value only when you choose to open them. Reporting links to official sites in the US, UK, Canada and Australia do not include the value. A link to the official alert named as the source, shown for a local list match, also does not include the value.
- The banner can save a hide choice in local storage, and service workers keep copies of pages and the shared stylesheet for offline use.
- The tip dialog opens payment providers on their own sites. I do not receive card or bank details.
- GitHub Pages hosts the files and handles its own server logs under GitHub's privacy statement.

## Screen sizes

The page reads from a 200 px watch to a wide TV. Below 300 px the heading, text and padding shrink, and the policy boxes get less padding.

## Share card

<img src="https://media.jao.life/privacy/og.png" width="520" alt="The share card for the page">

This is `privacy/og.png` in the `media` repo, 1200 × 630. It is the image that other sites show when a link to privacy.jao.life is shared.

## Files

`index.html`, `sw.js` and `CNAME`. The cache is named `privacy-page-v13`; change that name when the page changes in a way the old copy must not keep.
