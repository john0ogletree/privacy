# Changelog

Notable changes to privacy.jao.life. Dates and times are Eastern Time (Augusta, Georgia), newest first.

## 2027-01-01

### 17:30 ET

- Add the shared search box from `search.embed.js`. It highlights matching words on the page. Bump the saved copy to `privacy-page-v51` and update the README.

### 16:05 ET

- Add Markdown Preview to the sites the policy covers, name the draft key `jao-markdown-draft` in the policy and README, and bump the saved copy to `privacy-page-v50`.

### 00:50 ET

- Remove Chime from the payment methods in the policy and from the tip card, update the Last updated date to 1 January 2027, and bump the saved copy to `privacy-page-v49`.

## 2026-12-31

### 22:20 ET

- Add 2048 to the sites the policy covers, name the 2048 best-score key `jao-2048-best` in the policy and README, and bump the saved copy to `privacy-page-v48`.

### 22:00 ET

- Name the Snake best-score keys `jao-snake-best-slow`, `jao-snake-best` (Normal), and `jao-snake-best-fast` in the policy and README, and bump the saved copy to `privacy-page-v47`.

### 18:25 ET

- Add Snake to the sites the policy covers, name the Snake best-score key `jao-snake-best` in the policy and README, and bump the saved copy to `privacy-page-v46`.

### 16:10 ET

- Name the Minesweeper best-time key `jao-minesweeper-best` in the policy and README, and bump the saved copy to `privacy-page-v45`.

### 15:46 ET

- Add Minesweeper to the sites the policy covers, update the Last updated date to 31 December 2026 and the README, and bump the saved copy to `privacy-page-v44`.

## 2026-12-30

### 16:31 ET

- Move the share card and install screenshots into single-file repos, update links and manifest screenshots, and bump the page cache to `privacy-page-v43`.

### 16:05 ET

- Remove the Map link and policy section, update the README, and bump the saved copy to `privacy-page-v42`.

### 14:38 ET

- Update the remaining jao.life labels and description text to use the GitHub Pages addresses, and bump the saved copy to `privacy-page-v41`.

### 13:58 ET

- Update the content security policy inline script hashes after the GitHub Pages URL change, and bump the saved copy to `privacy-page-v40`.

### 13:51 ET

- Move the page to `https://john0ogletree.github.io/privacy/`, remove the custom domain and CNAME file, update manifest links, and bump the saved copy to `privacy-page-v39`.

### 12:47 ET

- Load icons from `icon.jao.life`, allow `icon.jao.life` in the content security policy image list, and bump the saved copy to `privacy-page-v38`.
### 12:18 ET

- Replace utility classes on the privacy page with semantic component names and bump the saved copy to `privacy-page-v37`.

### 10:01 ET

- Load the page style sheet `privacy.css` from `css.jao.life` after `kernel.css`, keep it in the service worker, and bump the saved copy to `privacy-page-v36`.

### 09:03 ET

- Restore the regular page markup, class names, content security policy hash and cache name used with the regular style sheet.

## 2026-12-29

### 23:11 ET

- Restore the tip card title line height and update the content security policy hash for the inline tip loader.

### 18:14 ET

- Use utility classes only for the shared footer, work-in-progress notice, 404 page and banner host; remove the old class hooks from the markup and script, load `site.js?v=2`, and bump the cache to `privacy-page-v36`.

## 2026-12-27

### 09:12 ET

- Add a work in progress notice under the title and a line in the footer. The notice uses the `.site-wip` rule in `kernel.css`. Bump the cache to `privacy-page-v35` and update the README.

## 2026-12-27

### 16:05 ET

- Add search.jao.life back to the covered sites and note that the search page keeps its MCU film list on your device. Bump the cache to `privacy-page-v34` and update the README.

## 2026-12-27

### 15:35 ET

- Add map.jao.life to the covered sites and add a Map on map.jao.life section: the page loads the Leaflet library from unpkg.com and map tiles from tile.openstreetmap.org, with no cookies, no referrer and nothing saved in the browser. Bump the cache to `privacy-page-v33` and update the README.

## 2026-12-27

### 14:30 ET

- Remove search.jao.life from the policy, since that site and its repo are deleted. Drop the line about the search page keeping its MCU film list on your device, update the Last updated and Updated dates to December 27, 2026, bump the cache to `privacy-page-v32` and update the README.

## 2026-12-26

### 19:40 ET

- Say that the search page keeps its MCU film list on your device, in place of the search index, bump the cache to `privacy-page-v31` and update the README.

### 18:25 ET

- Cover search.jao.life in the policy, note that the search page keeps its search index on your device, update the Last updated and Updated dates to December 26, 2026, bump the cache to `privacy-page-v30` and update the README.

## 2026-12-24

### 18:20 ET

- Load the shared helper script from `js.jao.life` as `https://js.jao.life/site.js?v=1`, allow `https://js.jao.life` in the content security policy, bump the cache to `privacy-page-v29`, name `js.jao.life` in the script note and update the README.

## 2026-12-22

### 01:12 ET

- Add `updates.jao.life` to the list of sites this policy covers, point the Updates link in the footer and `404.html` at `updates.jao.life`, and update the last-updated and footer dates to 22 December 2026.
- Bump the page cache to `privacy-page-v28`.

## 2026-12-21

### 15:20 ET

- Add `review.jao.life` to the list of sites this policy covers, and update the last-updated and footer dates to 21 December 2026.
- Bump the page cache to `privacy-page-v27`.

## 2026-12-20

### 22:05 ET

- Add the shared helper script from `css.jao.life/site.js` to the page and allow it in the content security policy. It adds the Auto, Light and Dark theme buttons to the footer, saved in this browser only under `jao-theme`.
- Add a paragraph to "Local storage and offline files" about the saved theme choice (`jao-theme` in local storage, not a cookie, never sent anywhere), and list the shared helper script among the files from my own domains. Update the last-updated date to 20 December 2026.
- Rework the footer: contact email, About note, updated date and links to `jao.life`, `jao.life/updates/` and `privacy.jao.life`.
- Add `404.html`, a copy of the shared not-found page.
- Cache `https://css.jao.life/site.js` in the service worker beside the shared stylesheet. Bump the cache to `privacy-page-v26`.
- Note the new footer, stored theme choice, helper script and 404 page in the README.

## 2026-12-19

### 23:48 ET

- Use colon responsive class names on the privacy page, such as `max-w-300:text-23`, `max-w-240:var-card-gap`, `max-h-480:gap-4`, `print:pb-0` and `light:shadow-2`. The page looks the same. Bump the cache to `privacy-page-v25`.

### 23:05 ET

- Share more duplicate utility classes in `css.jao.life/kernel.css`, so the page uses fewer class names and the shared stylesheet is smaller. The page looks the same. Bump the cache to `privacy-page-v24`.

### 22:08 ET

- Share duplicate utility classes in `css.jao.life/kernel.css`, so the page uses fewer class names and the shared stylesheet is smaller. The page looks the same. Bump the cache to `privacy-page-v23`.

### 21:49 ET

- Go back to one global utility-first stylesheet. Remove the local `page.css` file, put the page colours and print rules in `css.jao.life/kernel.css` as utility classes, and load only the shared stylesheet. Remove the page's own stylesheet from the content security policy and the service worker cache. Update the policy text to say service workers keep the page and the shared stylesheet only. Bump the cache to `privacy-page-v22`.

### 21:07 ET

- Update the policy text so it says service workers keep each page's own stylesheet too, not only the shared stylesheet. Bump the page cache to `privacy-page-v21`.

### 20:47 ET

- Move the page colours and print rules (`.page-privacy`) into a local `page.css` file loaded after `kernel.css`. Allow the page's own stylesheet in the content security policy and keep it in the service worker cache. Bump the cache to `privacy-page-v20`. The page looks the same.

## 2026-12-18

### 11:49 ET

- Switch the SVG tab icon to a dark tile with white art in dark mode.

### 03:16 ET

- Use the new John Ogletree branded favicon, ICO fallback and app icons.
- Mark the 192 px app icon as maskable too.

### 02:11 ET

- Remove Patreon from the list of sites the policy names.
- Bump the page cache to v19.

## 2026-12-17

### 20:55 ET

- Add a small ICO favicon fallback for old browsers, bookmarks and crawlers.
- Bump the page cache to v18.

### 20:04 ET

- Match the home screen and Apple touch icons to the new black J mark favicon.

### 19:05 ET

- The page now fills the screen at every width, and its text, spacing and sizes scale with the screen.

### 18:42 ET

- Add phone and desktop screenshots to the web manifest, so the install prompt shows a preview of the policy.

### 18:34 ET

- Add a web manifest and app icons, so the policy can be added to a phone home screen and open full screen.
- Allow the manifest in the content security policy.
- Bump the page cache to v17.

### 18:24 ET

- Note the covered sites list, including `calc.jao.life` and `midnight.jao.life`, in the README.

### 18:14 ET

- Cover `calc.jao.life` in the sites list of the policy.
- Bump the page cache to v16.

### 18:13 ET

- Cover `midnight.jao.life` in the sites list of the policy.
- Bump the page cache to v15.

### 17:28 ET

- Remove the scam.jao.life section and its entry in the sites list for now.
- Bump the page cache to v14.

### 17:05 ET

- Say that the source alert link on scam.jao.life, shown for a local list match, does not include the checked value.
- Bump the page cache to v13.

### 16:10 ET

- Add the Australian reporting links (Scamwatch and ReportCyber) to the scam.jao.life section.
- Bump the page cache to v12.

### 16:01 ET

- Update the scam.jao.life section to name the new UK and Canada reporting links and say they do not include the checked value.
- Bump the page cache to v11.

### 15:55 ET

- Add that reporting links to the FTC and FBI IC3 on scam.jao.life do not include the checked value.
- Bump the page cache to v10.

### 15:49 ET

- Say that optional public database links on scam.jao.life include the checked value only when you choose to open them.
- Bump the page cache to v9.

### 14:55 ET

- Cover `scam.jao.life` in the policy and say that phone numbers and email addresses on it stay in the browser.
- Add the scam checker to the sites list and the README.
- Bump the page cache to v8.

### 14:40 ET

- Load the tab icon from `media.jao.life/privacy/favicon.svg` instead of an inline data URL.
- Allow `media.jao.life` in the content security policy for images.
- Bump the page cache to v7.

### 14:15 ET

- Remove the data repo and its shared script. Put the email links, email note and footer back in the page.
- Remove data.jao.life from the policy text and the content security policy, and stop caching the shared data files.
- Bump the page cache to v6.

### 13:32 ET

- Add the global footer from data.jao.life and remove the local footer.
- Update the policy text to name the global footer and change the last updated date to 17 December 2026.
- Bump the page cache to v5.

### 13:10 ET

- Remove the check and resume submodules and the workflows that moved their pointers.
- Remove the README note about the submodules and pointer workflows.

## 2026-12-16

### 14:00 ET

- Show a share card from `media.jao.life/privacy/og.png` when the page is shared.
- Add the Open Graph and Twitter image tags and use the large Twitter card.
- Add the share card to the README.
- Bump the page cache to v4.

## 2026-12-15

### 19:32 ET

- Add a workflow that moves this repo's pointers in `check` and `resume` when `main` changes, and note it in the README.

### 14:19 ET

- Add the check and resume repos as git submodules at `check/` and `resume/`.
- Note the submodules in the README.

### 14:06 ET

- Add a workflow that moves this repo's submodule pointer in the root repo as soon as `main` changes.

### 13:38 ET

- Load the renamed shared stylesheet, `kernel.css`, and bump the page cache to v3.

### 11:58 ET

- Shrink the heading, text, page padding and policy box padding below 300 px.
- Add a README screen sizes note.

### 05:08 ET

- Load the email address and the temporary email note from the shared data file at data.jao.life.
- Describe the shared data file in the policy, allow data.jao.life in the content security policy and keep the shared data files for offline use in the service worker.

### 04:59 ET

- Add a note that the contact email address is temporary until my own email service is back online.

### 04:56 ET

- Rewrite the email retention sentence in plain English.

### 04:44–05:05 ET

- Add the privacy policy page at privacy.jao.life.
- Add a service worker for offline use and the banner hide reset, and use the shared banner and tip dialog.
- Add the README and this changelog.
