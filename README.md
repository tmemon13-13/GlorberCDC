# Gloryber's Child Development Center

A static, no-build-step website (plain HTML/CSS/JS) for Gloryber's Child Development Center.

## Running locally

No build tools needed. From this folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser.

## Before you launch

Everything below is filled in with placeholder text (in brackets, e.g. `[Phone Number]`) so the site is safe to preview but not yet ready to publish. Search each file for `[` to find them all.

- **`index.html`**
  - Address, phone, email, hours (hero, contact section, footer)
  - Capacity/classroom stats in the stats bar (`[150+]`, `[6]`, `[15+]`)
  - Founder/owner name(s) and years of experience in the Welcome section
  - Ratios and capacity numbers on each program card
  - Parent testimonial quotes and names
  - Google Maps embed (`.map-placeholder`) — replace with an `<iframe>` embed
  - Facebook/Instagram links in the header/footer social row
- **Photos**: replace the dashed placeholder boxes (hero, welcome section, facility gallery) with real photos of the space, staff, and children. Each placeholder is a `<div>` you can swap for an `<img>` tag — the surrounding CSS (rounded corners, shadow) will still apply if you keep the same class names.
- **Contact form**: the form in `#contact` doesn't send anywhere yet — it just shows a message on submit (see `js/main.js`). To make it functional, wire it to a form backend (e.g. Formspree, Netlify Forms) or your own server endpoint.

## Structure

```
index.html       All page content/sections
css/style.css     Styling (colors/fonts as CSS variables at the top)
js/main.js        Mobile nav, FAQ accordion, form handling
images/           Favicon (swap for a real logo/favicon when you have one)
```

## Brand

Colors and fonts live as CSS custom properties at the top of `css/style.css` (`:root`) — change them there to restyle the whole site at once. Currently: coral `#FF8A5B`, teal `#2DD4BF`, yellow `#FFD166`, on a warm cream background, with Baloo 2 for headings and Inter for body text.
