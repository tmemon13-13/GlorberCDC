# Gloryber Child Development Center

A static, no-build-step website (plain HTML/CSS/JS) for Gloryber Child Development Center — a fully bilingual multi-page site: Home, Programs, Our Approach, Facility, Families Say, FAQ, and Contact, each with an English and Spanish version.

## Running locally

No build tools needed. From this folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser.

## Before you launch

The only thing still missing is the **phone number** — everything else from the Parent & Family Handbook cover (address, email, tagline, licensing line) is already filled in across every page. Search all files for `[` to find remaining placeholders:

- **Phone number** — appears in the hero, footer, and contact page of every file (`[Phone Number]`)
- **Capacity/classroom stats** in the homepage stats bar (`[150+]`, `[6]`, `[15+]`) and per-program ratios/capacity on `programs.html`
- **Founder/owner name(s) and years of experience** in the Welcome section of `index.html`
- **Parent testimonial quotes and names** on `testimonials.html`
- **Google Maps embed** (`.map-placeholder` on `contact.html`) — replace with a real `<iframe>` embed for 2006 Belle View Blvd, Alexandria, VA 22307
- **Facebook/Instagram links** in the header/footer social row on `contact.html`

- **Logo**: `images/logo.png` is currently a placeholder. Replace it (same filename) with your real Gloryber logo — it's used for both the header logo and the browser favicon, so one file covers both.
- **Photos**: replace the dashed placeholder boxes (hero, welcome section, facility gallery) with real photos of the space, staff, and children. Each placeholder is a `<div>` you can swap for an `<img>` tag — the surrounding CSS (rounded corners, shadow) will still apply if you keep the same class names.
- **Contact form**: the form on `contact.html` doesn't send anywhere yet — it just shows a message on submit (see `js/main.js`). To make it functional, wire it to a form backend (e.g. Formspree, Netlify Forms) or your own server endpoint.

## Structure

```
index.html          Home (English) — hero, welcome, quick links, enrollment CTA
programs.html        Age-based classrooms + a day in the life
approach.html        Teaching philosophy / pillars, incl. "Bilingual by Design"
facility.html        Campus features + photo gallery
testimonials.html    Parent quotes
faq.html             Frequently asked questions (accordion)
contact.html         Contact info + tour request form
es/                   Spanish version of all 7 pages above, same filenames
css/style.css         Styling (colors/fonts as CSS variables at the top)
js/main.js            Mobile nav, FAQ accordion, form handling — shared by every page
images/               Logo (used as both header logo and favicon)
```

Every page shares the same header/nav/footer markup (there's no templating system, so it's duplicated per file) — if you edit the nav, footer, or logo, make the same edit across all 14 HTML files (7 English + 7 Spanish). Each page's header includes a language-switcher link (`.lang-link`) to its counterpart in the other language.

**Spanish content note:** the `es/` pages were translated by Claude, not a native speaker. Per this project's own marketing-dashboard guidance ("machine-translated Spanish — get a native speaker to review"), have a fluent Spanish speaker proofread `es/*.html` before publishing.

## Brand

Colors and fonts live as CSS custom properties at the top of `css/style.css` (`:root`) — change them there to restyle the whole site at once. Currently: pastel green `#8FCB9B` / `#4F9D6E`, dusty blue `#6E9FC7` / `#3D6D96`, and deep navy `#1E3A5F`, on a cool-neutral background, with Baloo 2 for headings and Inter for body text. (Orange/coral is intentionally avoided — that's reserved for the sister Gloryber Spanish Academy site.)

Decorative background shapes (`.decor-shape`) are hand-drawn inline SVGs — an owl silhouette and a leaf sprig, echoing the real Gloryber mascot — with a slow CSS `floaty` animation. They respect `prefers-reduced-motion`.

Licensed and operated in accordance with the Virginia Department of Education Standards for Licensed Child Day Centers (8VAC20-780) — this is stated in every page's footer.
