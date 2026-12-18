# Changelog

Notable changes to privacy.jao.life. Dates and times are UTC, newest first.

## 2026-12-18

### 16:49 UTC

- Switch the SVG tab icon to a dark tile with white art in dark mode.

### 08:16 UTC

- Use the new John Ogletree branded favicon, ICO fallback and app icons.
- Mark the 192 px app icon as maskable too.

### 07:11 UTC

- Remove Patreon from the list of sites the policy names.
- Bump the page cache to v19.

### 01:55 UTC

- Add a small ICO favicon fallback for old browsers, bookmarks and crawlers.
- Bump the page cache to v18.

### 01:04 UTC

- Match the home screen and Apple touch icons to the new black J mark favicon.

### 00:05 UTC

- The page now fills the screen at every width, and its text, spacing and sizes scale with the screen.

## 2026-12-17

### 23:42 UTC

- Add phone and desktop screenshots to the web manifest, so the install prompt shows a preview of the policy.

### 23:34 UTC

- Add a web manifest and app icons, so the policy can be added to a phone home screen and open full screen.
- Allow the manifest in the content security policy.
- Bump the page cache to v17.

### 23:24 UTC

- Note the covered sites list, including `calc.jao.life` and `midnight.jao.life`, in the README.

### 23:14 UTC

- Cover `calc.jao.life` in the sites list of the policy.
- Bump the page cache to v16.

### 23:13 UTC

- Cover `midnight.jao.life` in the sites list of the policy.
- Bump the page cache to v15.

### 22:28 UTC

- Remove the scam.jao.life section and its entry in the sites list for now.
- Bump the page cache to v14.

### 22:05 UTC

- Say that the source alert link on scam.jao.life, shown for a local list match, does not include the checked value.
- Bump the page cache to v13.

### 21:10 UTC

- Add the Australian reporting links (Scamwatch and ReportCyber) to the scam.jao.life section.
- Bump the page cache to v12.

### 21:01 UTC

- Update the scam.jao.life section to name the new UK and Canada reporting links and say they do not include the checked value.
- Bump the page cache to v11.

### 20:55 UTC

- Add that reporting links to the FTC and FBI IC3 on scam.jao.life do not include the checked value.
- Bump the page cache to v10.

### 20:49 UTC

- Say that optional public database links on scam.jao.life include the checked value only when you choose to open them.
- Bump the page cache to v9.

### 19:55 UTC

- Cover `scam.jao.life` in the policy and say that phone numbers and email addresses on it stay in the browser.
- Add the scam checker to the sites list and the README.
- Bump the page cache to v8.

### 19:40 UTC

- Load the tab icon from `media.jao.life/privacy/favicon.svg` instead of an inline data URL.
- Allow `media.jao.life` in the content security policy for images.
- Bump the page cache to v7.

### 19:15 UTC

- Remove the data repo and its shared script. Put the email links, email note and footer back in the page.
- Remove data.jao.life from the policy text and the content security policy, and stop caching the shared data files.
- Bump the page cache to v6.

### 18:32 UTC

- Add the global footer from data.jao.life and remove the local footer.
- Update the policy text to name the global footer and change the last updated date to 17 December 2026.
- Bump the page cache to v5.

### 18:10 UTC

- Remove the check and resume submodules and the workflows that moved their pointers.
- Remove the README note about the submodules and pointer workflows.

## 2026-12-16

### 19:00 UTC

- Show a share card from `media.jao.life/privacy/og.png` when the page is shared.
- Add the Open Graph and Twitter image tags and use the large Twitter card.
- Add the share card to the README.
- Bump the page cache to v4.

### 00:32 UTC

- Add a workflow that moves this repo's pointers in `check` and `resume` when `main` changes, and note it in the README.

## 2026-12-15

### 19:19 UTC

- Add the check and resume repos as git submodules at `check/` and `resume/`.
- Note the submodules in the README.

### 19:06 UTC

- Add a workflow that moves this repo's submodule pointer in the root repo as soon as `main` changes.

### 18:38 UTC

- Load the renamed shared stylesheet, `kernel.css`, and bump the page cache to v3.

### 16:58 UTC

- Shrink the heading, text, page padding and policy box padding below 300 px.
- Add a README screen sizes note.

### 10:08 UTC

- Load the email address and the temporary email note from the shared data file at data.jao.life.
- Describe the shared data file in the policy, allow data.jao.life in the content security policy and keep the shared data files for offline use in the service worker.

### 09:59 UTC

- Add a note that the contact email address is temporary until my own email service is back online.

### 09:56 UTC

- Rewrite the email retention sentence in plain English.

### 09:44–10:05 UTC

- Add the privacy policy page at privacy.jao.life.
- Add a service worker for offline use and the banner hide reset, and use the shared banner and tip dialog.
- Add the README and this changelog.
