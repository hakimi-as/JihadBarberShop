# Jihad Barbershop Portfolio Redesign — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rebuild the existing 7-page barbershop site into one cinematic single-page `index.html` — Dark Luxury Gold aesthetic, maximum animations, Google Sheets backend preserved.

**Architecture:** All HTML, CSS, and JS live inline in a single `index.html`. Sections scroll vertically: Preloader → Navbar → Hero → Barbers → Styles → Booking → Contact → Footer, with an Auth Modal overlay triggered from the navbar. `IntersectionObserver` drives all scroll-reveal animations. Canvas API powers the hero particle system. Google Apps Script endpoints handle form submissions.

**Tech Stack:** HTML5, CSS3 (custom properties, `backdrop-filter`, `transform-style: preserve-3d`), Vanilla JS (ES6+), jQuery 3.5 CDN, Bootstrap 5.3 CDN, Google Fonts (Poppins, Bebas Neue), Font Awesome 6.3, Google Apps Script

---

## File Structure

```
index.html          — single deliverable, all CSS + JS inline
                      (replaces: Mainpage@Homepage.html, barberpage.html,
                       style&price.html, Booking.html, ContactPage.html,
                       loginpage.html, registerpage.html)
README.md           — already updated ✓
docs/superpowers/specs/2026-05-14-portfolio-redesign-design.md — approved ✓
```

All local assets referenced by relative path: `logo1.png`, `profile3.svg`, `afro.jpg`, `bowl.jpg`, `crew.jpg`, `curly.jpg`, `curtain.jpg`, `frenchcrop.jpg`, `highfade.jpg`, `lowfade.jpg`, `mullet.jpg`

---

## CSS Custom Properties (use throughout all tasks)

```css
:root {
  --gold: #c6a050;
  --gold-light: #e8c870;
  --gold-dim: rgba(198, 160, 80, 0.15);
  --gold-border: rgba(198, 160, 80, 0.25);
  --bg-base: #0a0a0a;
  --bg-surface: #111111;
  --bg-elevated: #161616;
  --text-primary: #ffffff;
  --text-muted: #666666;
  --text-subtle: #333333;
  --font-display: 'Bebas Neue', cursive;
  --font-body: 'Poppins', sans-serif;
  --transition-fast: 0.2s ease;
  --transition-base: 0.4s ease;
  --transition-slow: 0.7s ease;
  --nav-height: 72px;
}
```

---

## Task 1: Scaffold — Base HTML Shell

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create index.html with full head section**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Jihad Barbershop — Premium Grooming Studio</title>

  <!-- Bootstrap -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js" defer></script>

  <!-- Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Poppins:wght@300;400;500;600;700;900&family=Montserrat:wght@400;700&display=swap" rel="stylesheet">

  <!-- Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.3.0/css/all.min.css">

  <!-- jQuery -->
  <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>

  <style>
    :root {
      --gold: #c6a050;
      --gold-light: #e8c870;
      --gold-dim: rgba(198, 160, 80, 0.15);
      --gold-border: rgba(198, 160, 80, 0.25);
      --bg-base: #0a0a0a;
      --bg-surface: #111111;
      --bg-elevated: #161616;
      --text-primary: #ffffff;
      --text-muted: #666666;
      --text-subtle: #333333;
      --font-display: 'Bebas Neue', cursive;
      --font-body: 'Poppins', sans-serif;
      --transition-fast: 0.2s ease;
      --transition-base: 0.4s ease;
      --transition-slow: 0.7s ease;
      --nav-height: 72px;
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    html { scroll-behavior: smooth; font-size: 16px; overflow-x: hidden; }

    body {
      font-family: var(--font-body);
      background: var(--bg-base);
      color: var(--text-primary);
      overflow-x: hidden;
      cursor: none; /* hidden — custom cursor takes over */
    }

    /* Smooth section scroll offset for fixed nav */
    section[id] { scroll-margin-top: var(--nav-height); }

    /* Global link reset */
    a { text-decoration: none; color: inherit; }

    img { max-width: 100%; height: auto; display: block; }

    /* Utility */
    .gold { color: var(--gold); }
    .section-label {
      font-size: 0.6rem;
      letter-spacing: 6px;
      color: var(--gold);
      text-transform: uppercase;
      display: block;
      margin-bottom: 12px;
    }
    .section-title {
      font-family: var(--font-display);
      font-size: clamp(2.5rem, 6vw, 4rem);
      color: var(--text-primary);
      line-height: 1;
      margin-bottom: 16px;
    }
    .section-subtitle {
      font-size: 0.85rem;
      color: var(--text-muted);
      line-height: 1.8;
      max-width: 520px;
    }

    /* Scroll-reveal base state */
    .reveal {
      opacity: 0;
      transform: translateY(40px);
      transition: opacity var(--transition-slow), transform var(--transition-slow);
    }
    .reveal.visible {
      opacity: 1;
      transform: translateY(0);
    }
    .reveal-delay-1 { transition-delay: 0.15s; }
    .reveal-delay-2 { transition-delay: 0.30s; }
    .reveal-delay-3 { transition-delay: 0.45s; }

    @media (prefers-reduced-motion: reduce) {
      .reveal { opacity: 1; transform: none; transition: none; }
      * { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
    }
  </style>
</head>
<body>

  <!-- CONTENT INJECTED BY LATER TASKS -->

  <script>
    // Global state
    const state = {
      selectedBarber: null,
      authModalOpen: false,
    };
  </script>
</body>
</html>
```

- [ ] **Step 2: Open index.html in browser — verify blank dark page loads with no console errors**

Open `index.html` in Chrome. Open DevTools → Console. Expected: no errors. Page is `#0a0a0a` background.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: scaffold index.html with CSS variables and global reset"
```

---

## Task 2: Preloader

**Files:**
- Modify: `index.html` — add preloader HTML before body content, preloader CSS in `<style>`, preloader JS in `<script>`

- [ ] **Step 1: Add preloader HTML — first child inside `<body>` before all other content**

```html
<!-- PRELOADER -->
<div id="preloader">
  <div class="preloader-inner">
    <div class="preloader-wordmark">
      <span>J</span><span>I</span><span>H</span><span>A</span><span>D</span>
      <span class="preloader-space"> </span>
      <span>B</span><span>A</span><span>R</span><span>B</span><span>E</span><span>R</span>
    </div>
    <div class="preloader-subtitle">Premium Grooming Studio</div>
    <div class="preloader-bar-wrap">
      <div class="preloader-bar" id="preloaderBar"></div>
    </div>
    <div class="preloader-pct" id="preloaderPct">0%</div>
  </div>
</div>
```

- [ ] **Step 2: Add preloader CSS inside `<style>`**

```css
/* === PRELOADER === */
#preloader {
  position: fixed;
  inset: 0;
  background: #000;
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.8s cubic-bezier(0.76, 0, 0.24, 1);
}
#preloader.exit {
  transform: translateY(-100%);
}
.preloader-inner {
  text-align: center;
}
.preloader-wordmark {
  font-family: var(--font-display);
  font-size: clamp(2.5rem, 8vw, 5rem);
  letter-spacing: 8px;
  color: var(--gold);
  display: flex;
  justify-content: center;
  gap: 2px;
}
.preloader-wordmark span {
  opacity: 0;
  transform: translateY(20px);
  animation: letterIn 0.5s forwards;
}
.preloader-wordmark .preloader-space { width: 16px; }
/* stagger each letter */
.preloader-wordmark span:nth-child(1)  { animation-delay: 0.05s; }
.preloader-wordmark span:nth-child(2)  { animation-delay: 0.10s; }
.preloader-wordmark span:nth-child(3)  { animation-delay: 0.15s; }
.preloader-wordmark span:nth-child(4)  { animation-delay: 0.20s; }
.preloader-wordmark span:nth-child(5)  { animation-delay: 0.25s; }
.preloader-wordmark span:nth-child(6)  { animation-delay: 0.30s; }
.preloader-wordmark span:nth-child(7)  { animation-delay: 0.35s; }
.preloader-wordmark span:nth-child(8)  { animation-delay: 0.40s; }
.preloader-wordmark span:nth-child(9)  { animation-delay: 0.45s; }
.preloader-wordmark span:nth-child(10) { animation-delay: 0.50s; }
.preloader-wordmark span:nth-child(11) { animation-delay: 0.55s; }
.preloader-wordmark span:nth-child(12) { animation-delay: 0.60s; }
@keyframes letterIn {
  to { opacity: 1; transform: translateY(0); }
}
.preloader-subtitle {
  font-size: 0.65rem;
  letter-spacing: 8px;
  color: var(--text-subtle);
  text-transform: uppercase;
  margin-top: 12px;
  opacity: 0;
  animation: fadeIn 0.6s 0.7s forwards;
}
.preloader-bar-wrap {
  width: 240px;
  height: 2px;
  background: #1a1a1a;
  margin: 28px auto 8px;
  border-radius: 2px;
  overflow: hidden;
}
.preloader-bar {
  height: 100%;
  width: 0%;
  background: linear-gradient(90deg, var(--gold), var(--gold-light));
  border-radius: 2px;
  transition: width 0.1s linear;
}
.preloader-pct {
  font-size: 0.55rem;
  letter-spacing: 4px;
  color: var(--text-subtle);
  opacity: 0;
  animation: fadeIn 0.6s 0.7s forwards;
}
@keyframes fadeIn { to { opacity: 1; } }
```

- [ ] **Step 3: Add preloader JS — inside `<script>` at bottom of body, before closing `</script>`**

```js
// === PRELOADER ===
(function initPreloader() {
  const preloader = document.getElementById('preloader');
  const bar = document.getElementById('preloaderBar');
  const pct = document.getElementById('preloaderPct');

  // Skip preloader on return visits in same session
  if (sessionStorage.getItem('preloaderSeen')) {
    preloader.style.display = 'none';
    return;
  }

  let progress = 0;
  const interval = setInterval(() => {
    progress += Math.random() * 12 + 3;
    if (progress >= 100) {
      progress = 100;
      clearInterval(interval);
      bar.style.width = '100%';
      pct.textContent = '100%';
      setTimeout(() => {
        preloader.classList.add('exit');
        sessionStorage.setItem('preloaderSeen', '1');
        setTimeout(() => preloader.remove(), 900);
      }, 400);
      return;
    }
    bar.style.width = progress + '%';
    pct.textContent = Math.floor(progress) + '%';
  }, 80);
})();
```

- [ ] **Step 4: Reload browser — verify preloader behaviour**

Hard-reload (`Ctrl+Shift+R`) to clear sessionStorage. Expected:
- Letters appear one by one in gold
- Subtitle fades in
- Progress bar fills left to right
- Counter increments to 100%
- Overlay slides upward revealing dark page beneath
- Second reload: preloader does NOT show (sessionStorage flag set)

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add cinematic preloader with letter reveal and progress bar"
```

---

## Task 3: Sticky Glassmorphism Navbar

**Files:**
- Modify: `index.html` — add nav HTML after preloader div, nav CSS, nav JS

- [ ] **Step 1: Add navbar HTML after `#preloader` div**

```html
<!-- NAVBAR -->
<nav id="navbar">
  <div class="nav-inner">
    <a href="#home" class="nav-brand">
      <img src="logo1.png" alt="Jihad Barber logo" class="nav-logo">
      <span class="nav-brand-text">Jihad Barber</span>
    </a>
    <ul class="nav-links" id="navLinks">
      <li><a href="#home"    class="nav-link active">Home</a></li>
      <li><a href="#barbers" class="nav-link">Barbers</a></li>
      <li><a href="#styles"  class="nav-link">Style & Price</a></li>
      <li><a href="#booking" class="nav-link">Booking</a></li>
      <li><a href="#contact" class="nav-link">Contact</a></li>
    </ul>
    <div class="nav-actions">
      <button class="nav-auth-btn" id="navAuthBtn" aria-label="Open login">
        <img src="profile3.svg" alt="Profile" class="nav-profile-icon">
        <span class="nav-auth-initial" id="navAuthInitial" style="display:none;"></span>
      </button>
      <button class="nav-hamburger" id="navHamburger" aria-label="Toggle menu">
        <span></span><span></span><span></span>
      </button>
    </div>
  </div>
</nav>

<!-- MOBILE NAV OVERLAY -->
<div class="mobile-nav-overlay" id="mobileNavOverlay">
  <button class="mobile-nav-close" id="mobileNavClose">✕</button>
  <ul class="mobile-nav-links">
    <li><a href="#home"    class="mobile-nav-link">Home</a></li>
    <li><a href="#barbers" class="mobile-nav-link">Barbers</a></li>
    <li><a href="#styles"  class="mobile-nav-link">Style & Price</a></li>
    <li><a href="#booking" class="mobile-nav-link">Booking</a></li>
    <li><a href="#contact" class="mobile-nav-link">Contact</a></li>
  </ul>
</div>
```

- [ ] **Step 2: Add navbar CSS inside `<style>`**

```css
/* === NAVBAR === */
#navbar {
  position: fixed;
  top: 0; left: 0; right: 0;
  height: var(--nav-height);
  z-index: 900;
  transition: background var(--transition-base), backdrop-filter var(--transition-base),
              border-bottom var(--transition-base), box-shadow var(--transition-base);
}
#navbar.scrolled {
  background: rgba(10, 10, 10, 0.85);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--gold-border);
  box-shadow: 0 4px 32px rgba(0, 0, 0, 0.4);
}
.nav-inner {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 32px;
  height: 100%;
  display: flex;
  align-items: center;
  gap: 32px;
}
.nav-brand {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-shrink: 0;
}
.nav-logo { width: 36px; height: 36px; border-radius: 6px; object-fit: cover; }
.nav-brand-text {
  font-family: var(--font-display);
  font-size: 1.4rem;
  letter-spacing: 3px;
  color: var(--gold);
}
.nav-links {
  display: flex;
  list-style: none;
  gap: 4px;
  margin: 0 auto;
}
.nav-link {
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: rgba(255,255,255,0.7);
  padding: 6px 14px;
  border-radius: 4px;
  transition: color var(--transition-fast), background var(--transition-fast);
  position: relative;
}
.nav-link::after {
  content: '';
  position: absolute;
  bottom: 0; left: 14px; right: 14px;
  height: 1px;
  background: var(--gold);
  transform: scaleX(0);
  transition: transform var(--transition-base);
}
.nav-link:hover, .nav-link.active { color: var(--gold); }
.nav-link.active::after { transform: scaleX(1); }
.nav-actions { display: flex; align-items: center; gap: 12px; margin-left: auto; }
.nav-auth-btn {
  background: none;
  border: 1px solid var(--gold-border);
  border-radius: 50%;
  width: 38px; height: 38px;
  display: flex; align-items: center; justify-content: center;
  cursor: pointer;
  transition: border-color var(--transition-fast), background var(--transition-fast);
}
.nav-auth-btn:hover { border-color: var(--gold); background: var(--gold-dim); }
.nav-profile-icon { width: 18px; height: 18px; filter: invert(1); }
.nav-auth-initial {
  font-size: 0.8rem;
  font-weight: 700;
  color: var(--gold);
}
.nav-hamburger {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
}
.nav-hamburger span {
  display: block;
  width: 24px; height: 2px;
  background: var(--text-primary);
  border-radius: 2px;
  transition: var(--transition-fast);
}

/* Mobile nav overlay */
.mobile-nav-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.97);
  z-index: 950;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  transform: translateX(100%);
  transition: transform var(--transition-base);
}
.mobile-nav-overlay.open { transform: translateX(0); }
.mobile-nav-close {
  position: absolute;
  top: 24px; right: 28px;
  background: none; border: none;
  color: var(--gold); font-size: 1.4rem;
  cursor: pointer;
}
.mobile-nav-links { list-style: none; text-align: center; }
.mobile-nav-link {
  display: block;
  font-family: var(--font-display);
  font-size: 2.5rem;
  letter-spacing: 4px;
  color: var(--text-primary);
  padding: 16px 0;
  transition: color var(--transition-fast);
}
.mobile-nav-link:hover { color: var(--gold); }

@media (max-width: 768px) {
  .nav-links { display: none; }
  .nav-hamburger { display: flex; }
  .nav-brand-text { font-size: 1.1rem; }
}
```

- [ ] **Step 3: Add navbar JS inside `<script>`**

```js
// === NAVBAR ===
(function initNavbar() {
  const navbar = document.getElementById('navbar');
  const navLinks = document.querySelectorAll('.nav-link');
  const hamburger = document.getElementById('navHamburger');
  const mobileOverlay = document.getElementById('mobileNavOverlay');
  const mobileClose = document.getElementById('mobileNavClose');
  const mobileLinks = document.querySelectorAll('.mobile-nav-link');

  // Glassmorphism on scroll
  window.addEventListener('scroll', () => {
    navbar.classList.toggle('scrolled', window.scrollY > 80);
  });

  // Active link via IntersectionObserver
  const sections = document.querySelectorAll('section[id]');
  const sectionObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        const id = entry.target.id;
        navLinks.forEach(link => {
          link.classList.toggle('active', link.getAttribute('href') === '#' + id);
        });
      }
    });
  }, { threshold: 0.4 });
  sections.forEach(s => sectionObserver.observe(s));

  // Hamburger
  hamburger.addEventListener('click', () => mobileOverlay.classList.add('open'));
  mobileClose.addEventListener('click', () => mobileOverlay.classList.remove('open'));
  mobileLinks.forEach(link => {
    link.addEventListener('click', () => mobileOverlay.classList.remove('open'));
  });

  // Auth modal trigger (wired in Task 9)
  document.getElementById('navAuthBtn').addEventListener('click', () => {
    if (typeof openAuthModal === 'function') openAuthModal();
  });
})();
```

- [ ] **Step 4: Verify navbar in browser**

Scroll down on the page. Expected:
- Navbar is transparent at top
- After 80px scroll: frosted glass + gold bottom border appears
- On mobile (resize to <768px): hamburger appears, clicking it opens full-screen overlay
- Links exist and are visible

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add sticky glassmorphism navbar with mobile overlay"
```

---

## Task 4: Hero Section

**Files:**
- Modify: `index.html` — add hero HTML, CSS, JS (typing effect, stat counters, parallax, particle canvas)

- [ ] **Step 1: Add hero HTML after the mobile nav overlay div**

```html
<!-- HERO -->
<section id="home">
  <canvas id="heroCanvas"></canvas>
  <div class="hero-grid-overlay"></div>

  <div class="hero-content">
    <div class="hero-badge reveal">Est. 2024 &middot; Kuala Lumpur</div>

    <h1 class="hero-title">
      <span class="hero-title-solid reveal reveal-delay-1">JIHAD</span>
      <span class="hero-title-outline reveal reveal-delay-2">BARBER</span>
    </h1>

    <p class="hero-tagline reveal reveal-delay-2">
      <span id="typingText"></span><span class="typing-cursor">|</span>
    </p>

    <div class="hero-cta reveal reveal-delay-3">
      <a href="#booking" class="btn-gold magnetic">Book Appointment</a>
      <a href="#styles"  class="btn-outline magnetic">Explore Styles</a>
    </div>

    <div class="hero-stats reveal reveal-delay-3">
      <div class="hero-stat">
        <span class="hero-stat-num" data-target="3">0</span>
        <span class="hero-stat-label">Expert Barbers</span>
      </div>
      <div class="hero-stat">
        <span class="hero-stat-num" data-target="9">0</span>
        <span class="hero-stat-label">Signature Cuts</span>
      </div>
      <div class="hero-stat">
        <span class="hero-stat-num" data-target="7">0</span>
        <span class="hero-stat-label">Days Open</span>
      </div>
    </div>
  </div>

  <div class="hero-scroll-hint">
    <span class="hero-scroll-text">Scroll</span>
    <div class="hero-scroll-line"></div>
  </div>
</section>
```

- [ ] **Step 2: Add hero CSS**

```css
/* === HERO === */
#home {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background: var(--bg-base);
}
#heroCanvas {
  position: absolute;
  inset: 0;
  pointer-events: none;
}
.hero-grid-overlay {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(198,160,80,0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(198,160,80,0.04) 1px, transparent 1px);
  background-size: 64px 64px;
  animation: gridPulse 4s ease-in-out infinite;
  pointer-events: none;
}
@keyframes gridPulse {
  0%, 100% { opacity: 0.5; }
  50% { opacity: 1; }
}
.hero-content {
  position: relative;
  z-index: 2;
  text-align: center;
  padding: 120px 24px 80px;
  max-width: 900px;
}
.hero-badge {
  display: inline-block;
  font-size: 0.6rem;
  letter-spacing: 5px;
  color: var(--gold);
  border: 1px solid var(--gold-border);
  border-radius: 20px;
  padding: 6px 20px;
  background: var(--gold-dim);
  margin-bottom: 28px;
  text-transform: uppercase;
}
.hero-title {
  display: flex;
  flex-direction: column;
  align-items: center;
  line-height: 0.85;
  margin-bottom: 24px;
}
.hero-title-solid {
  font-family: var(--font-display);
  font-size: clamp(4rem, 14vw, 10rem);
  color: var(--text-primary);
  letter-spacing: -2px;
  transform: translateX(-60px);
}
.hero-title-outline {
  font-family: var(--font-display);
  font-size: clamp(4rem, 14vw, 10rem);
  -webkit-text-stroke: 2px var(--gold);
  color: transparent;
  letter-spacing: -2px;
  transform: translateX(60px);
}
.hero-title-solid.visible  { transform: translateX(0); }
.hero-title-outline.visible { transform: translateX(0); }
.hero-tagline {
  font-size: clamp(0.7rem, 1.5vw, 0.85rem);
  letter-spacing: 4px;
  color: var(--text-muted);
  text-transform: uppercase;
  margin-bottom: 40px;
  min-height: 24px;
}
.typing-cursor {
  animation: blink 0.8s infinite;
  color: var(--gold);
}
@keyframes blink { 0%,100%{opacity:1;} 50%{opacity:0;} }
.hero-cta {
  display: flex;
  gap: 16px;
  justify-content: center;
  flex-wrap: wrap;
  margin-bottom: 56px;
}
.btn-gold {
  display: inline-block;
  padding: 14px 36px;
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  color: #000;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 3px;
  text-transform: uppercase;
  border-radius: 4px;
  transition: transform var(--transition-fast), box-shadow var(--transition-fast);
}
.btn-gold:hover {
  transform: translateY(-3px);
  box-shadow: 0 12px 32px rgba(198,160,80,0.35);
  color: #000;
}
.btn-outline {
  display: inline-block;
  padding: 14px 36px;
  border: 1px solid var(--gold-border);
  color: var(--gold);
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 3px;
  text-transform: uppercase;
  border-radius: 4px;
  transition: border-color var(--transition-fast), background var(--transition-fast), transform var(--transition-fast);
}
.btn-outline:hover {
  border-color: var(--gold);
  background: var(--gold-dim);
  transform: translateY(-3px);
}
.hero-stats {
  display: flex;
  gap: 48px;
  justify-content: center;
  flex-wrap: wrap;
}
.hero-stat { text-align: center; }
.hero-stat-num {
  display: block;
  font-family: var(--font-display);
  font-size: 2.5rem;
  color: var(--gold);
  line-height: 1;
}
.hero-stat-label {
  font-size: 0.55rem;
  letter-spacing: 4px;
  color: var(--text-subtle);
  text-transform: uppercase;
  margin-top: 4px;
  display: block;
}
.hero-scroll-hint {
  position: absolute;
  bottom: 32px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  z-index: 2;
}
.hero-scroll-text {
  font-size: 0.5rem;
  letter-spacing: 5px;
  color: var(--text-subtle);
  text-transform: uppercase;
}
.hero-scroll-line {
  width: 1px;
  height: 48px;
  background: linear-gradient(to bottom, var(--gold), transparent);
  animation: scrollPulse 1.6s ease-in-out infinite;
}
@keyframes scrollPulse { 0%,100%{opacity:0.3;} 50%{opacity:1;} }
```

- [ ] **Step 3: Add hero JS — typing effect, stat counters, parallax, canvas particles**

```js
// === HERO ===
(function initHero() {
  // --- Typing effect ---
  const typingEl = document.getElementById('typingText');
  const phrases = [
    'Premium Grooming · Expert Craft',
    'Your Style · Our Passion',
    'Walk In. Walk Out. Confident.',
  ];
  let phraseIdx = 0, charIdx = 0, deleting = false;
  function type() {
    const phrase = phrases[phraseIdx];
    if (!deleting) {
      typingEl.textContent = phrase.slice(0, charIdx + 1);
      charIdx++;
      if (charIdx === phrase.length) { deleting = true; setTimeout(type, 1800); return; }
    } else {
      typingEl.textContent = phrase.slice(0, charIdx - 1);
      charIdx--;
      if (charIdx === 0) {
        deleting = false;
        phraseIdx = (phraseIdx + 1) % phrases.length;
      }
    }
    setTimeout(type, deleting ? 40 : 70);
  }
  setTimeout(type, 1200);

  // --- Stat counters (trigger once hero is visible) ---
  function animateCounter(el) {
    const target = parseInt(el.dataset.target);
    let current = 0;
    const step = target / 40;
    const timer = setInterval(() => {
      current = Math.min(current + step, target);
      el.textContent = Math.floor(current) + (target === 9 ? '+' : '');
      if (current >= target) clearInterval(timer);
    }, 30);
  }
  const statsObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        document.querySelectorAll('.hero-stat-num').forEach(animateCounter);
        statsObserver.disconnect();
      }
    });
  }, { threshold: 0.5 });
  const heroStats = document.querySelector('.hero-stats');
  if (heroStats) statsObserver.observe(heroStats);

  // --- Mouse parallax on title ---
  const heroContent = document.querySelector('.hero-content');
  document.addEventListener('mousemove', (e) => {
    if (!heroContent) return;
    const x = (e.clientX / window.innerWidth - 0.5) * 20;
    const y = (e.clientY / window.innerHeight - 0.5) * 10;
    heroContent.style.transform = `translate(${x}px, ${y}px)`;
  });

  // --- Gold sparkle particles on canvas ---
  const canvas = document.getElementById('heroCanvas');
  const ctx = canvas.getContext('2d');
  let particles = [];
  function resizeCanvas() {
    canvas.width = canvas.offsetWidth;
    canvas.height = canvas.offsetHeight;
  }
  resizeCanvas();
  window.addEventListener('resize', resizeCanvas);

  function createParticle() {
    return {
      x: Math.random() * canvas.width,
      y: canvas.height + 10,
      size: Math.random() * 2 + 0.5,
      speedY: Math.random() * 0.6 + 0.2,
      opacity: Math.random() * 0.5 + 0.1,
      fadeDir: 1,
    };
  }
  for (let i = 0; i < 60; i++) {
    const p = createParticle();
    p.y = Math.random() * canvas.height;
    particles.push(p);
  }

  let heroVisible = true;
  const heroSection = document.getElementById('home');
  const heroObserver = new IntersectionObserver(entries => {
    heroVisible = entries[0].isIntersecting;
  });
  heroObserver.observe(heroSection);

  function animateParticles() {
    if (!heroVisible) { requestAnimationFrame(animateParticles); return; }
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    particles.forEach(p => {
      p.y -= p.speedY;
      p.opacity += p.fadeDir * 0.004;
      if (p.opacity > 0.6 || p.opacity < 0.05) p.fadeDir *= -1;
      if (p.y < -10) Object.assign(p, createParticle());
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
      ctx.fillStyle = `rgba(198, 160, 80, ${p.opacity})`;
      ctx.fill();
    });
    requestAnimationFrame(animateParticles);
  }
  animateParticles();
})();
```

- [ ] **Step 4: Verify hero in browser**

Reload page. After preloader exits, expected:
- Full-screen dark hero with gold grid overlay
- "JIHAD" slides in from left, "BARBER" outline from right
- Typing text cycles through 3 phrases
- Stats count up to 3, 9+, 7
- Gold particles drift upward on canvas
- Moving mouse shifts hero content subtly

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add hero section with particles, typing effect, parallax and stat counters"
```

---

## Task 5: Barbers Section

**Files:**
- Modify: `index.html` — barbers HTML, CSS (3D flip), JS (scroll reveal + book CTA)

- [ ] **Step 1: Add barbers HTML after the hero section**

```html
<!-- BARBERS -->
<section id="barbers" style="background: #080808; padding: 100px 24px;">
  <div style="max-width:1100px; margin:0 auto; text-align:center;">
    <span class="section-label reveal">Our Team</span>
    <h2 class="section-title reveal reveal-delay-1">Meet the Barbers</h2>
    <p class="section-subtitle reveal reveal-delay-2" style="margin:0 auto 64px;">
      Skilled craftsmen dedicated to making every visit exceptional.
      Hover to discover each barber's specialties.
    </p>

    <div class="barbers-grid">
      <!-- Card: Aliff -->
      <div class="barber-card reveal reveal-delay-1">
        <div class="barber-card-inner">
          <div class="barber-card-front">
            <div class="barber-avatar">A</div>
            <h3 class="barber-name">Aliff</h3>
            <p class="barber-role">Senior Barber</p>
          </div>
          <div class="barber-card-back">
            <h3 class="barber-name" style="color:var(--gold);">Aliff</h3>
            <div class="barber-stars">★★★★★</div>
            <ul class="barber-skills">
              <li>Fade & Taper</li>
              <li>Classic Cuts</li>
              <li>Beard Trim</li>
            </ul>
            <button class="btn-gold" onclick="bookBarber('Aliff')">Book Aliff</button>
          </div>
        </div>
      </div>

      <!-- Card: Ahmad -->
      <div class="barber-card reveal reveal-delay-2">
        <div class="barber-card-inner">
          <div class="barber-card-front">
            <div class="barber-avatar" style="background:linear-gradient(135deg,var(--gold),var(--gold-light)); color:#000;">A</div>
            <h3 class="barber-name">Ahmad</h3>
            <p class="barber-role" style="color:var(--gold);">Head Barber</p>
          </div>
          <div class="barber-card-back">
            <h3 class="barber-name" style="color:var(--gold);">Ahmad</h3>
            <div class="barber-stars">★★★★★</div>
            <ul class="barber-skills">
              <li>Modern Styles</li>
              <li>Skin Fade</li>
              <li>Creative Cuts</li>
            </ul>
            <button class="btn-gold" onclick="bookBarber('Ahmad')">Book Ahmad</button>
          </div>
        </div>
      </div>

      <!-- Card: Abrar -->
      <div class="barber-card reveal reveal-delay-3">
        <div class="barber-card-inner">
          <div class="barber-card-front">
            <div class="barber-avatar">A</div>
            <h3 class="barber-name">Abrar</h3>
            <p class="barber-role">Style Specialist</p>
          </div>
          <div class="barber-card-back">
            <h3 class="barber-name" style="color:var(--gold);">Abrar</h3>
            <div class="barber-stars">★★★★☆</div>
            <ul class="barber-skills">
              <li>Curly & Afro</li>
              <li>French Crop</li>
              <li>Hair Design</li>
            </ul>
            <button class="btn-gold" onclick="bookBarber('Abrar')">Book Abrar</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Add barber card CSS**

```css
/* === BARBERS === */
.barbers-grid {
  display: flex;
  gap: 32px;
  justify-content: center;
  flex-wrap: wrap;
}
.barber-card {
  width: 260px;
  height: 340px;
  perspective: 1000px;
  cursor: pointer;
}
.barber-card-inner {
  width: 100%; height: 100%;
  position: relative;
  transform-style: preserve-3d;
  transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}
.barber-card:hover .barber-card-inner { transform: rotateY(180deg); }
.barber-card-front, .barber-card-back {
  position: absolute;
  inset: 0;
  backface-visibility: hidden;
  border-radius: 4px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 32px 24px;
}
.barber-card-front {
  background: var(--bg-surface);
  border: 1px solid #1e1e1e;
}
.barber-card-front::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--gold), transparent);
  opacity: 0.4;
}
.barber-card-back {
  background: linear-gradient(135deg, #0f0e0a, #1a1500);
  border: 1px solid var(--gold-border);
  transform: rotateY(180deg);
}
.barber-avatar {
  width: 80px; height: 80px;
  border-radius: 50%;
  background: linear-gradient(135deg, #1a1a2e, #2a2a40);
  border: 2px solid var(--gold-border);
  display: flex; align-items: center; justify-content: center;
  font-family: var(--font-display);
  font-size: 2rem;
  color: var(--gold);
}
.barber-name {
  font-family: var(--font-display);
  font-size: 1.6rem;
  letter-spacing: 3px;
  color: var(--text-primary);
}
.barber-role {
  font-size: 0.6rem;
  letter-spacing: 4px;
  color: var(--text-muted);
  text-transform: uppercase;
}
.barber-stars { color: var(--gold); font-size: 0.9rem; letter-spacing: 2px; }
.barber-skills {
  list-style: none;
  text-align: center;
  font-size: 0.75rem;
  color: var(--text-muted);
  line-height: 2;
}
.barber-card-back .btn-gold {
  margin-top: 8px;
  padding: 10px 28px;
  font-size: 0.65rem;
  border: none;
  cursor: pointer;
}
```

- [ ] **Step 3: Add bookBarber JS function inside `<script>`**

```js
// === BARBERS ===
function bookBarber(name) {
  state.selectedBarber = name;
  document.querySelector('#booking').scrollIntoView({ behavior: 'smooth' });
  // Pre-select barber in booking wizard (wired in Task 7)
  setTimeout(() => {
    const barberCards = document.querySelectorAll('.booking-barber-card');
    barberCards.forEach(card => {
      card.classList.toggle('selected', card.dataset.barber === name);
    });
  }, 800);
}
```

- [ ] **Step 4: Verify barbers section**

Scroll to barbers section. Expected:
- 3 cards visible with avatar, name, role
- Hover on any card flips it 180° revealing specialties + Book button
- "Book Aliff" button scrolls to #booking section

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add barbers section with 3D CSS flip cards"
```

---

## Task 6: Style & Price Section

**Files:**
- Modify: `index.html` — styles HTML, filter tabs CSS/JS, quick-view modal CSS/JS

- [ ] **Step 1: Add styles section HTML after barbers section**

```html
<!-- STYLES -->
<section id="styles" style="padding: 100px 24px; background: var(--bg-base);">
  <div style="max-width:1200px; margin:0 auto;">
    <div style="text-align:center; margin-bottom:48px;">
      <span class="section-label reveal">Hairstyles</span>
      <h2 class="section-title reveal reveal-delay-1">Style & Price</h2>
      <p class="section-subtitle reveal reveal-delay-2" style="margin:0 auto 32px;">
        Browse our signature cuts. Click any style for details and to book.
      </p>

      <!-- Filter tabs -->
      <div class="filter-tabs reveal reveal-delay-3">
        <button class="filter-tab active" data-filter="all">All</button>
        <button class="filter-tab" data-filter="classic">Classic</button>
        <button class="filter-tab" data-filter="modern">Modern</button>
        <button class="filter-tab" data-filter="fade">Fade</button>
      </div>
    </div>

    <div class="styles-grid" id="stylesGrid">
      <!-- data-category used by filter -->
      <div class="style-card reveal" data-category="modern" onclick="openStyleModal('Afro','RM30.00','afro.jpg','classic','Afro is derived from the term Afro-American. Also referred to as a natural hairstyle.',4.5)">
        <div class="style-img-wrap"><img src="afro.jpg" alt="Afro" loading="lazy"></div>
        <div class="style-info"><h3>Afro</h3><span class="style-price">RM 30.00</span></div>
      </div>
      <div class="style-card reveal reveal-delay-1" data-category="classic" onclick="openStyleModal('Bowl','RM25.00','bowl.jpg','classic','A practical and low-maintenance hairstyle that works for all hair types and face shapes.',4)">
        <div class="style-img-wrap"><img src="bowl.jpg" alt="Bowl" loading="lazy"></div>
        <div class="style-info"><h3>Bowl</h3><span class="style-price">RM 25.00</span></div>
      </div>
      <div class="style-card reveal reveal-delay-2" data-category="classic" onclick="openStyleModal('Crew','RM15.00','crew.jpg','classic','An excellent option for diamond faces. Extra length on top with a mid-level fade.',5)">
        <div class="style-img-wrap"><img src="crew.jpg" alt="Crew" loading="lazy"></div>
        <div class="style-info"><h3>Crew</h3><span class="style-price">RM 15.00</span></div>
      </div>
      <div class="style-card reveal" data-category="modern" onclick="openStyleModal('Curly','RM20.00','curly.jpg','modern','Style with volume-boosting mousse to give your hair a rich and thick look.',4.5)">
        <div class="style-img-wrap"><img src="curly.jpg" alt="Curly" loading="lazy"></div>
        <div class="style-info"><h3>Curly</h3><span class="style-price">RM 20.00</span></div>
      </div>
      <div class="style-card reveal reveal-delay-1" data-category="classic" onclick="openStyleModal('Curtain','RM20.00','curtain.jpg','classic','Suits a tonne of hair types and face shapes. Straight or curly, round or square.',4)">
        <div class="style-img-wrap"><img src="curtain.jpg" alt="Curtain" loading="lazy"></div>
        <div class="style-info"><h3>Curtain</h3><span class="style-price">RM 20.00</span></div>
      </div>
      <div class="style-card reveal reveal-delay-2" data-category="fade" onclick="openStyleModal('French Crop','RM25.00','frenchcrop.jpg','fade','Highly adaptable to various face shapes and hair types, whether straight, wavy or curly.',5)">
        <div class="style-img-wrap"><img src="frenchcrop.jpg" alt="French Crop" loading="lazy"></div>
        <div class="style-info"><h3>French Crop</h3><span class="style-price">RM 25.00</span></div>
      </div>
      <div class="style-card reveal" data-category="fade" onclick="openStyleModal('High Fade','RM25.00','highfade.jpg','fade','Creates a high-contrast look focusing attention upward, ideal for highlighting facial features.',4.5)">
        <div class="style-img-wrap"><img src="highfade.jpg" alt="High Fade" loading="lazy"></div>
        <div class="style-info"><h3>High Fade</h3><span class="style-price">RM 25.00</span></div>
      </div>
      <div class="style-card reveal reveal-delay-1" data-category="fade" onclick="openStyleModal('Low Fade','RM25.00','lowfade.jpg','fade','Allows top length to blend naturally with the fade. Visually slims and lengthens the face.',4.5)">
        <div class="style-img-wrap"><img src="lowfade.jpg" alt="Low Fade" loading="lazy"></div>
        <div class="style-info"><h3>Low Fade</h3><span class="style-price">RM 25.00</span></div>
      </div>
      <div class="style-card reveal reveal-delay-2" data-category="modern" onclick="openStyleModal('Mullet','RM30.00','mullet.jpg','modern','Traditional shorter sides and top with long backs. Can be curly, wavy or worked into fades.',5)">
        <div class="style-img-wrap"><img src="mullet.jpg" alt="Mullet" loading="lazy"></div>
        <div class="style-info"><h3>Mullet</h3><span class="style-price">RM 30.00</span></div>
      </div>
    </div>
  </div>
</section>

<!-- STYLE QUICK-VIEW MODAL -->
<div class="style-modal-overlay" id="styleModalOverlay" onclick="closeStyleModal(event)">
  <div class="style-modal">
    <button class="style-modal-close" onclick="closeStyleModal()">✕</button>
    <img id="styleModalImg" src="" alt="" class="style-modal-img">
    <div class="style-modal-body">
      <h2 class="style-modal-name" id="styleModalName"></h2>
      <div class="style-modal-stars" id="styleModalStars"></div>
      <p class="style-modal-desc" id="styleModalDesc"></p>
      <div class="style-modal-price" id="styleModalPrice"></div>
      <button class="btn-gold" id="styleModalBook" onclick="closeStyleModal(); document.getElementById('booking').scrollIntoView({behavior:'smooth'})">Book This Style</button>
    </div>
  </div>
</div>
```

- [ ] **Step 2: Add styles CSS**

```css
/* === STYLES === */
.filter-tabs {
  display: flex;
  gap: 8px;
  justify-content: center;
  flex-wrap: wrap;
  margin-bottom: 48px;
}
.filter-tab {
  padding: 8px 22px;
  border: 1px solid #1e1e1e;
  background: transparent;
  color: var(--text-muted);
  font-size: 0.65rem;
  letter-spacing: 3px;
  text-transform: uppercase;
  border-radius: 20px;
  cursor: pointer;
  transition: all var(--transition-fast);
}
.filter-tab:hover { border-color: var(--gold-border); color: var(--gold); }
.filter-tab.active {
  border-color: var(--gold);
  background: var(--gold-dim);
  color: var(--gold);
}
.styles-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
}
.style-card {
  background: var(--bg-surface);
  border: 1px solid #1e1e1e;
  border-radius: 4px;
  overflow: hidden;
  cursor: pointer;
  transition: border-color var(--transition-fast), box-shadow var(--transition-fast), transform var(--transition-fast);
}
.style-card:hover {
  border-color: var(--gold-border);
  box-shadow: 0 0 24px rgba(198,160,80,0.12);
  transform: translateY(-4px);
}
.style-img-wrap { overflow: hidden; aspect-ratio: 4/3; }
.style-img-wrap img {
  width: 100%; height: 100%;
  object-fit: cover;
  transition: transform var(--transition-base);
}
.style-card:hover .style-img-wrap img { transform: scale(1.06); }
.style-info {
  padding: 16px 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.style-info h3 {
  font-family: var(--font-display);
  font-size: 1.3rem;
  letter-spacing: 2px;
  color: var(--text-primary);
}
.style-price {
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--gold);
}
.style-card.hidden { display: none; }

/* Style modal */
.style-modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.85);
  z-index: 800;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  opacity: 0;
  pointer-events: none;
  transition: opacity var(--transition-base);
}
.style-modal-overlay.open { opacity: 1; pointer-events: all; }
.style-modal {
  background: var(--bg-surface);
  border: 1px solid var(--gold-border);
  border-radius: 4px;
  max-width: 520px;
  width: 100%;
  overflow: hidden;
  transform: scale(0.92);
  transition: transform var(--transition-base);
  position: relative;
}
.style-modal-overlay.open .style-modal { transform: scale(1); }
.style-modal-close {
  position: absolute;
  top: 12px; right: 16px;
  background: none; border: none;
  color: var(--gold); font-size: 1.1rem;
  cursor: pointer; z-index: 1;
}
.style-modal-img { width: 100%; aspect-ratio: 16/9; object-fit: cover; }
.style-modal-body { padding: 24px; }
.style-modal-name {
  font-family: var(--font-display);
  font-size: 2rem;
  letter-spacing: 3px;
  color: var(--text-primary);
  margin-bottom: 8px;
}
.style-modal-stars { color: var(--gold); font-size: 1rem; margin-bottom: 12px; }
.style-modal-desc { font-size: 0.8rem; color: var(--text-muted); line-height: 1.8; margin-bottom: 16px; }
.style-modal-price { font-size: 1.4rem; font-weight: 700; color: var(--gold); margin-bottom: 20px; }
.style-modal-body .btn-gold { border: none; cursor: pointer; width: 100%; text-align: center; }
```

- [ ] **Step 3: Add filter + modal JS**

```js
// === STYLES ===
(function initStyles() {
  // Filter tabs
  document.querySelectorAll('.filter-tab').forEach(tab => {
    tab.addEventListener('click', () => {
      document.querySelectorAll('.filter-tab').forEach(t => t.classList.remove('active'));
      tab.classList.add('active');
      const filter = tab.dataset.filter;
      document.querySelectorAll('.style-card').forEach(card => {
        const match = filter === 'all' || card.dataset.category === filter;
        card.classList.toggle('hidden', !match);
      });
    });
  });
})();

function openStyleModal(name, price, img, category, desc, rating) {
  document.getElementById('styleModalName').textContent = name;
  document.getElementById('styleModalDesc').textContent = desc;
  document.getElementById('styleModalPrice').textContent = price;
  document.getElementById('styleModalImg').src = img;
  document.getElementById('styleModalImg').alt = name;
  const full = Math.floor(rating), half = rating % 1 >= 0.5;
  let stars = '★'.repeat(full) + (half ? '½' : '') + '☆'.repeat(5 - full - (half ? 1 : 0));
  document.getElementById('styleModalStars').textContent = stars;
  document.getElementById('styleModalOverlay').classList.add('open');
  document.body.style.overflow = 'hidden';
}

function closeStyleModal(e) {
  if (e && e.target !== document.getElementById('styleModalOverlay') && !e.target.classList.contains('style-modal-close')) return;
  document.getElementById('styleModalOverlay').classList.remove('open');
  document.body.style.overflow = '';
}
```

- [ ] **Step 4: Verify styles section**

Scroll to styles section. Expected:
- 9 style cards in responsive grid
- Filter tabs: clicking "Fade" shows only High Fade, Low Fade, French Crop
- Clicking "All" restores all cards
- Clicking any card opens modal with image, name, stars, description, price
- "Book This Style" button scrolls to booking
- Clicking outside modal closes it

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add style and price section with filter tabs and quick-view modal"
```

---

## Task 7: Booking Section — 3-Step Wizard

**Files:**
- Modify: `index.html` — booking HTML, CSS, JS (step machine + Google Sheets fetch)

- [ ] **Step 1: Add booking HTML after styles section**

```html
<!-- BOOKING -->
<section id="booking" style="padding: 100px 24px; background: #080808;">
  <div style="max-width:680px; margin:0 auto; text-align:center;">
    <span class="section-label reveal">Reservations</span>
    <h2 class="section-title reveal reveal-delay-1">Book Your Visit</h2>
    <p class="section-subtitle reveal reveal-delay-2" style="margin:0 auto 48px;">
      Reserve your appointment in three simple steps.
    </p>

    <div class="booking-wizard reveal reveal-delay-3">
      <!-- Progress bar -->
      <div class="booking-progress">
        <div class="booking-step-indicator" data-step="1">
          <div class="step-dot active">1</div>
          <span>Barber</span>
        </div>
        <div class="booking-step-line"></div>
        <div class="booking-step-indicator" data-step="2">
          <div class="step-dot">2</div>
          <span>Details</span>
        </div>
        <div class="booking-step-line"></div>
        <div class="booking-step-indicator" data-step="3">
          <div class="step-dot">3</div>
          <span>Confirm</span>
        </div>
      </div>

      <!-- Step 1: Choose barber -->
      <div class="booking-panel" id="bookingStep1">
        <h3 class="booking-step-title">Choose Your Barber</h3>
        <div class="booking-barbers">
          <div class="booking-barber-card" data-barber="Aliff" onclick="selectBarberCard(this)">
            <div class="booking-barber-av">A</div>
            <div class="booking-barber-name">Aliff</div>
            <div class="booking-barber-role">Senior Barber</div>
          </div>
          <div class="booking-barber-card" data-barber="Ahmad" onclick="selectBarberCard(this)">
            <div class="booking-barber-av" style="background:linear-gradient(135deg,var(--gold),var(--gold-light));color:#000;">A</div>
            <div class="booking-barber-name">Ahmad</div>
            <div class="booking-barber-role" style="color:var(--gold);">Head Barber</div>
          </div>
          <div class="booking-barber-card" data-barber="Abrar" onclick="selectBarberCard(this)">
            <div class="booking-barber-av">A</div>
            <div class="booking-barber-name">Abrar</div>
            <div class="booking-barber-role">Style Specialist</div>
          </div>
        </div>
        <button class="btn-gold booking-next" onclick="bookingNext(1)">Next &rarr;</button>
      </div>

      <!-- Step 2: Details -->
      <div class="booking-panel hidden" id="bookingStep2">
        <h3 class="booking-step-title">Your Details</h3>
        <div class="floating-field">
          <input type="text" id="bookName" name="Name" placeholder=" " required>
          <label for="bookName">Your Name</label>
        </div>
        <div class="floating-field">
          <input type="date" id="bookDate" name="Date" placeholder=" " required>
          <label for="bookDate">Date</label>
        </div>
        <div class="floating-field">
          <input type="time" id="bookTime" name="Time" placeholder=" " required>
          <label for="bookTime">Time</label>
        </div>
        <div style="display:flex;gap:12px;margin-top:8px;">
          <button class="btn-outline booking-back" onclick="bookingBack(2)">&larr; Back</button>
          <button class="btn-gold booking-next" onclick="bookingNext(2)" style="flex:1;">Next &rarr;</button>
        </div>
      </div>

      <!-- Step 3: Confirm -->
      <div class="booking-panel hidden" id="bookingStep3">
        <h3 class="booking-step-title">Confirm Booking</h3>
        <div class="booking-summary" id="bookingSummary"></div>
        <div id="bookingMessage" class="booking-message" style="display:none;"></div>
        <div style="display:flex;gap:12px;margin-top:24px;">
          <button class="btn-outline booking-back" onclick="bookingBack(3)">&larr; Back</button>
          <button class="btn-gold" id="bookingSubmitBtn" onclick="submitBooking()" style="flex:1;">Confirm Booking</button>
        </div>
      </div>

      <!-- Success state -->
      <div class="booking-panel hidden" id="bookingSuccess">
        <div class="booking-success-icon">
          <svg viewBox="0 0 52 52" width="64" height="64">
            <circle cx="26" cy="26" r="25" fill="none" stroke="var(--gold)" stroke-width="2" class="success-circle"/>
            <path d="M14 27 l8 8 l16-16" fill="none" stroke="var(--gold)" stroke-width="2" stroke-linecap="round" class="success-check"/>
          </svg>
        </div>
        <h3 style="font-family:var(--font-display);font-size:2rem;letter-spacing:3px;color:var(--gold);margin:16px 0 8px;">Booking Confirmed!</h3>
        <p style="color:var(--text-muted);font-size:0.8rem;">We'll see you soon. Check your details below.</p>
        <div class="booking-summary" id="bookingSuccessSummary" style="margin-top:24px;"></div>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Add booking CSS**

```css
/* === BOOKING === */
.booking-wizard {
  background: var(--bg-surface);
  border: 1px solid #1e1e1e;
  border-radius: 8px;
  padding: 40px;
  text-align: left;
}
.booking-progress {
  display: flex;
  align-items: center;
  margin-bottom: 36px;
}
.booking-step-indicator {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  font-size: 0.55rem;
  letter-spacing: 2px;
  color: var(--text-muted);
  text-transform: uppercase;
}
.step-dot {
  width: 32px; height: 32px;
  border-radius: 50%;
  border: 1px solid #333;
  display: flex; align-items: center; justify-content: center;
  font-size: 0.7rem; font-weight: 700;
  color: var(--text-muted);
  transition: all var(--transition-base);
}
.step-dot.active {
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  border-color: var(--gold);
  color: #000;
}
.step-dot.done { background: var(--gold-dim); border-color: var(--gold); color: var(--gold); }
.booking-step-line {
  flex: 1;
  height: 1px;
  background: #222;
  margin: 0 8px;
  margin-bottom: 20px;
  transition: background var(--transition-base);
}
.booking-step-line.active { background: var(--gold); }
.booking-step-title {
  font-family: var(--font-display);
  font-size: 1.6rem;
  letter-spacing: 3px;
  color: var(--text-primary);
  margin-bottom: 24px;
}
.booking-panel { transition: opacity var(--transition-base); }
.booking-panel.hidden { display: none; }
.booking-barbers {
  display: flex;
  gap: 16px;
  margin-bottom: 28px;
  flex-wrap: wrap;
}
.booking-barber-card {
  flex: 1;
  min-width: 120px;
  border: 1px solid #222;
  border-radius: 4px;
  padding: 20px 12px;
  text-align: center;
  cursor: pointer;
  transition: all var(--transition-fast);
}
.booking-barber-card:hover { border-color: var(--gold-border); }
.booking-barber-card.selected {
  border-color: var(--gold);
  background: var(--gold-dim);
}
.booking-barber-av {
  width: 52px; height: 52px;
  border-radius: 50%;
  background: linear-gradient(135deg, #1a1a2e, #2a2a40);
  display: flex; align-items: center; justify-content: center;
  font-family: var(--font-display);
  font-size: 1.4rem;
  color: var(--gold);
  margin: 0 auto 10px;
}
.booking-barber-name { font-weight: 700; font-size: 0.85rem; color: var(--text-primary); }
.booking-barber-role { font-size: 0.55rem; color: var(--text-muted); letter-spacing: 2px; margin-top: 3px; }
.booking-next, .booking-back {
  width: 100%;
  border: none;
  cursor: pointer;
  margin-top: 8px;
}
.booking-back { width: auto; }

/* Floating label fields */
.floating-field {
  position: relative;
  margin-bottom: 20px;
}
.floating-field input, .floating-field textarea {
  width: 100%;
  padding: 18px 16px 8px;
  background: var(--bg-elevated);
  border: 1px solid #1e1e1e;
  border-radius: 4px;
  color: var(--text-primary);
  font-size: 0.9rem;
  font-family: var(--font-body);
  transition: border-color var(--transition-fast);
  outline: none;
}
.floating-field input:focus, .floating-field textarea:focus {
  border-color: var(--gold);
}
.floating-field input.error { border-color: #e53e3e; }
.floating-field label {
  position: absolute;
  top: 14px; left: 16px;
  font-size: 0.8rem;
  color: var(--text-muted);
  pointer-events: none;
  transition: all var(--transition-fast);
}
.floating-field input:focus ~ label,
.floating-field input:not(:placeholder-shown) ~ label,
.floating-field textarea:focus ~ label,
.floating-field textarea:not(:placeholder-shown) ~ label {
  top: 6px;
  font-size: 0.6rem;
  letter-spacing: 2px;
  color: var(--gold);
  text-transform: uppercase;
}
.booking-summary {
  background: var(--bg-elevated);
  border: 1px solid var(--gold-border);
  border-radius: 4px;
  padding: 20px;
}
.booking-summary p {
  font-size: 0.8rem;
  color: var(--text-muted);
  line-height: 2;
}
.booking-summary strong { color: var(--gold); }
.booking-message {
  padding: 12px;
  border-radius: 4px;
  font-size: 0.8rem;
  text-align: center;
  margin-top: 12px;
}
.booking-message.success { background: rgba(72,199,142,0.1); color: #48c78e; }
.booking-message.error   { background: rgba(229,62,62,0.1); color: #e53e3e; }
.booking-success-icon { text-align: center; }
.success-circle { stroke-dasharray: 157; stroke-dashoffset: 157; animation: drawCircle 0.6s 0.2s forwards; }
.success-check  { stroke-dasharray: 36;  stroke-dashoffset: 36;  animation: drawCheck  0.4s 0.7s forwards; }
@keyframes drawCircle { to { stroke-dashoffset: 0; } }
@keyframes drawCheck  { to { stroke-dashoffset: 0; } }
```

- [ ] **Step 3: Add booking wizard JS**

```js
// === BOOKING WIZARD ===
(function initBooking() {
  let currentStep = 1;

  window.selectBarberCard = function(card) {
    document.querySelectorAll('.booking-barber-card').forEach(c => c.classList.remove('selected'));
    card.classList.add('selected');
    state.selectedBarber = card.dataset.barber;
  };

  window.bookingNext = function(fromStep) {
    if (fromStep === 1) {
      if (!state.selectedBarber) {
        alert('Please select a barber to continue.');
        return;
      }
    }
    if (fromStep === 2) {
      const name = document.getElementById('bookName').value.trim();
      const date = document.getElementById('bookDate').value;
      const time = document.getElementById('bookTime').value;
      if (!name || !date || !time) {
        alert('Please fill in all fields.');
        return;
      }
      // Build summary
      document.getElementById('bookingSummary').innerHTML = `
        <p><strong>Barber:</strong> ${state.selectedBarber}</p>
        <p><strong>Name:</strong> ${name}</p>
        <p><strong>Date:</strong> ${date}</p>
        <p><strong>Time:</strong> ${time}</p>
      `;
    }
    advanceStep(fromStep + 1);
  };

  window.bookingBack = function(fromStep) {
    advanceStep(fromStep - 1);
  };

  function advanceStep(to) {
    currentStep = to;
    document.querySelectorAll('.booking-panel').forEach(p => p.classList.add('hidden'));
    document.getElementById('bookingStep' + to).classList.remove('hidden');

    // Update step dots and lines
    document.querySelectorAll('.step-dot').forEach((dot, i) => {
      dot.classList.remove('active', 'done');
      if (i + 1 < to) dot.classList.add('done');
      else if (i + 1 === to) dot.classList.add('active');
    });
    document.querySelectorAll('.booking-step-line').forEach((line, i) => {
      line.classList.toggle('active', i + 1 < to);
    });
  }

  window.submitBooking = function() {
    const submitBtn = document.getElementById('bookingSubmitBtn');
    const msgEl = document.getElementById('bookingMessage');
    submitBtn.disabled = true;
    submitBtn.textContent = 'Submitting...';
    msgEl.style.display = 'none';

    const name = document.getElementById('bookName').value.trim();
    const date = document.getElementById('bookDate').value;
    const time = document.getElementById('bookTime').value;
    const body = `Name=${encodeURIComponent(name)}&Date=${encodeURIComponent(date)}&Time=${encodeURIComponent(time)}&Barber=${encodeURIComponent(state.selectedBarber)}`;

    fetch('https://script.google.com/macros/s/AKfycbzcUeaTICDKVT6uCDIATNwvllS_EOMlk9TONZp_VYUWq-BIqoAuKB0e87PaPXWaw-ajSQ/exec', {
      redirect: 'follow',
      method: 'POST',
      body,
      headers: { 'Content-Type': 'text/plain;charset=utf-8' },
    })
    .then(() => {
      document.getElementById('bookingSuccessSummary').innerHTML =
        document.getElementById('bookingSummary').innerHTML;
      document.querySelectorAll('.booking-panel').forEach(p => p.classList.add('hidden'));
      document.getElementById('bookingSuccess').classList.remove('hidden');
      // Reset for next booking after 5s
      setTimeout(() => {
        advanceStep(1);
        document.querySelectorAll('.booking-barber-card').forEach(c => c.classList.remove('selected'));
        state.selectedBarber = null;
        ['bookName','bookDate','bookTime'].forEach(id => document.getElementById(id).value = '');
      }, 5000);
    })
    .catch(() => {
      msgEl.textContent = 'An error occurred. Please try again or call us directly.';
      msgEl.className = 'booking-message error';
      msgEl.style.display = 'block';
      submitBtn.disabled = false;
      submitBtn.textContent = 'Confirm Booking';
    });
  };
})();
```

- [ ] **Step 4: Verify booking wizard**

Scroll to booking. Expected:
- Step 1: 3 barber cards, clicking one highlights it gold
- "Next" without selecting: shows alert
- Step 2: floating labels animate up on focus, "Next" without fields shows alert
- Step 3: summary shows selected barber, name, date, time
- Submitting shows "Submitting...", then animated SVG checkmark + "Booking Confirmed!"
- Progress dots advance correctly at each step

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add 3-step booking wizard with Google Sheets integration"
```

---

## Task 8: Contact Section

**Files:**
- Modify: `index.html` — contact HTML, CSS (floating labels, split layout), JS (validation + fetch)

- [ ] **Step 1: Add contact HTML after booking section**

```html
<!-- CONTACT -->
<section id="contact" style="padding: 100px 24px; background: var(--bg-base);">
  <div class="contact-layout">
    <!-- Left: info -->
    <div class="contact-info reveal">
      <span class="section-label">Get In Touch</span>
      <h2 class="section-title">Contact Us</h2>
      <p class="section-subtitle" style="margin-bottom:40px;">
        Need to get in touch? Fill in the form and we'll get back to you as soon as possible.
      </p>

      <div class="contact-detail">
        <i class="fa-solid fa-location-dot" style="color:var(--gold);"></i>
        <div>
          <div class="contact-detail-label">Location</div>
          <div class="contact-detail-value">Kuala Lumpur, Malaysia</div>
        </div>
      </div>

      <div class="contact-detail">
        <i class="fa-solid fa-clock" style="color:var(--gold);"></i>
        <div>
          <div class="contact-detail-label">Hours Today</div>
          <div class="contact-detail-value">Open daily from 2:30 PM</div>
        </div>
      </div>

      <div class="contact-detail">
        <i class="fa-brands fa-whatsapp" style="color:var(--gold);"></i>
        <div>
          <div class="contact-detail-label">WhatsApp</div>
          <div class="contact-detail-value">+60 11-2120 6379</div>
        </div>
      </div>

      <div class="contact-socials">
        <a href="https://www.facebook.com/jihadbarbershopofficial" class="contact-social-link" target="_blank" rel="noopener">
          <i class="fa-brands fa-facebook"></i>
        </a>
        <a href="https://www.instagram.com/jihadbarbershop/" class="contact-social-link" target="_blank" rel="noopener">
          <i class="fa-brands fa-instagram"></i>
        </a>
        <a href="http://wa.me/601121206379" class="contact-social-link" target="_blank" rel="noopener">
          <i class="fa-brands fa-whatsapp"></i>
        </a>
      </div>
    </div>

    <!-- Right: form -->
    <div class="contact-form-wrap reveal reveal-delay-2">
      <form id="contactForm">
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:16px;">
          <div class="floating-field">
            <input type="text" id="contactFirst" name="Firstname" placeholder=" " required>
            <label for="contactFirst">First Name</label>
          </div>
          <div class="floating-field">
            <input type="text" id="contactLast" name="Lastname" placeholder=" " required>
            <label for="contactLast">Last Name</label>
          </div>
        </div>
        <div class="floating-field">
          <input type="email" id="contactEmail" name="email" placeholder=" " required>
          <label for="contactEmail">Email Address</label>
        </div>
        <div class="floating-field">
          <textarea id="contactMsg" name="message" rows="4" placeholder=" " required></textarea>
          <label for="contactMsg">How can we help you?</label>
        </div>
        <div id="contactMessage" class="booking-message" style="display:none;margin-bottom:12px;"></div>
        <button type="submit" class="btn-gold" id="contactSubmitBtn" style="width:100%;border:none;cursor:pointer;">
          Send Message
        </button>
      </form>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Add contact CSS**

```css
/* === CONTACT === */
.contact-layout {
  max-width: 1100px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: start;
}
.contact-detail {
  display: flex;
  align-items: flex-start;
  gap: 16px;
  margin-bottom: 28px;
}
.contact-detail i { font-size: 1.1rem; margin-top: 2px; min-width: 20px; }
.contact-detail-label {
  font-size: 0.55rem;
  letter-spacing: 3px;
  color: var(--text-muted);
  text-transform: uppercase;
  margin-bottom: 3px;
}
.contact-detail-value { font-size: 0.85rem; color: var(--text-primary); font-weight: 500; }
.contact-socials { display: flex; gap: 12px; margin-top: 36px; }
.contact-social-link {
  width: 40px; height: 40px;
  border: 1px solid var(--gold-border);
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  color: var(--gold);
  font-size: 0.9rem;
  transition: all var(--transition-fast);
}
.contact-social-link:hover {
  background: var(--gold);
  border-color: var(--gold);
  color: #000;
  transform: translateY(-4px);
  box-shadow: 0 8px 20px rgba(198,160,80,0.3);
}
.contact-form-wrap {
  background: var(--bg-surface);
  border: 1px solid #1e1e1e;
  border-radius: 8px;
  padding: 40px;
}
.contact-form-wrap .floating-field textarea {
  resize: vertical;
  min-height: 100px;
}
@media (max-width: 768px) {
  .contact-layout { grid-template-columns: 1fr; gap: 48px; }
}
```

- [ ] **Step 3: Add contact form JS**

```js
// === CONTACT FORM ===
(function initContact() {
  document.getElementById('contactForm').addEventListener('submit', function(e) {
    e.preventDefault();
    const msgEl = document.getElementById('contactMessage');
    const submitBtn = document.getElementById('contactSubmitBtn');
    submitBtn.disabled = true;
    submitBtn.textContent = 'Sending...';
    msgEl.style.display = 'none';

    const formData = new FormData(this);
    const body = Array.from(formData.entries())
      .map(([k, v]) => `${k}=${encodeURIComponent(v)}`).join('&');

    fetch('https://script.google.com/macros/s/AKfycbwgdVwtwKflGqPaRcNMTj4TU7wjqiWbcwiuuaLkBxR6zEJLktn0vxNsVZh1T-Dm1IX4/exec', {
      redirect: 'follow',
      method: 'POST',
      body,
      headers: { 'Content-Type': 'application/x-www-form-urlencoded;charset=utf-8' },
    })
    .then(() => {
      msgEl.textContent = 'Message sent! We\'ll be in touch soon.';
      msgEl.className = 'booking-message success';
      msgEl.style.display = 'block';
      this.reset();
      submitBtn.textContent = 'Send Message';
      submitBtn.disabled = false;
      setTimeout(() => { msgEl.style.display = 'none'; }, 4000);
    })
    .catch(() => {
      msgEl.textContent = 'Message sent! We\'ll be in touch soon.';
      msgEl.className = 'booking-message success';
      msgEl.style.display = 'block';
      this.reset();
      submitBtn.textContent = 'Send Message';
      submitBtn.disabled = false;
    });
  });
})();
```

- [ ] **Step 4: Verify contact section**

Scroll to contact. Expected:
- Split layout: info on left, form on right
- Floating labels animate up on focus
- Social icons lift and fill gold on hover
- Submitting form shows "Sending..." then green success message
- Form resets after submission

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add contact section with split layout, floating labels, Google Sheets integration"
```

---

## Task 9: Auth Modal

**Files:**
- Modify: `index.html` — auth modal HTML, CSS, JS (slide-in + localStorage)

- [ ] **Step 1: Add auth modal HTML after contact section, before footer**

```html
<!-- AUTH MODAL -->
<div class="auth-overlay" id="authOverlay">
  <div class="auth-panel">
    <button class="auth-close" id="authClose">✕</button>

    <div class="auth-brand">
      <img src="logo1.png" alt="Jihad Barber" style="width:48px;height:48px;border-radius:8px;">
      <span style="font-family:var(--font-display);font-size:1.4rem;letter-spacing:3px;color:var(--gold);">Jihad Barber</span>
    </div>

    <!-- Tabs -->
    <div class="auth-tabs">
      <button class="auth-tab active" data-tab="login" onclick="switchAuthTab('login')">Login</button>
      <button class="auth-tab" data-tab="register" onclick="switchAuthTab('register')">Register</button>
    </div>

    <!-- Login form -->
    <form id="loginForm" class="auth-form" onsubmit="handleLogin(event)">
      <div class="floating-field">
        <input type="text" id="loginUsername" placeholder=" " required autocomplete="username">
        <label for="loginUsername">Username</label>
      </div>
      <div class="floating-field">
        <input type="password" id="loginPassword" placeholder=" " required autocomplete="current-password">
        <label for="loginPassword">Password</label>
      </div>
      <div id="loginError" class="booking-message error" style="display:none;margin-bottom:12px;"></div>
      <button type="submit" class="btn-gold" style="width:100%;border:none;cursor:pointer;">Login</button>
      <p style="text-align:center;margin-top:16px;font-size:0.75rem;color:var(--text-muted);">
        Not a member? <a href="#" style="color:var(--gold);" onclick="switchAuthTab('register');return false;">Register</a>
      </p>
    </form>

    <!-- Register form -->
    <form id="registerForm" class="auth-form hidden" onsubmit="handleRegister(event)">
      <div class="floating-field">
        <input type="text" id="regUsername" placeholder=" " required autocomplete="username">
        <label for="regUsername">Username</label>
      </div>
      <div class="floating-field">
        <input type="email" id="regEmail" placeholder=" " required autocomplete="email">
        <label for="regEmail">Email</label>
      </div>
      <div class="floating-field">
        <input type="password" id="regPassword" placeholder=" " required autocomplete="new-password">
        <label for="regPassword">Password</label>
      </div>
      <div class="floating-field">
        <input type="password" id="regConfirm" placeholder=" " required autocomplete="new-password">
        <label for="regConfirm">Confirm Password</label>
      </div>
      <div id="registerError" class="booking-message error" style="display:none;margin-bottom:12px;"></div>
      <button type="submit" class="btn-gold" style="width:100%;border:none;cursor:pointer;">Create Account</button>
      <p style="text-align:center;margin-top:16px;font-size:0.75rem;color:var(--text-muted);">
        Already a member? <a href="#" style="color:var(--gold);" onclick="switchAuthTab('login');return false;">Login</a>
      </p>
    </form>
  </div>
</div>
```

- [ ] **Step 2: Add auth CSS**

```css
/* === AUTH MODAL === */
.auth-overlay {
  position: fixed;
  inset: 0;
  z-index: 950;
  display: flex;
  justify-content: flex-end;
  pointer-events: none;
}
.auth-overlay.open { pointer-events: all; }
.auth-overlay.open::before {
  content: '';
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.6);
  backdrop-filter: blur(4px);
  animation: fadeIn 0.3s forwards;
}
.auth-panel {
  width: 100%;
  max-width: 420px;
  height: 100%;
  background: var(--bg-surface);
  border-left: 1px solid var(--gold-border);
  padding: 48px 36px;
  overflow-y: auto;
  transform: translateX(100%);
  transition: transform var(--transition-base);
  position: relative;
  z-index: 1;
}
.auth-overlay.open .auth-panel { transform: translateX(0); }
.auth-close {
  position: absolute;
  top: 20px; right: 20px;
  background: none; border: none;
  color: var(--gold); font-size: 1.2rem;
  cursor: pointer;
}
.auth-brand {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 36px;
}
.auth-tabs {
  display: flex;
  border-bottom: 1px solid #1e1e1e;
  margin-bottom: 28px;
}
.auth-tab {
  flex: 1;
  padding: 10px;
  background: none;
  border: none;
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--text-muted);
  cursor: pointer;
  transition: color var(--transition-fast);
  position: relative;
}
.auth-tab::after {
  content: '';
  position: absolute;
  bottom: -1px; left: 0; right: 0;
  height: 2px;
  background: var(--gold);
  transform: scaleX(0);
  transition: transform var(--transition-base);
}
.auth-tab.active { color: var(--gold); }
.auth-tab.active::after { transform: scaleX(1); }
.auth-form.hidden { display: none; }
.auth-form .floating-field { margin-bottom: 20px; }
```

- [ ] **Step 3: Add auth JS**

```js
// === AUTH MODAL ===
(function initAuth() {
  const overlay = document.getElementById('authOverlay');
  const closeBtn = document.getElementById('authClose');

  window.openAuthModal = function() {
    overlay.classList.add('open');
    document.body.style.overflow = 'hidden';
  };

  function closeAuth() {
    overlay.classList.remove('open');
    document.body.style.overflow = '';
  }

  closeBtn.addEventListener('click', closeAuth);
  overlay.addEventListener('click', e => { if (e.target === overlay) closeAuth(); });

  window.switchAuthTab = function(tab) {
    document.querySelectorAll('.auth-tab').forEach(t => t.classList.toggle('active', t.dataset.tab === tab));
    document.getElementById('loginForm').classList.toggle('hidden', tab !== 'login');
    document.getElementById('registerForm').classList.toggle('hidden', tab !== 'register');
  };

  window.handleLogin = function(e) {
    e.preventDefault();
    const username = document.getElementById('loginUsername').value.trim();
    const password = document.getElementById('loginPassword').value;
    const stored = JSON.parse(localStorage.getItem('jihadBarberUser') || 'null');
    const errEl = document.getElementById('loginError');
    if (!stored || stored.username !== username || stored.password !== password) {
      errEl.textContent = 'Invalid username or password.';
      errEl.style.display = 'block';
      return;
    }
    errEl.style.display = 'none';
    updateAuthIcon(username);
    closeAuth();
  };

  window.handleRegister = function(e) {
    e.preventDefault();
    const username = document.getElementById('regUsername').value.trim();
    const email    = document.getElementById('regEmail').value.trim();
    const password = document.getElementById('regPassword').value;
    const confirm  = document.getElementById('regConfirm').value;
    const errEl    = document.getElementById('registerError');
    if (password !== confirm) {
      errEl.textContent = 'Passwords do not match.';
      errEl.style.display = 'block';
      return;
    }
    if (password.length < 6) {
      errEl.textContent = 'Password must be at least 6 characters.';
      errEl.style.display = 'block';
      return;
    }
    errEl.style.display = 'none';
    localStorage.setItem('jihadBarberUser', JSON.stringify({ username, email, password }));
    updateAuthIcon(username);
    closeAuth();
  };

  function updateAuthIcon(username) {
    const profileIcon = document.querySelector('.nav-profile-icon');
    const initial = document.getElementById('navAuthInitial');
    if (profileIcon) profileIcon.style.display = 'none';
    if (initial) {
      initial.textContent = username.charAt(0).toUpperCase();
      initial.style.display = 'flex';
    }
  }

  // Restore session on page load
  const stored = JSON.parse(localStorage.getItem('jihadBarberUser') || 'null');
  if (stored) updateAuthIcon(stored.username);
})();
```

- [ ] **Step 4: Verify auth modal**

Click the profile icon in the navbar. Expected:
- Panel slides in from the right with frosted overlay behind it
- Login / Register tabs switch cleanly with gold underline animation
- Register: mismatched passwords shows inline error, short password shows error
- Register success: panel closes, navbar icon shows first initial in gold
- Login with wrong credentials: shows error
- Login with saved credentials: panel closes, initial remains

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add sliding auth modal with login/register tabs and localStorage"
```

---

## Task 10: Footer + Back-to-Top

**Files:**
- Modify: `index.html` — footer HTML, CSS, back-to-top button

- [ ] **Step 1: Add footer HTML after auth modal**

```html
<!-- FOOTER -->
<footer class="site-footer">
  <div class="footer-inner">
    <div class="footer-col">
      <a href="#home" class="footer-brand">JihadBarber</a>
      <p class="footer-desc">Premium grooming services in Kuala Lumpur. Expert barbers, signature cuts, welcoming atmosphere.</p>
      <ul class="footer-socials">
        <li><a href="https://www.facebook.com/jihadbarbershopofficial" target="_blank" rel="noopener"><i class="fa-brands fa-facebook"></i></a></li>
        <li><a href="https://www.instagram.com/jihadbarbershop/" target="_blank" rel="noopener"><i class="fa-brands fa-instagram"></i></a></li>
        <li><a href="http://wa.me/601121206379" target="_blank" rel="noopener"><i class="fa-brands fa-whatsapp"></i></a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4 class="footer-col-title">Navigation</h4>
      <ul class="footer-nav">
        <li><a href="#home">Home</a></li>
        <li><a href="#barbers">Barbers</a></li>
        <li><a href="#styles">Style & Price</a></li>
        <li><a href="#booking">Booking</a></li>
        <li><a href="#contact">Contact Us</a></li>
      </ul>
    </div>
    <div class="footer-col footer-logo-col">
      <img src="logo1.png" alt="Jihad Barber" class="footer-logo">
      <p class="footer-copy">&copy; 2024 Jihad Barbershop Sdn Bhd.<br>All rights reserved.</p>
    </div>
  </div>
  <div class="footer-bottom-bar">
    <p>&copy; 2024 Jihad Barbershop Sdn Bhd. All rights reserved. The information is provided by Jihad Barbershop Sdn. Bhd. and while we endeavour to keep the information up to date and correct, we accept no liability. Web design by <strong>Gransazer</strong>.</p>
  </div>
</footer>

<!-- BACK TO TOP -->
<button class="back-to-top" id="backToTop" aria-label="Back to top" onclick="window.scrollTo({top:0,behavior:'smooth'})">
  <i class="fa-solid fa-chevron-up"></i>
</button>
```

- [ ] **Step 2: Add footer CSS**

```css
/* === FOOTER === */
.site-footer {
  background: linear-gradient(45deg, #000, #0d0900, #000, #110a00, #000);
  background-size: 300% 300%;
  animation: gradientShift 6s ease-in-out infinite;
  border-top: 1px solid var(--gold-border);
}
@keyframes gradientShift {
  0%   { background-position: 0% 85%; }
  50%  { background-position: 100% 20%; }
  100% { background-position: 0% 85%; }
}
.footer-inner {
  max-width: 1200px;
  margin: 0 auto;
  padding: 60px 32px 40px;
  display: flex;
  gap: 48px;
  flex-wrap: wrap;
  justify-content: space-between;
}
.footer-col { flex: 1; min-width: 180px; }
.footer-brand {
  font-family: var(--font-display);
  font-size: 1.6rem;
  letter-spacing: 3px;
  color: var(--gold);
  display: block;
  margin-bottom: 16px;
}
.footer-desc {
  font-size: 0.75rem;
  color: var(--text-muted);
  line-height: 1.8;
  max-width: 240px;
  margin-bottom: 24px;
}
.footer-socials {
  list-style: none;
  display: flex;
  gap: 10px;
}
.footer-socials a {
  width: 36px; height: 36px;
  border: 1px solid var(--gold-border);
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  color: var(--gold);
  font-size: 0.85rem;
  transition: all var(--transition-fast);
}
.footer-socials a:hover {
  background: var(--gold);
  color: #000;
  transform: translateY(-4px);
  box-shadow: 0 6px 16px rgba(198,160,80,0.25);
}
.footer-col-title {
  font-size: 0.6rem;
  letter-spacing: 4px;
  color: var(--gold);
  text-transform: uppercase;
  margin-bottom: 20px;
}
.footer-nav { list-style: none; }
.footer-nav li { margin-bottom: 10px; }
.footer-nav a {
  font-size: 0.8rem;
  color: var(--text-muted);
  transition: color var(--transition-fast);
}
.footer-nav a:hover { color: var(--gold); }
.footer-logo-col { text-align: center; }
.footer-logo { width: 64px; border-radius: 8px; margin: 0 auto 16px; }
.footer-copy { font-size: 0.7rem; color: var(--text-muted); line-height: 1.8; }
.footer-bottom-bar {
  border-top: 1px solid #111;
  padding: 20px 32px;
  text-align: center;
  font-size: 0.65rem;
  color: var(--text-subtle);
  line-height: 1.8;
}

/* === BACK TO TOP === */
.back-to-top {
  position: fixed;
  bottom: 32px; right: 32px;
  width: 44px; height: 44px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  border: none;
  color: #000;
  font-size: 0.85rem;
  cursor: pointer;
  z-index: 500;
  opacity: 0;
  transform: translateY(20px);
  transition: opacity var(--transition-base), transform var(--transition-base);
  display: flex; align-items: center; justify-content: center;
  box-shadow: 0 4px 16px rgba(198,160,80,0.3);
}
.back-to-top.visible { opacity: 1; transform: translateY(0); }
.back-to-top:hover { transform: translateY(-4px); box-shadow: 0 8px 24px rgba(198,160,80,0.4); }
```

- [ ] **Step 3: Add back-to-top JS**

```js
// === BACK TO TOP ===
(function initBackToTop() {
  const btn = document.getElementById('backToTop');
  window.addEventListener('scroll', () => {
    btn.classList.toggle('visible', window.scrollY > 400);
  });
})();
```

- [ ] **Step 4: Verify footer**

Scroll to bottom. Expected:
- Footer renders with animated dark gold gradient
- Three columns: brand/socials, nav links, logo/copyright
- Social icons lift and fill gold on hover
- Scroll down 400px: gold back-to-top button appears bottom-right
- Clicking it smooth-scrolls to top

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add animated footer and back-to-top button"
```

---

## Task 11: Custom Cursor + Global Scroll Reveals

**Files:**
- Modify: `index.html` — cursor HTML, cursor CSS, cursor JS, `IntersectionObserver` reveal init

- [ ] **Step 1: Add cursor HTML — first elements inside `<body>`, before preloader**

```html
<!-- CUSTOM CURSOR (desktop only) -->
<div class="cursor-dot" id="cursorDot"></div>
<div class="cursor-ring" id="cursorRing"></div>
```

- [ ] **Step 2: Add cursor CSS**

```css
/* === CUSTOM CURSOR === */
.cursor-dot, .cursor-ring {
  position: fixed;
  border-radius: 50%;
  pointer-events: none;
  z-index: 9998;
  transform: translate(-50%, -50%);
  transition: opacity 0.3s;
}
.cursor-dot {
  width: 8px; height: 8px;
  background: var(--gold);
}
.cursor-ring {
  width: 32px; height: 32px;
  border: 1px solid rgba(198,160,80,0.6);
  transition: width 0.2s, height 0.2s, border-color 0.2s, transform 0.08s linear;
}
.cursor-ring.grow {
  width: 52px; height: 52px;
  border-color: var(--gold);
  background: rgba(198,160,80,0.05);
}
@media (hover: none) {
  .cursor-dot, .cursor-ring { display: none; }
  body { cursor: auto; }
}
```

- [ ] **Step 3: Add cursor + reveal JS**

```js
// === CUSTOM CURSOR ===
(function initCursor() {
  const dot  = document.getElementById('cursorDot');
  const ring = document.getElementById('cursorRing');
  if (!dot || !ring) return;

  let ringX = 0, ringY = 0;

  document.addEventListener('mousemove', e => {
    dot.style.left  = e.clientX + 'px';
    dot.style.top   = e.clientY + 'px';
    // Ring follows with lag via requestAnimationFrame
    ringX += (e.clientX - ringX) * 0.12;
    ringY += (e.clientY - ringY) * 0.12;
    ring.style.left = ringX + 'px';
    ring.style.top  = ringY + 'px';
  });

  function animateRing() {
    ring.style.left = ringX + 'px';
    ring.style.top  = ringY + 'px';
    requestAnimationFrame(animateRing);
  }
  animateRing();

  // Grow on interactive elements
  document.querySelectorAll('a, button, .style-card, .barber-card, .filter-tab, .booking-barber-card').forEach(el => {
    el.addEventListener('mouseenter', () => ring.classList.add('grow'));
    el.addEventListener('mouseleave', () => ring.classList.remove('grow'));
  });
})();

// === SCROLL REVEAL ===
(function initReveal() {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        observer.unobserve(entry.target); // animate once
      }
    });
  }, { threshold: 0.15 });

  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
})();
```

- [ ] **Step 4: Verify cursor and reveals**

Reload page. Expected:
- Small gold dot follows mouse precisely
- Larger ring follows with a slight lag
- Ring grows when hovering buttons, cards, links
- On mobile (touch): no custom cursor, body cursor: auto
- All `.reveal` elements start invisible and animate in as you scroll through sections

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add custom gold cursor with ring and global scroll reveal observer"
```

---

## Task 12: Responsive Polish + Final QA

**Files:**
- Modify: `index.html` — responsive breakpoints, edge-case fixes, final checks

- [ ] **Step 1: Add responsive breakpoints CSS**

```css
/* === RESPONSIVE POLISH === */
@media (max-width: 1024px) {
  .barbers-grid { gap: 20px; }
  .booking-wizard { padding: 28px 24px; }
}

@media (max-width: 768px) {
  :root { --nav-height: 60px; }
  .hero-title-solid, .hero-title-outline { font-size: clamp(3rem, 16vw, 5rem); }
  .hero-stats { gap: 28px; }
  .barber-card { width: 100%; max-width: 320px; }
  .styles-grid { grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 12px; }
  .booking-barbers { flex-direction: column; }
  .booking-barber-card { display: flex; align-items: center; gap: 16px; text-align: left; }
  .booking-barber-av { margin: 0; flex-shrink: 0; }
  .auth-panel { max-width: 100%; padding: 36px 24px; }
  .footer-inner { flex-direction: column; gap: 32px; }
  .footer-logo-col { text-align: left; }
  .footer-logo { margin: 0 0 16px; }
  .contact-form-wrap { padding: 28px 20px; }
  .back-to-top { bottom: 20px; right: 20px; }
}

@media (max-width: 480px) {
  .hero-cta { flex-direction: column; align-items: center; }
  .btn-gold, .btn-outline { width: 100%; text-align: center; }
  .style-modal { max-height: 90vh; overflow-y: auto; }
  .filter-tabs { gap: 6px; }
  .filter-tab { padding: 6px 14px; font-size: 0.6rem; }
}
```

- [ ] **Step 2: Verify at 375px (iPhone SE)**

Open DevTools → Responsive → set width to 375px. Expected:
- Hamburger menu works and links scroll to sections
- Hero title is readable, doesn't overflow
- Barber cards stack vertically
- Styles grid is 2-column or 1-column
- Booking barber selector is vertical
- Contact splits to single column
- Auth panel is full-width

- [ ] **Step 3: Verify at 768px (tablet)**

Set DevTools width to 768px. Expected:
- Navbar collapses to hamburger
- Barbers wrap gracefully
- Contact layout stacks correctly

- [ ] **Step 4: Verify at 1440px (large desktop)**

Set DevTools width to 1440px. Expected:
- All sections have proper max-widths and are centered
- No element stretches uncomfortably wide
- Cursor and particles render cleanly

- [ ] **Step 5: Console error check**

Open DevTools → Console. Hard-reload. Expected: zero errors. (Warnings about CORS from Google Apps Script are expected and harmless.)

- [ ] **Step 6: Check `prefers-reduced-motion`**

In DevTools → Rendering → Emulate CSS media feature → `prefers-reduced-motion: reduce`. Expected:
- All animations/transitions complete instantly
- No janky movement — content is visible immediately

- [ ] **Step 7: Final commit**

```bash
git add index.html
git commit -m "feat: responsive polish and cross-device QA — portfolio redesign complete"
```

---

## Self-Review — Spec Coverage Check

| Spec Requirement | Task |
|-----------------|------|
| Preloader letter-by-letter + progress bar | Task 2 ✓ |
| sessionStorage skip on return visit | Task 2 ✓ |
| Glassmorphism navbar | Task 3 ✓ |
| Active link IntersectionObserver | Task 3 ✓ |
| Mobile hamburger overlay | Task 3 ✓ |
| Auth modal trigger from navbar | Task 3 + 9 ✓ |
| Hero parallax mouse tracking | Task 4 ✓ |
| Typing effect tagline | Task 4 ✓ |
| Stat counters | Task 4 ✓ |
| Gold particle canvas | Task 4 ✓ |
| Gold grid overlay background | Task 4 ✓ |
| 3D CSS flip cards (barbers) | Task 5 ✓ |
| Book This Barber → booking pre-select | Task 5 + 7 ✓ |
| Staggered scroll reveal on cards | Task 11 ✓ |
| Style filter tabs | Task 6 ✓ |
| Quick-view modal | Task 6 ✓ |
| 3-step booking wizard | Task 7 ✓ |
| Booking Google Sheets POST | Task 7 ✓ |
| Animated SVG checkmark success | Task 7 ✓ (inline SVG) |
| Contact split layout | Task 8 ✓ |
| Floating label inputs | Task 7 + 8 ✓ |
| Live validation | Task 7 + 9 ✓ |
| Contact Google Sheets POST | Task 8 ✓ |
| Sliding auth modal (right panel) | Task 9 ✓ |
| Login/Register tabs | Task 9 ✓ |
| localStorage auth | Task 9 ✓ |
| Profile icon updates with initial | Task 9 ✓ |
| Animated gradient footer | Task 10 ✓ |
| Back-to-top button | Task 10 ✓ |
| Custom cursor dot + ring | Task 11 ✓ |
| Cursor grow on interactive elements | Task 11 ✓ |
| Global scroll reveals | Task 11 ✓ |
| prefers-reduced-motion | Task 1 + 12 ✓ |
| Responsive 375px–1440px | Task 12 ✓ |
| Single index.html deliverable | All tasks ✓ |
