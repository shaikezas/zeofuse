# Zeofuse marketing website

Static HTML/CSS/JS site for Zeofuse (configure a product catalog once, sell on every marketplace). No build step, package manager or test suite.

- Live at https://zeofuse.com. The domain comes from `CNAME`: don't delete it.
- The live site mirrors `main`, so treat a push to `main` as a production release.
- Preview locally: `python3 -m http.server 8000`, then open http://localhost:8000

## Layout

- `index.html`, `suppliers.html`, `channels.html`, `contact.html`: the main pages.
- `partner.html`, `sellers.html`: legacy pages, not linked from the main pages. `sellers.html` still uses the old "Elitecentro" name.
- `css/fancy.css`: current design (`fz-` classes) for the home, suppliers and channels pages. `contact.html` does not load it.
- `css/styles.css`: base styles, loaded by all main pages. Put styles shared with the contact page here.
- `js/scripts.js`: all custom JavaScript. Other files in `js/` are vendor libraries.
- The nav and footer are copied into each page, so change them in every page.

## Forms

- The newsletter and contact forms both post to Formspree form `xgodveyl`, intended to deliver to info@zeofuse.com. The email subject and the `form-type` field tell them apart.
- `form[data-fz-form]` is submitted in the background by `js/scripts.js`, which shows the result in the `.fz-form-status` element next to the form. `data-success` holds the success text.
- `_gotcha` is a hidden spam trap; keep it.
- When testing, mock Formspree: real submissions send real emails.

## Conventions

- Brand orange is `#F47920` (hover `#D96810`). Avoid yellow, gold and peach tones. Font: Poppins.
- Check changes at 390px wide as well as on desktop.

## Hidden on purpose

- Pricing (Essential, Business, Professional, Enterprise) is commented out in `index.html`, along with its nav and footer links on the other pages. Don't re-enable it unless asked.

## Known gaps

- Social, About, Blog, Careers, Privacy Policy and Terms links are `#` placeholders.
- `contact.html`, `partner.html` and `sellers.html` load `js/swiper.min.js`, which doesn't exist.
- `sellers.html` references a missing `images/login.png`.
