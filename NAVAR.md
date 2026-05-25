# Mahakal Project NAVAR

Ye file project ka single source of truth hai. Future me kisi bhi AI ko pehle ye file read karni chahiye, phir zarurat pade tabhi project files kholni chahiye. Jab bhi hero section ya main page me meaningful update ho, is file ke "Hero Update Log" aur relevant sections ko update karna hai.

## Project Summary

- Project type: Static HTML website.
- Main page: `index.html`.
- Theme base: Prachite - Temple Church And Mosque Website HTML Template.
- Current branding direction: Prachite / Mahakal religious and community service website.
- Main assets folder: `assets/`.
- No package manager files found. Site can be opened directly through `index.html`.

## Important Files

- `index.html`: Complete one-page homepage markup. Header, hero, services, about, campaigns, shop, gallery, events, testimonials, team, CTA, FAQ, donation, blog, and footer live here.
- `assets/css/main.css`: Main styling for layout, header, hero, sliders, sections, responsive states, preloader, and theme variations.
- `assets/css/bootstrap.min.css`: Bootstrap layout/components.
- `assets/css/all.min.css`: Font Awesome icons.
- `assets/css/swiper-bundle.min.css`: Swiper slider styles.
- `assets/css/magnific-popup.min.css`: Popup/gallery styles.
- `assets/css/animate.css`: WOW/animation styles.
- `assets/js/main.js`: Main behavior: search overlay, mobile menu, offcanvas sidebar, sticky header, background images from `data-img-src`, sliders, popups, counters, cursor, WOW animation, scroll-to-top, donation/progress helpers, and preloader.
- `assets/js/jquery-3.7.1.min.js`, `bootstrap.bundle.min.js`, `swiper-bundle.min.js`, `jquery.meanmenu.min.js`, `wow.min.js`, `jquery.magnific-popup.min.js`: Vendor scripts.
- `style.css`: Linked in `index.html`, but this file is currently missing in project root. Create it or remove the link if not needed.

## Folder Map

- `assets/images/logo/`: Logo files. Current visible logo is mostly `logo1.jpeg`.
- `assets/images/hero/`: Hero images. Current hero image is `hero-1.jpg`.
- `assets/images/avatar/`: Small avatar images used in hero membership/volunteer area.
- `assets/images/services/`: Service icons/images.
- `assets/images/campaigns/`, `event/`, `gallery/`, `blog/`, `team/`, `product/`, `donate/`, `footer/`: Section-specific assets.
- `assets/images/loader/`: Loader SVGs.
- `assets/webfonts/`: Font Awesome webfonts.

## Current Header / Nav

Header starts around `index.html` line 188. Main navigation is inside:

```html
<div class="main-menu">
  <nav id="mobile-menu"></nav>
</div>
```

Current nav items:

- Home -> `index.html`
- Hamare Baare Mein -> `about.html`
- Seva Prakalp -> `services.html`
- Abhiyan -> `campaigns.html`
- Karyakram -> `event.html`
- Gallery -> `image-image-gallery.html`
- Blog -> `blog.html`
- Sahyog Karein -> `blog.html` currently. This may need changing to `donate.html`.
- Sampark Karein -> `contact.html`

Header extras:

- Top bar phone: `+91 98765 43210`
- Top bar location: `Lucknow, Indira Nagar`
- Header call button: same phone number.
- Search icon opens `#search-box`.
- Sidebar icon opens Bootstrap offcanvas `#offcanvas-sidebar`.
- Donation button links to `donate.html`.
- Mobile menu is generated from `#mobile-menu` by `jquery.meanmenu.min.js` in `assets/js/main.js`.

## Current Hero Section

Hero starts around `index.html` line 366:

```html
<section class="hero-section-1"></section>
```

Current hero content:

- Sub-title: `Welcome To Prachite`
- H1: `Some Important Life Lessons From Gita`
- Paragraph: placeholder Lorem Ipsum text.
- Primary button: `Join Today` -> `contact.html`
- Secondary button: `Our Services` -> `services.html`
- Avatar block: 4 avatar images plus `40+`
- Avatar text: `16K+ Membership Join as a Volunteer`
- Main hero image: `assets/images/hero/hero-1.jpg`
- Hero slider class: `.swiper.hero-slider`
- Slider text: `We are a Hindu that believe in Ram`
- Slider link: `More Details` -> `services-details.html`
- Hero top shape: `assets/images/shape/shape-top.png`

Hero behavior:

- Slider is initialized in `assets/js/main.js` under "6. hero slider".
- Slider uses Swiper, loops, autoplay delay `5000`, next/prev controls, and `.dot` pagination if present.
- Hero layout and responsive CSS live mainly in `assets/css/main.css` around `.hero-section-1`.

## Main Homepage Sections

Order in `index.html`:

- Preloader
- Back-to-top button
- Custom mouse cursor
- Offcanvas sidebar
- Header/nav/search
- Hero
- Services
- About
- Counter
- Campaigns
- Product/shop
- Gallery
- Events
- Testimonials
- Team/scholars
- CTA/get in touch
- FAQ
- Donate
- Blog/community news
- Footer

## Styling Notes

- The template uses Bootstrap utility classes plus custom CSS.
- Common spacing classes: `pt-100`, `pb-100`, `md-pt-80`, `md-pb-80`, etc.
- Animation uses `wow` classes and `data-wow-delay`.
- Icons use Font Awesome classes like `fa-solid`, `fa-brands`.
- Many template texts are still placeholder English or mojibake Hindi text. Fix encoding/text carefully when editing.
- Current visible Hindi text in `index.html` appears mojibake in terminal output, likely due encoding mismatch. Before large Hindi edits, verify browser rendering.

## JavaScript Behavior

Important selectors in `assets/js/main.js`:

- Search: `.search-btn`, `.close`, `#search-box`.
- Mobile menu: `#mobile-menu` -> `.mobile-menu`.
- Offcanvas dropdowns: `#offcanvas-sidebar li.dropdown .dropdown-btn`.
- Sticky header: `.header .header-lower` gets `.sticky` after scroll `250`.
- Background images: elements with `data-img-src`.
- Sliders: `.hero-slider`, `.services-slider`, `.courses-slider`, `.testimonials-slider-one`, `.testimonials-slider-two`, `.team-slider`, etc.
- Gallery popup: `.photo-popup`.
- Video popup: `.video-popup`.
- Counter: `.counter-item` and `.counter-value`.
- Preloader: `.preloader` fades out after window load.

## Known Issues / To-Do

- `style.css` is linked but missing.
- Many links point to pages that are not present in this folder, e.g. `about.html`, `services.html`, `donate.html`, `contact.html`. Either create those pages or convert links to same-page anchors.
- Some Hindi text appears incorrectly encoded in source/terminal view. Confirm actual browser output before replacing all text.
- `Sahyog Karein` nav currently links to `blog.html`; likely should link to `donate.html`.
- Hero and several sections still use placeholder template copy.

## Editing Rules For Future AI

- Always read this `NAVAR.md` first.
- For hero changes, edit `index.html` hero section and then add a dated entry in "Hero Update Log".
- If image paths change, update both this file and the actual HTML/CSS.
- Keep changes scoped. Do not rewrite unrelated template sections unless asked.
- Preserve existing vendor files unless a library update is explicitly requested.
- Prefer adding custom overrides in `style.css` if it is created; otherwise edit `assets/css/main.css` carefully.
- If adding new HTML pages, keep header/footer/nav consistent with `index.html`.

## Hero Update Log

### 2026-05-23 - Initial NAVAR Created

- Documented current hero state from `index.html`.
- Current hero still uses template copy: `Welcome To Prachite`, `Some Important Life Lessons From Gita`, placeholder paragraph, `Join Today`, and `Our Services`.
- Current hero image: `assets/images/hero/hero-1.jpg`.
- Current hero slider copy: `We are a Hindu that believe in Ram`.

### 2026-05-23 - Hero and Logo Updated

- Updated all occurrences of `logo1.jpeg` to `logo2.png` in preloader, offcanvas, and header.
- Changed hero text to Hindi language, tailored for an Indian NGO context ("समाज सेवा ही सच्चा धर्म है").
- Updated CTA buttons and volunteer signup texts in the hero area to Hindi.
- Updated hero slider text to Indian NGO themes: "नर सेवा ही नारायण सेवा" and blood donation/education topics translated to Hindi.
- Replaced the hero image `assets/images/hero/hero-1.jpg` with a unifying Unsplash NGO charity image link.

### 2026-05-23 - Event Section Updated

- Translated the "Upcoming Events" section to Hindi for consistent branding.
- Updated event details to reflect NGO activities: Health Camp, Environment Awareness, and Education Drive.

### 2026-05-23 - Event Section Refinement

- Removed duplicate template text (English) from the event section.
- Replaced the dollar icon (`fa-dollar-sign`) with the Indian Rupee icon (`fa-indian-rupee-sign`).
- Fixed broken HTML structure in event CTA buttons.

### 2026-05-25 - Desktop Hero Section Layout Fixed

- Restructured the desktop hero section to use a balanced 50/50 split layout instead of the cramped 38/62 split.
- Added premium viewport-based fullscreen height `calc(100vh - 110px)` (min-height 750px, max-height 850px) on desktop to keep the section unified and prevent layout breaks.
- Set flex column vertical centering on `.hero-content` to keep text, buttons, and avatar vertically centered on desktop.
- Made the right `.hero-image` flow standard-relative, making it sit side-by-side with the content container in flexbox.
- Slightly polished padding, font sizes, and margins for headings, paragraphs, and avatar sections to prevent overflows.
- Retained the exact background color, images, text, and other assets as requested.
