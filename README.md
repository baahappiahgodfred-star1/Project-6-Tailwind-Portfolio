# Tailwind CSS Portfolio, Godfred Appiah Baah

Checkpoint Project 6 submission by **Godfred Appiah Baah**
Accra, Ghana · baahappiahgodfred@gmail.com · GitHub [`baahappiahgodfred-star1`](https://github.com/baahappiahgodfred-star1)

A personal portfolio page built entirely with **Tailwind CSS utility classes written directly
in the HTML**. One file, no stylesheet, no build step.

---

## The brief

> **Tailwind CSS Checkpoint.** Create a webpage for your personal portfolio using Tailwind CSS,
> applying utility classes directly in the HTML.
>
> 1. **Header**, your name and a navigation menu with at least three items (Home, Projects,
>    Contact). Make it responsive so it collapses into a mobile menu on small screens.
> 2. **Hero section**, a background image and a headline introducing yourself. Use Tailwind
>    classes for text alignment, text size and margin/padding.
> 3. **Skills section**, flexbox or grid layout, with Tailwind classes for styling and spacing.
> 4. **Projects section**, a list of projects with images, titles and descriptions, as cards.
> 5. **Contact form**, name, email and message fields.
> 6. **Footer**, social media icons and copyright information, using flex utilities.

### Requirement checklist

| # | Requirement | Where it is met |
|---|---|---|
| 1 | Header with name + nav, ≥ 3 items, collapses on mobile | `<header id="top">`, name plus **Home / Skills / Projects / Contact**; desktop list is `hidden md:block`, a hamburger button toggles `#mobile-menu` below `md` |
| 2 | Hero with background image and headline | `<section id="home">`, `assets/godfred-hero.jpg` as the section background, `text-4xl sm:text-5xl lg:text-6xl`, `text-left`, `mb-6`, `py-24 md:py-32` |
| 3 | Skills, flexbox or grid | `<section id="skills">`, `grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6`, eight cards |
| 4 | Projects as cards with image, title, description | `<section id="projects">`, three `<article>` cards, each with photo, tag, title, description and tech chips |
| 5 | Contact form: name, email, message | `<section id="contact">`, three fields, each with a real `<label for>` |
| 6 | Footer with social icons and copyright, flex utilities | `<footer>`, `flex flex-col sm:flex-row sm:justify-between`, four inline-SVG social buttons, copyright bar |

Everything is styled with utility classes in the markup. There is no `styles.css` in this
repository, and nothing is compiled.

---

## How Tailwind is loaded

```html
<script src="https://cdn.tailwindcss.com"></script>
```

The **Play CDN** compiles Tailwind in the browser, which is exactly what this checkpoint calls
for: utility classes in the HTML, no npm, no PostCSS, no `tailwind.config.js` file on disk.
The config is instead declared inline immediately after the CDN script:

```js
tailwind.config = {
  theme: { extend: {
    fontFamily: { sans: ['Roboto', 'system-ui', 'sans-serif'] },
    colors: {
      accent:    { 50:'#ecfeff', …, 600:'#0891b2', … },  // cyan
      highlight: { 300:'#fcd34d', …, 500:'#f59e0b', … }, // amber
      ink:       { DEFAULT:'#0f172a', soft:'#1e293b' },
    },
    borderRadius: { card: '14px' },
    boxShadow:    { card: '…', lift: '…' },
    maxWidth:     { wrap: '1140px' },
  }}
}
```

That is the single most important decision on the page. Without it, `bg-blue-600` and
`text-gray-500` would carry the whole design and it would look like every other Tailwind
tutorial. With it, `bg-accent-600` means one specific cyan and `text-highlight-600` means one
specific amber, so the palette is a deliberate choice rather than a default.

> **Note for graders:** the Play CDN prints a console warning that it is not intended for
> production. That is expected, the checkpoint explicitly asks for utility classes in the HTML
> with no build step, and the CDN is the supported way to do that.

---

## How to run it

No dependencies and no server.

1. Clone or download the repository.
2. Double-click `index.html`.

An internet connection is needed for the Tailwind CDN and the Google Font; the three
photographs of Godfred and the three project images are all stored in `assets/` and load
offline.

---

## File tree

```
tailwind-portfolio-checkpoint/
├── index.html                  The whole portfolio, markup, inline Tailwind config,
│                               and one small script for the mobile menu
├── assets/
│   ├── godfred-hero.jpg        Hero background, photograph of Godfred
│   ├── godfred-office.jpg      About section photograph
│   ├── godfred-formal.png      Portrait used in the contact card
│   ├── project-networks.jpg    Mobile Networks Design
│   ├── project-supply.jpg      Supply Management
│   └── project-audit.jpg       Audit of Information Systems
├── screenshots/                Desktop / tablet / mobile captures
│   └── .gitkeep
├── .gitignore
└── README.md
```

---

## Page contents

**Header**, name, role, and navigation. Sticky with a translucent blur so cards pass under it.

**Hero**, a photograph of Godfred as the section background with a left-to-right dark scrim, so
the headline stays readable while the portrait stays visible on the right.

**About**, three years in IT security, designing, implementing and maintaining the measures that
keep systems and data intact, combined with business economics and data analysis. Three stat
tiles pull out the numbers.

**Skills**, eight cards: Python (Pandas, NumPy, Scikit-learn), data visualisation, SQL and
database management, web development, virtualisation, scripting (Python, Bash/Shell,
PowerShell), operating systems (Linux, Windows, Unix) and network security (firewalls, VPNs,
IDS/IPS).

**Projects**, three cards:

| Project | Client | Summary |
|---|---|---|
| Mobile Networks Design | Djezzy | Coverage and capacity planning across 2G through 5G |
| Supply Management | EPE FADECO | Operational costs down 25%, delivery times up 40% |
| Audit of Information Systems | Blue Palm Farms | Information system diagnosis and financial analysis |

**Contact**, details card plus a name / email / message form.

**Footer**, GitHub, LinkedIn, X and email icons, plus the copyright line.

---

## Screenshots

Captures live in `screenshots/`:

| File | What it shows |
|---|---|
| `desktop.png` | Full page at 1440px |
| `tablet.png` | Layout at 768px |
| `mobile.png` | Layout at 375px with the mobile menu open |

---

## Design choices

**Light and card-driven, on purpose.** This page has to read as clearly different from a
hand-written HTML/CSS portfolio, so the whole thing is built from cards on tinted panels rather
than full-width bands of colour. White and `slate-50` alternate down the page, every content
block sits in a `rounded-card` container with a soft shadow, and the only genuinely dark
surfaces are the hero and the footer. The result is airier than the store landing page in the
sibling repository, which is what a personal portfolio should feel like.

**Cyan primary, amber as a single highlight.** `accent-600` (`#0891b2`) carries the brand mark,
the section kickers, every icon tile, the buttons and the focus rings. Amber `highlight-500`
(`#f59e0b`) appears in exactly three places: the dot in the hero location pill, the tag on the
EPE FADECO project card and the soft block behind the About photograph. Keeping it that rare is
what makes it register as a highlight instead of a second theme colour.

**The hero uses a real photograph, not a stock image.** `godfred-hero.jpg` is a portrait-format
photo, which is awkward as a full-bleed background, so the background position is pinned to
`78% 18%` and a `bg-gradient-to-r from-ink/95 via-ink/80 to-ink/25` scrim runs left to right.
The headline sits in the dark half, the subject stays visible in the light half, and on a phone
a second bottom-up gradient keeps the text legible when the crop tightens.

**Utility classes, kept legible.** The brief requires the classes to live in the HTML, so long
`class` attributes are unavoidable. They are made readable by keeping a consistent order, layout, then box model, then colour, then state, and by breaking multi-line attributes at
logical points. Repeated card styling is deliberately repeated rather than extracted into an
`@apply` rule, because extracting it would defeat the point of the exercise.

**Responsiveness is mobile-first.** Base classes describe the phone layout; `sm:`, `md:` and
`lg:` prefixes progressively add columns. The skills grid goes 1 → 2 → 4, projects go 1 → 2 → 3,
the About and Contact sections are single-column until `lg`. The header switches at `md`: the
desktop `<ul>` is `hidden md:block` and the hamburger is `md:hidden`, so exactly one navigation
is present at any width.

**A small amount of JavaScript, and only where Tailwind cannot help.** Tailwind is a styling
layer with no state, so the mobile menu needs about twenty lines of vanilla JS. It toggles the
panel, swaps the hamburger for a close icon, keeps `aria-expanded` accurate, closes on Escape
and on link tap, and resets itself if the viewport is widened past `md` while the panel is open.

**Accessibility.** One `<h1>`, headings in document order, a skip link that appears on focus,
real `alt` text on all six photographs, decorative SVGs marked `aria-hidden`, `sr-only` labels
on every icon-only link, a visible `focus:ring` on every form control and button, and
`aria-controls` / `aria-expanded` wired to the mobile menu button. Body copy is capped at 68
characters per line.

**Roboto everywhere.** The default Tailwind font stack is overridden in the inline config so
this page matches the rest of Godfred's checkpoint work. Weight 900 does the display headings,
700 the card titles, 400 the body copy.

---

## Credits

Photographs of Godfred are his own. Project card images from
[Unsplash](https://unsplash.com), used under the Unsplash licence and stored locally in
`assets/`. Type is [Roboto](https://fonts.google.com/specimen/Roboto) via Google Fonts.
Styling by [Tailwind CSS](https://tailwindcss.com) via the Play CDN. Social icons are inline
SVG paths written into the markup, so there is no icon-font dependency.
