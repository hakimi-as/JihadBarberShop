# Jihad Barbershop — Official Website

> A cinematic, single-page barbershop website built as a portfolio showcase project. Dark luxury gold aesthetic, maximum animations, Google Sheets backend integration.

---

## Live Demo

> Hosted on [W3Spaces](https://homepagewebs.w3spaces.com/) · Open `index.html` locally for full experience

---

## Preview

```
┌─────────────────────────────────────────────────────────────┐
│  ██████████████████████████████████████████████████████████ │
│  █                                                        █ │
│  █           J I H A D                                    █ │
│  █          ▒▒▒▒▒▒▒▒▒▒                                    █ │
│  █           B A R B E R                                  █ │
│  █                                                        █ │
│  █    [ Book Appointment ]    [ Explore Styles ]          █ │
│  █                                                        █ │
│  █      3 Barbers    9+ Cuts    7 Days                    █ │
│  ██████████████████████████████████████████████████████████ │
└─────────────────────────────────────────────────────────────┘
```

---

## Features

### Cinematic Experience
- **Preloader** — letter-by-letter logo reveal with animated gold progress bar
- **Custom Cursor** — gold dot + trailing ring, scales on interactive elements
- **Parallax Hero** — mouse-tracked 3D depth on title, gold particle canvas background
- **Scroll Reveals** — every section animates in with `IntersectionObserver` stagger

### Pages → One Scroll Journey

| Section | Highlight |
|---------|-----------|
| Hero | Split text entrance · typing tagline · animated stat counters |
| Barbers | 3D CSS flip cards revealing specialties + direct booking CTA |
| Style & Price | Filter tabs · quick-view modal · gold hover glow on all 9 styles |
| Booking | 3-step wizard → Google Sheets · animated success checkmark |
| Contact | Split layout · floating label inputs · live validation → Google Sheets |
| Auth | Slide-in overlay modal · Login + Register tabs · localStorage |

### Technical Highlights
- Glassmorphism navbar that transforms on scroll (`backdrop-filter`)
- 3D card flip effect (`transform-style: preserve-3d`)
- Multi-step booking wizard with JS state machine
- Gold sparkle particle system via `<canvas>` + `requestAnimationFrame`
- Magnetic button hover effect
- Animated SVG checkmark on form success
- Fully responsive from 375px → 1440px+
- `prefers-reduced-motion` respected

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 (single `index.html`) |
| Styling | CSS3 · Bootstrap 5.3 CDN |
| Scripting | Vanilla JavaScript · jQuery 3.5 CDN |
| Fonts | Google Fonts — Poppins · Bebas Neue · Montserrat |
| Icons | Font Awesome 6.3 |
| Backend | Google Apps Script → Google Sheets |
| Auth | Browser `localStorage` |
| Hosting | W3Spaces |

---

## Project Structure

```
WebTechProject/
├── index.html              # Single-page application (all sections)
├── logo1.png               # Brand logo
├── profile3.svg            # Profile icon (navbar)
├── bg2.jpg                 # Background texture
│
├── images/                 # Hairstyle photos
│   ├── afro.jpg
│   ├── bowl.jpg
│   ├── crew.jpg
│   ├── curly.jpg
│   ├── curtain.jpg
│   ├── frenchcrop.jpg
│   ├── highfade.jpg
│   ├── lowfade.jpg
│   └── mullet.jpg
│
├── docs/
│   └── superpowers/
│       └── specs/
│           └── 2026-05-14-portfolio-redesign-design.md
│
└── README.md
```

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

> Prayer/Rest break: 7:00 – 8:00 PM daily ☪️

---

## Google Sheets Integration

Forms submit directly to Google Sheets via Google Apps Script — no server required.

- **Booking form** → captures Name, Date, Time, Barber
- **Contact form** → captures First Name, Last Name, Email, Message

Data is instantly available in the connected Google Sheet for the shop owner.

---

## Our Barbers

| Name | Role |
|------|------|
| Aliff | Senior Barber |
| Ahmad | Head Barber |
| Abrar | Style Specialist |

---

## Connect

| Platform | Link |
|----------|------|
| Facebook | [Jihad Barbershop Official](https://www.facebook.com/jihadbarbershopofficial) |
| Instagram | [@jihadbarbershop](https://www.instagram.com/jihadbarbershop/) |
| WhatsApp | [+60 11-2120 6379](http://wa.me/601121206379) |

---

## Design System

| Token | Value |
|-------|-------|
| Primary Gold | `#c6a050` |
| Gold Light | `#e8c870` |
| Background | `#0a0a0a` |
| Surface | `#111111` |
| Text Primary | `#ffffff` |
| Text Muted | `#666666` |
| Font Display | Bebas Neue |
| Font Body | Poppins |

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/hakimi-as/WebTechProject.git

# Open in browser (no server needed)
open index.html
```

Or simply open `index.html` in any modern browser.

---

## Browser Support

| Browser | Support |
|---------|---------|
| Chrome 90+ | ✅ Full |
| Firefox 88+ | ✅ Full |
| Safari 14+ | ✅ Full |
| Edge 90+ | ✅ Full |
| Mobile (iOS/Android) | ✅ Responsive |

---

## Roadmap

- [x] Multi-page site (v1)
- [ ] Single-page cinematic rebuild (v2 — in progress)
- [ ] Preloader + custom cursor
- [ ] 3D barber card flip
- [ ] Multi-step booking wizard
- [ ] Auth modal overlay
- [ ] Gold particle canvas hero

---

## License

© 2024 Jihad Barbershop Sdn Bhd. All rights reserved.  
Web design by **Gransazer**.

---

<div align="center">
  <sub>Built with HTML · CSS · JavaScript · Google Sheets</sub>
</div>
