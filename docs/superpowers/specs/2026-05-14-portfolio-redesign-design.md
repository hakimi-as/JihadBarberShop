# Jihad Barbershop — Portfolio Redesign Spec

**Date:** 2026-05-14  
**Status:** Approved  
**Author:** hakimi-as  

---

## Overview

Rebuild the existing 7-page Jihad Barbershop website into a single, cinematic, portfolio-ready `index.html`. The goal is maximum visual and technical impact — a site that wins portfolio reviews, impresses recruiters, and demonstrates a wide range of front-end skills in one URL.

**Design direction:** Dark Luxury Gold — deep blacks, animated gold accents, premium serif/sans-serif pairing.  
**Structure:** Single-page application feel — all sections in one scrollable `index.html`.  
**Animation level:** Maximum — preloader, parallax, 3D flips, step transitions, custom cursor, particles.  
**Auth:** Sliding fullscreen modal overlay (Login + Register tabs) — replaces separate login/register pages.  
**Backend:** Google Sheets via Google Apps Script — preserved for Booking and Contact forms.

---

## Architecture

### Deliverable
One file: `index.html` — fully self-contained with all CSS and JS inline. All 7 existing pages merged into one scroll experience. No build tools, no framework. Bootstrap 5 CDN + jQuery CDN retained. All local assets (images, SVGs) referenced by relative path.

### Section Map

| ID | Section | Anchor |
|----|---------|--------|
| 00 | Preloader | — |
| 01 | Sticky Navbar | `#home` |
| 02 | Hero | `#home` |
| 03 | Barbers | `#barbers` |
| 04 | Style & Price | `#styles` |
| 05 | Booking | `#booking` |
| 06 | Contact | `#contact` |
| 07 | Auth Modal | overlay |
| 08 | Footer | — |
| ✦ | Global effects | — |

---

## Section Specifications

### 00 — Cinematic Preloader

- Fullscreen black overlay appears before any content
- Gold "JIHAD BARBER" wordmark fades in letter-by-letter via CSS `@keyframes`
- Subtitle "Premium Grooming Studio" appears below with letter-spacing animation
- Animated progress bar (0→100%) driven by `setTimeout` increments
- On completion: overlay slides upward (`translateY(-100%)`) revealing hero behind
- Disabled on return visits via `sessionStorage` flag (so reviewers don't see it every reload)

**Technique:** CSS `@keyframes`, JS `setTimeout`, `sessionStorage`

---

### 01 — Sticky Glassmorphism Navbar

- Default state: fully transparent, positioned absolute over hero
- On scroll past 80px: transitions to `backdrop-filter: blur(20px)` + `background: rgba(10,10,10,0.8)` + 1px gold bottom border + box-shadow
- Logo: "JIHAD BARBER" wordmark in gold, links to `#home`
- Nav links: Home, Barbers, Style & Price, Booking, Contact Us — smooth-scroll anchors
- Active link: highlighted gold — updated via `IntersectionObserver` watching each section
- Profile icon (right): triggers auth modal slide-in
- Mobile: hamburger icon opens a fullscreen nav overlay
- Transition duration: 0.4s ease on all properties

**Technique:** `IntersectionObserver`, `scroll` event, `backdrop-filter`, CSS transitions

---

### 02 — Hero Section

- `100vh` fullscreen, dark background with subtle animated gold grid overlay (CSS `background-image` grid lines, slow pulse animation)
- **Badge:** "Est. 2024 · Kuala Lumpur" — rounded pill, gold border, fade-in after preloader
- **Title:** Two-line mixed treatment:
  - Line 1: "JIHAD" — solid white, bold 900, ~10vw
  - Line 2: "BARBER" — outline only (`-webkit-text-stroke`), gold stroke
  - Entrance: each word slides in from opposite sides (`translateX`) with 200ms stagger
- **Tagline:** Typing effect — "Premium Grooming · Expert Craft · Your Style" typed out character by character
- **CTA row:** Two buttons side by side:
  - Primary: gold gradient fill, "Book Appointment" → scrolls to `#booking`
  - Secondary: gold outline, "Explore Styles" → scrolls to `#styles`
  - Both: magnetic hover effect (slight follow on `mousemove`)
- **Stat counters:** Three stats (3 Barbers, 9+ Cuts, 7 Days) — numbers count up from 0 on scroll into view using `requestAnimationFrame`
- **Scroll indicator:** Animated vertical line + "SCROLL" label at bottom center
- **Mouse parallax:** Title and badge shift subtly (±15px) tracking mouse position — gives 3D depth

**Technique:** CSS `@keyframes`, JS typing loop, `requestAnimationFrame` counter, `mousemove` parallax

---

### 03 — Barbers Section

- Dark section (`#080808`) with centered section label "OUR TEAM" in gold, section title "Meet the Barbers"
- Three barber cards in a responsive row (stack to column on mobile)
- **Card front:** Profile photo area (dark gradient placeholder, initial letter avatar), barber name, role title
- **Card back (3D flip on hover):**
  - Specialties list (e.g. "Fade · Classic · Beard")
  - Star rating display
  - "Book This Barber" button → scrolls to `#booking` and pre-selects that barber in the form
- Flip: CSS `transform-style: preserve-3d`, `rotateY(180deg)` on hover, 0.6s cubic-bezier
- **Scroll reveal:** Cards slide up + fade in with 150ms stagger between each
- **Barbers:** Aliff (Senior Barber), Ahmad (Head Barber), Abrar (Style Specialist)

**Technique:** CSS 3D transforms, `IntersectionObserver` stagger

---

### 04 — Style & Price Section

- Dark section with section label "HAIRSTYLES" + title "Style & Price"
- **Filter tabs row:** All / Classic / Modern / Fade — gold underline indicator slides between active tab
  - Classic: Crew, Bowl, Curtain
  - Modern: Afro, Curly, Mullet
  - Fade: High Fade, Low Fade, French Crop
  - Filtering: cards animate out/in with `opacity` + `scale` transitions
- **Grid:** Responsive CSS grid, `auto-fit minmax(240px, 1fr)`
- **Each card:** Image area (using existing local images), hairstyle name, price, hover → gold border glow + image scale(0.95)
- **Quick-view modal:** Click any card → modal overlay appears with: large image, name, star rating, description, price, "Book This Style" CTA → scrolls to `#booking`
- **Scroll reveal:** Grid reveals row by row with stagger

**Hairstyles and prices:**
| Style | Price | Category |
|-------|-------|----------|
| Afro | RM30 | Modern |
| Bowl | RM25 | Classic |
| Crew | RM15 | Classic |
| Curly | RM20 | Modern |
| Curtain | RM20 | Classic |
| French Crop | RM25 | Fade |
| High Fade | RM25 | Fade |
| Low Fade | RM25 | Fade |
| Mullet | RM30 | Modern |

**Technique:** CSS grid, filter JS logic, modal DOM manipulation

---

### 05 — Booking Section (3-Step Wizard)

- Dark section with title "Book Your Visit" + subtitle
- **Progress bar:** Three labeled steps with gold fill advancing left-to-right
- **Step 1 — Choose Your Barber:** Three visual card buttons (photo + name). Clicking one highlights it gold and advances to step 2.
- **Step 2 — Your Details:** Name (text), Date (date picker), Time (time picker). Next button validates all fields before advancing.
- **Step 3 — Confirm:** Summary card showing chosen barber, date, time, name. "Confirm Booking" submit button.
- **Transitions:** Steps slide left/right with `translateX` + `opacity` transitions
- **Submission:** POST to Google Apps Script endpoint (existing URL preserved). Shows spinner during fetch. On success: animated gold checkmark SVG draws itself + "Booking Confirmed!" message. Form resets after 3s.
- **Error state:** Red inline message if fetch fails.
- **Pre-selection:** If user clicked "Book This Barber" or "Book This Style" from other sections, step 1 auto-selects the relevant barber.

**Google Apps Script URL:** `https://script.google.com/macros/s/AKfycbzcUeaTICDKVT6uCDIATNwvllS_EOMlk9TONZp_VYUWq-BIqoAuKB0e87PaPXWaw-ajSQ/exec`

**Technique:** Multi-step JS state machine, `fetch` POST, SVG stroke animation

---

### 06 — Contact Section

- Split two-column layout (stack on mobile):
  - **Left column:** "Contact Us" heading, description, shop address, operating hours list, social icon links (Facebook, Instagram, WhatsApp) with lift + gold glow on hover
  - **Right column:** Dark form panel (`#55342b` → replaced with `#0f0f0f` + gold border), floating label inputs (label rises on focus/filled), textarea, submit button
- **Floating labels:** Label positioned inside input, transforms to small label above on focus or when filled — CSS-only technique
- **Live validation:** Red border + error message on blur if invalid, green on valid
- **Submission:** POST to Google Apps Script (existing URL preserved). Success/error states match booking section style.

**Google Apps Script URL:** `https://script.google.com/macros/s/AKfycbwgdVwtwKflGqPaRcNMTj4TU7wjqiWbcwiuuaLkBxR6zEJLktn0vxNsVZh1T-Dm1IX4/exec`

**Technique:** CSS floating labels, fetch POST, live validation on `input`/`blur`

---

### 07 — Auth Modal (Slide-in Overlay)

- Triggered by profile icon click in navbar
- Fullscreen overlay slides in from the right (`translateX(100%)` → `translateX(0)`) over 0.4s
- Dark panel (`#0a0a0a`) with gold accent line on left edge
- **Tabs:** Login / Register — gold animated underline slides between tabs
- **Login form:** Username + Password fields, "LOGIN" submit button, "Not a member? Register →" link switches tab
- **Register form:** Username, Email, Password, Confirm Password, "SIGN UP" button, "Already a member? Login →" link
- **Auth logic:** Register saves `{username, password}` to `localStorage`. Login reads and validates. On success: closes modal, updates profile icon to show username initial in gold circle.
- **Close:** × button top-right + clicking outside overlay closes it
- **Form fields:** Gold border on focus, animated label

**Technique:** CSS `translateX` slide, localStorage, tab switching JS

---

### 08 — Footer

- Three-column layout: Brand + social icons | Nav links | Logo + copyright
- Animated dark gold gradient background (existing `@keyframes color` — retained and enhanced)
- Social icons: circular border, lift + gold fill on hover
- Nav links: hover color `#3ded97` (existing) → updated to gold `#c6a050` for consistency
- **Back-to-top button:** Fixed bottom-right, appears after scrolling 400px, gold chevron, smooth scroll to top on click
- Copyright: "© 2024 Jihad Barbershop Sdn Bhd. All rights reserved."
- Disclaimer text retained (privacy policy boilerplate)

---

### ✦ — Global Effects

**Custom Cursor (desktop only):**
- Small gold filled dot (8px) following mouse with no lag
- Larger gold ring (32px) following with ~100ms lag (CSS `transition` on transform)
- Cursor ring scales to 2× when hovering any link, button, or interactive element (`cursor-grow` class)
- Hidden on mobile/touch devices

**Gold Sparkle Particles:**
- `<canvas>` element fixed behind hero section only
- ~60 gold particles drifting upward slowly, fading in/out
- `requestAnimationFrame` loop, particles reset at top
- Paused when hero is scrolled out of view (performance)

**Smooth Scroll:**
- `scroll-behavior: smooth` on `html` + JS polyfill for Safari
- All anchor links use smooth scroll with 80px offset for sticky nav

**Section Entrance Animations:**
- Every section has `data-animate` attribute
- `IntersectionObserver` adds `.visible` class when 20% of section is in view
- `.visible` triggers: `opacity: 0→1`, `translateY(40px→0)`, duration 0.7s ease-out
- Stagger children with `nth-child` delays

**Responsive:**
- Fully responsive from 375px (iPhone SE) to 1440px+
- Navbar collapses to hamburger at 768px
- All grids reflow to single column on mobile
- Custom cursor disabled on touch devices
- Animations reduced on `prefers-reduced-motion: reduce`

---

## What's Removed / Changed

| Old | New |
|-----|-----|
| 7 separate HTML files | Single `index.html` |
| `loginpage.html` | Auth modal in navbar |
| `registerpage.html` | Auth modal in navbar |
| Tagembed social widget | Removed (external dependency, slow load) |
| jQuery UI draggable hours widget | Replaced with clean hours display in Contact |
| Green hover color `#3ded97` | Unified to gold `#c6a050` |
| `bg2.jpg` fixed background | Dark gradient + gold grid overlay |
| `<marquee>` element | Removed (deprecated HTML) |

---

## Constraints

- No build tools — pure HTML/CSS/JS
- Bootstrap 5 CDN and jQuery CDN retained
- All local asset paths preserved (`logo1.png`, `profile3.svg`, hairstyle images)
- Google Sheets backends preserved (both App Script URLs)
- Must work when opened as a local file (no server required for static content)
- localStorage auth is intentionally simple — portfolio context, not production

---

## Success Criteria

- Preloader animates cleanly and exits smoothly
- All 8 sections scroll into view with entrance animations
- Barber cards flip in 3D on hover
- Style filter tabs reflow the grid without layout jumps
- Booking wizard completes all 3 steps and submits to Google Sheets
- Contact form submits to Google Sheets with success/error feedback
- Auth modal slides in/out and login/register tabs switch cleanly
- Custom cursor tracks mouse on desktop
- Particles render on hero canvas without frame drops
- Site is fully responsive at 375px, 768px, 1024px, 1440px
- Passes basic accessibility: focusable elements, contrast ratios, keyboard nav on forms
