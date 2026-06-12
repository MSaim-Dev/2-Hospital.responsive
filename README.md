[README_P2.md](https://github.com/user-attachments/files/28876305/README_P2.md)
# 📱 MediCare — Responsive Hospital Website

> **Project 2 of 3** | DecodeLabs Frontend Development Internship — Batch 2026

The MediCare hospital website fully upgraded with responsive design — built mobile-first using CSS Media Queries, fluid typography, and a pure CSS hamburger navigation. Works flawlessly across all screen sizes from 320px mobile to 1440px desktop.

---

## 🌐 Live Demo

🔗 **[View Live Site](https://msaim-dev.github.io/2-Hospital.responsive/)**

---

## 📸 Preview

### Desktop View
![MediCare Desktop](preview-desktop.png)

### Mobile View
![MediCare Mobile](preview-mobile.png)

---

## ✨ Features

- **Mobile-First CSS** — base styles written for mobile, enhanced for larger screens
- **Hamburger Navigation** — pure CSS checkbox trick, zero JavaScript required
- **Slide-in Mobile Menu** — smooth sidebar animation on mobile
- **Fluid Typography** — `clamp()` function for smooth font scaling
- **Responsive Grid** — service and doctor cards adapt from 3 → 2 → 1 columns
- **Responsive About** — side-by-side layout collapses to stacked on mobile
- **Touch Targets** — minimum 44×44px on all interactive elements
- **W3C Validated** — zero errors, zero warnings

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Semantic structure |
| CSS3 | Styling and responsive layout |
| CSS Media Queries | Breakpoint-based adaptations |
| CSS Grid + Flexbox | Layout systems |
| CSS Checkbox Trick | JavaScript-free hamburger menu |

---

## 📐 Breakpoints

```css
/* Tablet */
@media (max-width: 768px) { ... }

/* Mobile */
@media (max-width: 480px) { ... }
```

---

## 🍔 Hamburger Menu — How It Works

```
HTML: <input type="checkbox"> + <label> + <ul>

CSS: input:checked ~ ul.nav-links {
         display: flex;  /* shows menu */
     }
```

The `~` sibling selector in CSS detects when the checkbox is checked and shows the nav — **zero JavaScript** required. ✅

---

## 📁 Project Structure

```
hospital-responsive/
├── index.html
├── css/
│   └── style.css
└── images/
    ├── hero.jpg
    ├── about.webp
    ├── doctor1.webp
    ├── doctor2.webp
    └── doctor3.webp
```

---

## 🚀 Run Locally

```bash
# Clone the repository
git clone https://github.com/msaim-dev/2-Hospital.responsive.git

# Open in browser
# Open index.html in any modern browser
# Use Chrome DevTools (F12) → Device toolbar to test different screen sizes
```

---

## ✅ Quality Checklist

- [x] Meta viewport tag — `width=device-width`
- [x] Mobile-first base CSS
- [x] CSS Grid macro + Flexbox micro
- [x] Fluid units — rem, vw, clamp()
- [x] Hamburger navigation — pure CSS
- [x] Touch targets minimum 44×44px
- [x] Two breakpoints — 768px and 480px
- [x] W3C Validation — zero errors

---

## 🧠 What I Learned

- How to write CSS mobile-first and scale up with min-width media queries
- How to build a hamburger menu using only CSS — no JavaScript
- How the CSS `~` sibling selector works for state-based styling
- How `clamp()` creates fluid typography that scales between breakpoints
- The difference between mobile, tablet and desktop breakpoints
- How CSS Grid columns collapse responsively on smaller screens
- Accessibility touch target sizing standards (44×44px minimum)

---

## 👨‍💻 Built By

**Muhammad Saim** — Frontend Development Intern at DecodeLabs
