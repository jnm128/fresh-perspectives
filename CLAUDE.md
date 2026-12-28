# Fresh Perspectives website

Static site for a UX book club run by Joanna Minott and Bhavna Bhavanishankar. Plain HTML and CSS with inline styles and small inline scripts. No framework, no build step.

## Layout

- `docs/` is the published site. Nothing private goes in it.
- `docs/index.html` is home. The others are `who-we-are`, `how-it-works`, `events`, `the-shelf`, `newsletter`, `community-guidelines`, `code-of-conduct` and `privacy-policy`.
- `docs/images/` holds the two moderator photos, the season's book cover, the site icon and `share.png`, the picture shown when a page is shared.
- Each page has its own search description and share tags in its head. A new page needs them too, plus a line in `docs/sitemap.xml`.
- The header, About and Participate menus, and footer are repeated in all nine pages. Change one, change them all.

Preview with `python3 -m http.server 8000 --directory docs`. Check changes at 1280px and 390px wide, with no sideways scrolling.

This began as a Claude Design canvas. The two do not sync, so this repository is the one to edit from now on.

## Brand

- Zest `#F5E642`, Ink `#0D0D0D`, Cream `#FAFAF5`, Rind `#E8E4D8`
- Space Grotesk 700 for headings, DM Sans 400 and 500 for body text
- Text on Ink buttons and tags is Cream, never Zest or pure white
- Logo: half circle with spokes. In the hero grid it sits in the middle tile and does not move
- Tagline: "The UX book club for the curious and opinionated"
- Voice: concrete, curious, warm, plain. Short sentences

## Rules

- The only real photos are Joanna's and Bhavna's. Don't add call screenshots or group photos.
- Don't add a photo or drawing of anyone who hasn't agreed to it.
- Motion must respect `prefers-reduced-motion`.
- Keep `NEWSLETTER_FORM_URL` honest: while it is empty, the form must say the email wasn't saved.
- Upcoming sessions come from the Luma embed in `events.html`. Don't hard-code dates.
