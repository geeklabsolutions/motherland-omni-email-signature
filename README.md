# Motherland OMNi email signature

A page for the Motherland OMNi team to build, copy and install their email signature, with an optional leave notice and image banner.

Live page: https://geeklabsolutions.github.io/motherland-omni-email-signature/

- `index.html`: the signature builder. Under **Your details**, fill in sign-off, name, job title and numbers and pick the Festive or Regular logo. Under **Banners**, add a leave notice ("I will be on leave over the festive season", with dates and who to contact) and/or an image banner. Then copy the signature and follow the install steps for Outlook, Gmail, Apple Mail or phones.
- `signature.html`: Kalyn Fagan's signature (festive logo, no banners) as a standalone HTML file.
- `images/`: the logos and social icons the signature loads.

## On phones

The signature is built to fit phone screens without media queries (signature editors strip them):

- The logo and the details are two `align="left"` tables. On a computer they sit side by side, exactly as in Kalyn's original. On a phone the details drop under the logo.
- The contact line breaks before a bullet, never inside a number, and the address, leave notice, image banner, divider and disclaimer shrink to fit (`width:100%; max-width:600px`, with `width="600"` kept for Outlook).
- The disclaimer wraps at 600 px, the same width as the divider line above it.
- On the page, the preview has a **Computer / Phone** switch. On a phone the page opens in Phone view, with the form above the preview.

## Images

The signature loads its images from this repository through GitHub Pages, at `https://geeklabsolutions.github.io/motherland-omni-email-signature/images/`:

- `omni-signature-snow-270.gif`: festive logo, animated (the OMNi logo turns into a bauble)
- `omni-signature-logo-270.png`: regular logo (the first frame of the festive one)
- `facebook.png`, `instagram.png`, `x.png`, `linkedin.png`

Keep this repository public and GitHub Pages switched on (Settings > Pages > Deploy from a branch > `main` / root). Renaming, moving or deleting these files breaks every signature already in use.

## Banners

- **Leave notice:** an HTML banner in OMNi navy and gold, so each person can set their own heading, dates, cover contact and closing line. No image needed.
- **Image banner:** staff paste the web address of an image that's already online (https only). The page reads its size and shows it up to 600 px wide. To offer a banner to everyone, add the image to `images/` and share its address, for example `https://geeklabsolutions.github.io/motherland-omni-email-signature/images/your-banner.png`.

## Editing

- **On the page:** change the details or banners, then copy again. Each browser remembers what was typed.
- **In `signature.html`:** the sign-off, name, job title, phone and mobile sit straight after the `<!-- SIGN-OFF -->`, `<!-- NAME -->`, `<!-- TITLE -->`, `<!-- PHONE -->` and `<!-- MOBILE -->` markers. Lines left empty on the page are left out of the file. Every link is an `href` value. Phone links are written `tel:+27100062357`, with no spaces.
- **Leave notice and banner:** they sit between `<!-- LEAVE NOTICE START -->` / `<!-- LEAVE NOTICE END -->` and `<!-- BANNER START -->` / `<!-- BANNER END -->`. Delete a block, markers included, to remove it.
- **After the holidays:** switch to Regular on the page and copy again, or in `signature.html` change `omni-signature-snow-270.gif` to `omni-signature-logo-270.png`. The page picks Festive by default until 15 January 2027 and Regular after that (`FESTIVE_UNTIL` in `index.html`).
- **Company details** (website, address, social links, disclaimer) are set in `index.html`: `SITE`, `MAP`, `SOCIAL` and the `SIG` template. Kalyn's defaults are in `DETAILS`.
