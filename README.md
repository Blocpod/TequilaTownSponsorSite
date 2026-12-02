# Tequila Town Sponsorship Site

Standalone static sponsorship site, served from `dist` (see `vercel.json`).

Preview locally: `python3 -m http.server 8765 --directory dist`.

The hero grows with its content so wrapped headlines stay below the header. Desktop typography fits two lines and keeps both buttons visible on shorter laptop screens. With the preview open in Playwright CLI, run the viewport and fallback-font spacing check with `playwright-cli run-code "$(cat tests/hero-spacing.js)"`.

## Partnership questionnaire

The two partnership CTAs open a native dialog. Contact and qualification answers are submitted through the shared Resend handler to `hi@tequila.town`; optional website/social and idea fields can be left blank. If sending fails, answers remain in the form with a copyable email draft as a fallback. Closing and reopening the form preserves answers until the page is refreshed or a successful submission resets them.

No service or dependencies are needed. With JavaScript disabled, the CTAs keep their original direct email behavior. Check email formatting with `node --test tests/partnership-email.test.mjs`.

## Coverage links

Coverage cards in `dist/index.html` link to the matched article or broadcast segment and open in a new tab. Their images, captions and action labels share one native link, including keyboard focus.

Source matching checked November 20, 2026. Exceptions are labeled on the page:

- AOL and MSN show the Miami Herald video “Take a tour of Tequila Town in Miami.” Their exact syndicated URLs could not be verified, so both link to the matching Miami Herald video on Yahoo! News. The AOL URL tested redirected to its homepage.
- Time Out's weekly guide is updated regularly. Its guide clipping links to the stable Tequila Town event listing that contains the same description and photograph.
- Online originals for the Aventura Magazine, Stroll Magazine and Doral Tribune print clippings could not be verified. “View print clipping” opens page 8 of the existing sponsorship deck, where all four print features appear. Replace those destinations if publisher originals become available.

Publisher subscriptions, consent prompts and video availability remain controlled by the publishers. Social screenshots remain recap evidence; no unverified post URLs were added.

## Press pack

`press.html` is a separate, static press page linked only from the homepage footer. It follows this site’s typography, colors and layout conventions. It needs no JavaScript or service. `assets/press/` contains the complete ZIP and individual logos (SVG and transparent PNG), existing brand fonts with copyright notices, four venue JPEGs, a fact sheet and website palette. Photographs are exported from the original venue assets supplied for the Studios gallery; the dark logo is a color variant of the existing white wordmark. Source asset IDs are retained in `tests/press-sources.json`.

Check page links, footer placement and ZIP contents with `python3 tests/check-press.py`. Preview `press.html` with the usual local server. Update the files and ZIP together when the brand pack changes.

## Search and sharing

The preferred site address is `https://tequilatown.miami/`. The homepage and `press.html` each declare a canonical URL, search description, index/follow directive, Open Graph and Twitter cards, favicon links, and WebSite/WebPage structured data. `/index.html` redirects permanently to `/`. The existing `www` host redirect is managed by Vercel.

`dist/robots.txt` allows crawling and points to `dist/sitemap.xml`, which lists the two public canonical pages. Update the sitemap when publishing another public page. Downloads and page-section fragments are not separate sitemap entries.

`dist/assets/img/og-share.jpg` and the icons in `dist/assets/brand/` and `dist/favicon.ico` are unchanged copies of the existing Tequila Town Miami brand assets. The sharing image is 1200 × 630 pixels; icon dimensions are declared in the page heads. Keep titles, descriptions, canonical URLs, social tags and JSON-LD consistent when editing page metadata. The official Instagram is `https://www.instagram.com/tequilatownofficial/`.

Publishing these files does not confirm Google indexing. Sitemap submission and URL inspection are managed separately in Google Search Console.



## Resend inquiry delivery

The inquiry form posts JSON to `https://tequilatownmiami.com/api/forms`. The Miami project owns validation and Resend credentials; this site remains static and needs no secret. Deploy and configure that backend before releasing this client. Only the site’s apex and www HTTPS origins are allowed. The operator receives all existing answers at `hi@tequila.town`, with the visitor as Reply-To. Sending, success and error states are visible; failed submissions keep answers and the existing manual email fallback. No automated reply, database or marketing subscription is created for inquiries.
