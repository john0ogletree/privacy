# john0ogletree.github.io/privacy

The privacy policy for [john0ogletree.github.io/Link-in-bio](https://john0ogletree.github.io/Link-in-bio) and its sites, at [john0ogletree.github.io/privacy](https://john0ogletree.github.io/privacy).

## In plain words

This page explains what the john0ogletree.github.io sites do with your information.
In short: the sites set no cookies, use no analytics, and run no trackers. These words are explained below.

## Words used here

- **Cookie:** a small file a website can ask your browser to store so it can remember you later.
- **Analytics:** tools that count visitors and see how people use a site.
- **Tracker:** a tool that follows what you do across sites.
- **Referrer:** the address of the page you came from.
- **Service worker:** a small helper that saves copies of pages and files in your browser for offline use. The saved copy is called a cache.
- **Local storage (`localStorage`):** a small storage box inside the browser. It keeps data on this device only, not on a server.
- **Web manifest:** a small setup file. It gives a page a name, colours, and icons, and lets a visitor add the page to a phone home screen.
- **Tab icon:** the small picture in a browser tab. **Home-screen icons:** the pictures on a phone's main screen. **Share card:** the picture shown when a link is shared.
- **Install prompt:** the question a device shows when you choose to add a page to the home screen.
- **Pixel (px):** a tiny dot on a screen.
- **GitHub Pages:** the service that keeps the site files online.

## What the policy says

- The policy covers john0ogletree.github.io/Link-in-bio and its sites, including john0ogletree.github.io/calc, john0ogletree.github.io/check, john0ogletree.github.io/resume, john0ogletree.github.io/review, john0ogletree.github.io/search, john0ogletree.github.io/updates, john0ogletree.github.io/midnight, john0ogletree.github.io/minesweeper, john0ogletree.github.io/snake, john0ogletree.github.io/2048, john0ogletree.github.io/markdown, and john0ogletree.github.io/privacy. It also covers the files these sites load from john0ogletree.github.io/css, john0ogletree.github.io/banner, john0ogletree.github.io/Tip, john0ogletree.github.io/media, and the single-image picture repos.
- The sites set no cookies, use no analytics, and run no trackers.
- Files and picture links on john0ogletree.github.io/check are handled in your browser. They are not uploaded to me.
- The search page at john0ogletree.github.io/search searches the catalog in your browser. It keeps the catalog in the service worker's saved copy for offline use.
- The footer theme switch can save a theme choice in local storage under `jao-theme`. The banner can save a hide choice in local storage. The Minesweeper page can save best times in local storage under `jao-minesweeper-best`. The Snake page can save a best score for each speed in local storage under `jao-snake-best-slow`, `jao-snake-best` (Normal), and `jao-snake-best-fast`. The 2048 page can save a best score in local storage under `jao-2048-best`. The Markdown Preview page can save a draft in local storage under `jao-markdown-draft`. Service workers keep copies of pages, the shared and page style sheets, and the shared helper script for offline use.
- The tip dialog opens payment providers on their own sites. I do not receive card or bank details.
- GitHub Pages keeps the files online and handles its own server logs under GitHub's privacy statement.

## What this site is made of

The site uses three files: `index.html`, `sw.js`, and `manifest.webmanifest`.
Its styles come from the shared style sheet `kernel.css` and the page style sheet `privacy.css` at `john0ogletree.github.io/css`.
The page loads the shared helper script from `john0ogletree.github.io/js/site.js?v=1`, the shared search box script from `john0ogletree.github.io/search/search.embed.js`, the common banner from `john0ogletree.github.io/banner`, and its tip dialog from `john0ogletree.github.io/Tip` only when you open it.
The search box highlights matching words on the page and keeps nothing.

The helper script adds the **Auto**, **Light**, and **Dark** buttons to the footer. It saves the theme choice in this browser only, under `jao-theme`.
A service worker keeps the page, the shared and page style sheets, and the helper script in the browser, so the page also opens with no network. It clears the banner's saved hide choice, so the strip shows again on each visit.

The page shows a work-in-progress notice under the title and a line in the footer.
The footer has an About note, the updated date, links to `john0ogletree.github.io/Link-in-bio`, `john0ogletree.github.io/updates`, and `john0ogletree.github.io/privacy`, and the contact email.
The 404 page is a copy of the shared `css/404.html`.

The tab icon and home-screen icons are in the `icon` repo at `john0ogletree.github.io/icon/privacy/`. The share card is in the `privacy-og` repo at `john0ogletree.github.io/privacy-og/og.png`.
The tab icon follows the light or dark setting of the device. The home-screen icons stay black on white.
The web manifest lets a visitor add the policy to a phone home screen and open it full screen. The install prompt shows a preview of the policy.

It opens from a watch, phone, tablet, computer, or TV. It follows the light or dark setting of the device, or the footer theme switch. It has no analytics, no cookies, and no tracking.

## Screen sizes

The page reads from a 200 px watch to a wide TV. Below 300 px, the heading, text, and padding shrink, and the policy boxes get less padding.

## Share card

<img src="https://john0ogletree.github.io/privacy-og/og.png" width="520" alt="The share card for the page">

This is `og.png` in the `privacy-og` repo, 1200 × 630. It is the picture that other sites show when a link to john0ogletree.github.io/privacy is shared.

## Files

`index.html`, `sw.js`, `manifest.webmanifest`, and `404.html`.
The saved copy in the service worker is named `privacy-page-v51`. Change that name when the page changes in a way the old copy must not keep.

The site has no build step, no ready-made code packages, and no server.
