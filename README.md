# Jihad Barbershop

> Single-page portfolio website for a premium barbershop — built as a Web Technology academic project.

**Live demo:** open `index.html` locally or deploy to any static host.

---

## Preview

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│   J I H A D          (gold particle canvas)              │
│   B A R B E R                                            │
│                                                          │
│   [ Book Now ]   [ Explore Styles ]                      │
│                                                          │
│    3 Barbers     9+ Cuts     7 Days                      │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## Features

| Section | What it does |
|---------|-------------|
| **Preloader** | Letter-by-letter logo reveal, gold progress bar, skipped on return visits |
| **Custom cursor** | Gold dot + lagging ring, grows on hover |
| **Hero** | Canvas particle background, split-text entrance, typing tagline, animated stat counters, mouse parallax |
| **Barbers** | 3D CSS flip cards — front shows name/role, back shows specialties + Book + Schedule |
| **Styles & Price** | 9 hairstyle cards with category filter tabs and a quick-view modal |
| **Booking** | 3-step wizard (Barber → Details → Confirm) submitting to Google Sheets |
| **Contact** | Split layout with floating-label form, live validation, submits to Google Sheets |
| **Auth** | Slide-in right-panel modal — register and login with localStorage |
| **Footer** | Social links, navigation, back-to-top button |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 — single `index.html` |
| Styling | CSS3 · Bootstrap 5.3 CDN |
| Scripting | Vanilla JavaScript · jQuery 3.5 CDN |
| Fonts | Google Fonts — Bebas Neue · Poppins |
| Icons | Font Awesome 6.3 |
| Backend | Google Apps Script → Google Sheets |
| Auth | Browser `localStorage` |
| Images | Unsplash CDN (free licence) |

---

## Design System

| Token | Value | Usage |
|-------|-------|-------|
| `--gold` | `#b8952a` | Primary accent — CTAs, active states, stat numbers |
| `--gold-light` | `#d4af50` | Hover state on gold elements |
| `--bg` | `#0c0c0c` | Page background |
| `--bg-1` | `#111111` | Section surface |
| `--bg-2` | `#181818` | Card / input background |
| `--bg-3` | `#202020` | Borders and dividers |
| `--ink` | `#f0ece4` | Primary text |
| `--ink-2` | `#a09a8e` | Secondary text |
| `--ink-3` | `#555048` | Muted / placeholder text |
| Font display | Bebas Neue | Headings, section labels |
| Font body | Poppins | All body copy |

Spacing follows a strict **8-point grid** (`--s1` = 8px → `--s10` = 128px).

---

## Services & Pricing

| Hairstyle | Price (RM) | Category |
|-----------|-----------|----------|
| Crew Cut | 15.00 | Classic |
| Curly | 20.00 | Modern |
| Curtain | 20.00 | Classic |
| Bowl | 25.00 | Classic |
| French Crop | 25.00 | Fade |
| High Fade | 25.00 | Fade |
| Low Fade | 25.00 | Fade |
| Afro | 30.00 | Modern |
| Mullet | 30.00 | Modern |

---

## Operating Hours

| Day | Hours |
|-----|-------|
| Monday | 5:30 PM – 11:30 PM |
| Tuesday | 2:00 PM – 11:30 PM |
| Wednesday | 2:30 PM – 11:30 PM |
| Thursday | 2:30 PM – 11:30 PM |
| Friday | 3:00 PM – 11:00 PM |
| Saturday | 2:30 PM – 10:00 PM |
| Sunday | 2:30 PM – 8:00 PM |

Prayer/rest break 7:00 – 8:00 PM daily.

---

## Our Barbers

| Name | Role | Specialties |
|------|------|-------------|
| Aliff | Senior Barber | Fade & Taper · Classic Cuts · Beard Trim |
| Ahmad | Head Barber | Modern Styles · Skin Fade · Creative Cuts |
| Abrar | Style Specialist | Curly & Afro · French Crop · Hair Design |

---

## Google Sheets Integration

Forms submit directly to Google Sheets via Google Apps Script — no server required.

| Form | Fields captured |
|------|----------------|
| Booking | Name · Date · Time · Barber |
| Contact | First Name · Last Name · Email · Message |
| Schedule viewer | Reads bookings from sheet, renders styled filterable table |

---

## Project Structure

```
JihadBarbershop/
├── index.html        # Single-page application (all sections)
├── images/           # Hairstyle photos (add locally — see below)
│   ├── afro.jpg
│   ├── bowl.jpg
│   ├── crew.jpg
│   ├── curly.jpg
│   ├── curtain.jpg
│   ├── frenchcrop.jpg
│   ├── highfade.jpg
│   ├── lowfade.jpg
│   └── mullet.jpg
└── README.md
```

> Images are loaded from Unsplash CDN by default. To use local photos instead, add them to an `images/` folder and update the `src` attributes in `index.html`.

---

## Getting Started

```bash
git clone https://github.com/hakimi-as/JihadBarbershop.git
cd JihadBarbershop

# Open in browser — no build step needed
start index.html
```

---

## Browser Support

| Browser | Support |
|---------|---------|
| Chrome 90+ | Full |
| Firefox 88+ | Full |
| Safari 14+ | Full |
| Edge 90+ | Full |
| Mobile (iOS / Android) | Responsive from 375px |

`prefers-reduced-motion` is respected — all animations are disabled for users who request it.

---

## Connect

| Platform | Link |
|----------|------|
| Facebook | [Jihad Barbershop Official](https://www.facebook.com/jihadbarbershopofficial) |
| Instagram | [@jihadbarbershop](https://www.instagram.com/jihadbarbershop/) |
| WhatsApp | [+60 11-2120 6379](http://wa.me/601121206379) |

---

© 2024 Jihad Barbershop. Web design by **Gransazer**.
