# Ember & Oak – Modern Restaurant Website

A sophisticated, feature‑rich single‑page website for an upscale restaurant brand. **Ember & Oak** combines a warm, rustic aesthetic with interactive dining tools — including menu browsing, dish favorites, table reservations, event inquiries, and an immersive gallery — all built with vanilla HTML, CSS, and JavaScript.

---

<img width="1908" height="876" alt="image" src="https://github.com/user-attachments/assets/7e41e40a-1fb3-4410-ae7f-a3a21acdedff" />

---

## Overview

**Ember & Oak** is a conceptual restaurant brand website that tells a story of fire‑kissed cuisine and rustic elegance. The site blends **editorial storytelling** with **practical dining tools**, offering visitors:

- An immersive visual journey through the restaurant's atmosphere
- A browsable menu with dish details and favorites
- A reservation system with multi‑step booking
- Private event inquiries and catering information
- A gallery showcasing the dining experience
- Real‑time open/closed status based on current time

All content is static (JavaScript‑driven), making it perfect for **brand showcases**, **portfolio projects**, or as a foundation for a full restaurant website.

---

## Features

| Feature                     | Description                                                                                      |
|-----------------------------|--------------------------------------------------------------------------------------------------|
| **Hero Slideshow**          | Full‑screen background image carousel with smooth transitions and floating ember particles.      |
| **Particle System**         | Animated ember particles rising through the hero section.                                        |
| **Our Story**               | Scroll‑reveal narrative with parallax chef image and signature.                                  |
| **Menu with Tabs**          | Four categories (Starters, Mains, Desserts, Drinks) with dish cards.                             |
| **Dish Cards**              | Each dish shows image, name, description, price, and 3D tilt effect on hover.                    |
| **Dish Detail Modal**       | Full dish view with image, description, tags, price, and favorite toggle.                        |
| **Favorites System**        | Heart‑icon toggle with count badge, sliding panel, and `localStorage` persistence.               |
| **Gallery with Lightbox**   | Masonry‑style image grid with blur‑up loading, lightbox, and keyboard navigation.                |
| **Private Events**          | Scrollable event cards with capacity details and inquiry panel.                                  |
| **Reservation Modal**       | Two‑step booking form with date/time, guest selector, and confirmation.                          |
| **Real‑Time Open Status**   | Displays "Open Now" or "Closed" based on current day/time.                                      |
| **Dark / Light Theme**      | Toggleable with smooth transitions; preference saved in `localStorage`.                          |
| **Floating Book Button**    | Persistent "Reserve a Table" button with glow animation.                                        |
| **Back to Top Button**      | Animated button that appears after scrolling.                                                    |
| **Newsletter Signup**       | Email subscription in footer with animated paper‑plane feedback.                                 |
| **Responsive Design**       | Fully responsive across desktop, tablet, and mobile devices.                                    |
| **Accessibility**           | ARIA labels, semantic HTML, keyboard navigation, and skip‑to‑content link.                      |
| **PWA Ready**               | Inline manifest and service worker registration for basic offline support.                      |
| **Keyboard Shortcuts**      | `Escape` to close modals, lightbox, and panels.                                                 |
| **Persistent Data**         | Favorites and theme stored in `localStorage`.                                                   |
| **Ripple & Tilt Effects**   | Interactive hover animations for buttons and cards.                                             |
| **Scroll Reveal**           | Elements fade in as they enter the viewport.                                                    |

---

## Technology Stack

- **HTML5** — Semantic markup with ARIA attributes for accessibility.
- **CSS3** — Custom properties (variables), Grid, Flexbox, animations, transitions, and dark/light theming.
- **Vanilla JavaScript (ES6+)** — DOM manipulation, event handling, state management, and `localStorage` persistence.
- **Google Fonts** — [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) (serif headings) and [Inter](https://fonts.google.com/specimen/Inter) (sans‑serif body).
- **Unsplash** — High‑quality stock images for hero, menu, gallery, and events.
- **Service Worker** — Basic offline caching via inline registration.
- **Manifest** — Inline JSON manifest for PWA support.

**No frameworks, no build tools, no dependencies** — everything is self‑contained in one HTML file.

---

## Installation & Usage

### 1. Download the file

Save `index.html` to your local machine.

### 2. Open in a browser

Double‑click the file or open it in your favourite browser (Chrome, Firefox, Edge, Safari).

### 3. Offline support

The page includes a minimal service worker that enables basic offline caching — once loaded, you can revisit without an internet connection.

### 4. Hosting

For live deployment, upload the file to any static hosting service (Netlify, Vercel, GitHub Pages, etc.).

---

## Project Structure

The entire application is contained in a **single HTML file** with well‑organised sections:

```
Restraurant.html
├── <head>
│   ├── Meta tags (viewport, description, theme-color)
│   ├── Google Fonts links
│   └── <style> (all CSS — ~700 lines)
├── <body>
│   ├── Skip link (for keyboard navigation)
│   ├── Loading screen (animated fork/knife on plate)
│   ├── Scroll progress bar
│   ├── Back to top button
│   ├── Floating book button
│   ├── Favorites counter (fixed position)
│   ├── Navigation (fixed, with scroll‑shrink, theme toggle, book button)
│   ├── Hero section (slideshow, particles, CTA)
│   ├── Our Story section (scroll‑reveal, parallax image)
│   ├── Menu section (tabs, dish cards, dish modal)
│   ├── Gallery section (masonry with lightbox)
│   ├── Events section (scrollable cards, inquiry panel)
│   ├── Contact section (map, open status, hours)
│   ├── Footer (brand, links, newsletter)
│   ├── Dish detail modal
│   ├── Reservation modal (two‑step form)
│   ├── Events sliding panel
│   ├── Favorites sliding panel
│   ├── Lightbox
│   ├── Toast container
│   └── <script> (all JavaScript — ~700 lines)
└── (end)
```

---

## Key Components

### Loading Screen

- Animated plate with fork and knife, pulsing with a warm glow.
- Auto‑hides after the page loads (`window.load` event).
- Smooth opacity/visibility transition.

### Hero Slideshow & Particles

- Four full‑screen background images, auto‑rotating every 5 seconds.
- Canvas‑based particle system (60 ember particles rising upward).
- Call‑to‑action button with glow pulse animation.
- Scroll indicator with animated line.

### Our Story Section

- **Scroll‑reveal** text paragraphs.
- **Parallax chef image** — moves with scroll position.
- Signature line and decorative divider.

### Menu with Dish Cards

- Four tabs: Starters, Mains, Desserts, Drinks.
- Each dish card shows:
  - Image, name, description, price.
  - **3D tilt effect** on hover.
  - **Click to open** dish detail modal.
- Tag system (e.g., vegetarian, gluten‑free).

### Dish Detail Modal

- Full dish view with:
  - Large image.
  - Category, name, description, tags.
  - Price and **favorite toggle**.
- Favorites are synced with the global favorites system.

### Favorites System

- Heart icon on each dish card and in the modal.
- **Favorites counter** (fixed position, bottom‑right).
- **Favorites panel** — sliding panel showing all favorited dishes.
- Persistent via `localStorage` (`ember-oak-favorites`).
- Bounce animation on add/remove.

### Gallery with Lightbox

- Masonry‑style image grid (3 columns, responsive).
- **Blur‑up loading** — images load with a blur effect, then sharpen.
- **Lightbox** with:
  - Full‑screen image view.
  - Previous/Next navigation.
  - Keyboard arrows and Escape to close.
  - Swipe support on touch devices.

### Private Events Section

- Scrollable event cards (The Cellar Room, Garden Terrace, Chef's Table, Full Buyout).
- Each card shows: name, capacity, image.
- **Learn More** button opens a sliding panel with:
  - Full description.
  - Inquiry form with validation.

### Reservation Modal

- Two‑step form:
  - **Step 1**: Date, Time, Guest count (with +/− buttons).
  - **Step 2**: Name, Email, Phone, Special Requests.
- **Progress bar** showing step completion.
- **Loading animation** (candle flicker) on submit.
- **Success confirmation** with calendar download link (.ics file).
- Opens from: Hero CTA, Nav "Reserve" button, Floating book button.

### Contact & Open Status

- Embedded Google Maps (address and directions).
- Contact details: address, phone, email.
- **Real‑time open status**:
  - Checks current day/time against restaurant hours.
  - Displays "Open Now" (green dot) or "Closed" (orange dot).
  - Updates every minute.

### Dark / Light Theme

- Toggle button in the navigation (🕯️).
- All colors controlled by CSS custom properties.
- Preference saved to `localStorage` (`ember-oak-theme`).
- Smooth transitions on background and text colors.

### Back to Top & Floating Book Button

- **Back to top** — appears after scrolling 600px; smooth scroll to top.
- **Floating book button** — fixed bottom‑right with glow pulse animation; opens reservation modal.

---

## Data Model

The site uses static JavaScript data structures for easy modification:

### Menu Data

```javascript
const menuData = {
  starters: [
    {
      id: 's1',
      name: 'Charred Octopus',
      desc: 'Smoked paprika, preserved lemon, crispy capers, saffron aioli',
      price: 24,
      image: 'https://...',
      tags: ['gluten-free'],
      category: 'Starters'
    },
    // ...
  ],
  mains: [ ... ],
  desserts: [ ... ],
  drinks: [ ... ]
};
```

### Events Data

```javascript
const eventsData = [
  {
    name: 'The Cellar Room',
    capacity: 'Up to 24 guests',
    image: 'https://...',
    desc: 'An intimate brick-lined space...',
    gallery: ['https://...']
  },
  // ...
];
```

### Gallery Images

```javascript
const galleryImages = [
  { src: 'https://...', caption: 'The Main Dining Room' },
  // ...
];
```

---

## Customization

### Change Colors

Edit the CSS custom properties in the `:root` block:

```css
:root {
  --accent: #c75b2a;        /* Primary accent (burnt orange) */
  --copper: #b87351;        /* Secondary accent */
  --bg-primary: #faf6f0;    /* Background (warm cream) */
}
```

### Update Menu Data

Modify the `menuData` object in the JavaScript section — add new dishes, change prices, images, or tags.

### Update Events

Modify the `eventsData` array with new event offerings.

### Change Gallery Images

Update the `galleryImages` array with your own image URLs and captions.

### Modify Opening Hours

Edit the `.hours-list` HTML and the `updateOpenStatus()` function in the JavaScript.

### Change Reservation Form Fields

Update the HTML in the reservation modal and the `goToStep()` logic.

### Replace Images

All images use Unsplash URLs — replace with your own images for production.

---

## Browser Support

| Browser          | Version | Support |
|------------------|---------|---------|
| Chrome           | 60+     | ✅ Fully supported |
| Firefox          | 60+     | ✅ Fully supported |
| Safari           | 14+     | ✅ Fully supported |
| Edge             | 79+     | ✅ Fully supported |
| Opera            | 50+     | ✅ Fully supported |
| Internet Explorer| 11-     | ❌ Not supported |

The site uses modern CSS features (Grid, Custom Properties, `backdrop-filter`) and ES6 JavaScript, so it works best in modern browsers.

---

## Performance Considerations

- **Image optimisation** — all images use `loading="lazy"` and are served with responsive sizing.
- **Blur‑up loading** — gallery images sharpen after load for a smoother experience.
- **No external dependencies** — everything is self‑contained, reducing network requests.
- **GPU‑accelerated animations** — uses `transform` and `opacity` for smooth performance.
- **Intersection Observer** — used for scroll‑reveal animations.

---

*"Flavor over flame. Gather 'round."* 🔥
