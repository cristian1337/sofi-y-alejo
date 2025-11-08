# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static wedding website for Sofi & Alejo's wedding on December 13, 2025. The site is built with pure HTML, CSS, and vanilla JavaScript - no build tools or package managers required.

## Project Structure

```
boda-sofi-alejo-completo/
├── index.html              # Main wedding page (production version)
├── boda-sofi-alejo.html    # Alternative/older version with inline styles
├── assets/
│   ├── main.css           # Main stylesheet with custom font imports
│   ├── fonts/
│   │   ├── ALLEGRO.woff2           # Custom font for titles/headers
│   │   └── Bodoni 72 Smallcaps Book.woff2  # Custom font for body text
│   ├── imgs/
│   │   ├── arriba-izquierda.png    # Top-left floral decoration
│   │   ├── abajo-derecha.png       # Bottom-right floral decoration
│   │   ├── foto-pareja.jpeg        # Couple's photo
│   │   ├── nombres.png             # Names graphic
│   │   ├── nuestra-boda.png        # "Our Wedding" title graphic
│   │   ├── icono-iglesia.png       # Church ceremony icon
│   │   ├── icono-recepcion.png     # Reception icon
│   │   └── sobres.png              # Envelope gift section icon
│   └── mp3/
│       └── Zoé - Soñé (MTV Unplugged).mp3  # Background music
└── README.md              # Deployment instructions
```

## Architecture Notes

### Main vs Alternative Version
- **index.html** is the production version with external CSS (`assets/main.css`)
- **boda-sofi-alejo.html** is an older version with inline styles (appears to be a backup or development version)
- When making changes, modify `index.html` and `assets/main.css` as the primary files

### CSS Font System
The site uses two custom fonts loaded via @font-face in `assets/main.css`:
- **Allegro** - Used for section titles, headers, and decorative text (`.section-title`, `.event-title`, `.dress-card h3`)
- **Bodoni 72 Smallcaps Book** - Used for body text, verses, invitations, and event details (`.verse-text`, `.invitation-text`, `.story-text`, `.event-details`)

Font paths use relative paths from CSS file: `url('../assets/fonts/ALLEGRO.woff2')`

### Typography Hierarchy
1. **Google Fonts** (loaded via CDN in HTML head):
   - Great Vibes (cursive) - Names/signatures
   - Montserrat (sans-serif) - UI elements, buttons
   - Playfair Display (serif) - Some titles (note: being replaced by Allegro in newer sections)

2. **Custom Fonts** (local @font-face):
   - Allegro - Decorative headers
   - Bodoni - Body text

### JavaScript Features

All JavaScript is inline in the HTML files. Key functionality:

1. **Countdown Timer** (`updateCountdown()`)
   - Target date: December 13, 2025, 17:00 (5:00 PM)
   - Updates every second
   - Shows "¡Hoy es nuestro gran día!" when date arrives

2. **Background Music System**
   - Welcome overlay requires user interaction to start music (browser autoplay policy compliance)
   - Music control button allows pause/resume
   - Audio file: `./assets/mp3/Zoé - Soñé (MTV Unplugged).mp3`
   - Fallback to Spotify embed if local file fails

3. **Scroll Animations**
   - Intersection Observer API for fade-in effects on `.event-card` and `.dress-card`
   - Initial opacity: 0, transforms to opacity: 1 on scroll

4. **Smooth Scrolling**
   - Enabled for all internal anchor links

### Color Scheme
- Primary Red: `#b8253c` (main accent color - buttons, titles)
- Gold: `#d4a574` (names, decorative elements)
- Dark Red Hover: `#8f1d30` (button hover states)
- Background: `#f9f6f2` (cream/off-white)
- Text: `#333` (dark gray), `#666` (medium gray), `#999` (light gray)

### Responsive Design
Mobile breakpoint at 768px:
- Font sizes reduce proportionally
- `.story-content` changes from 2-column grid to single column
- Decorative images shrink to 120px
- Countdown items reduce padding and font sizes

## Key Sections in HTML

1. **Hero Section** - Names, verse, countdown, decorative corners
2. **Our Story Section** - Photo and love story text
3. **Events Section** - Church ceremony and reception details with Google Maps links
4. **Dress Code Section** - Attire guidelines for men and women
5. **Gift Section** - "Lluvia de Sobres" (envelope shower) information
6. **Photo Section** - RSVP confirmation link
7. **Footer** - Names, date, closing message

## Development Workflow

Since this is a static site with no build process:

1. **To test changes**: Open `index.html` directly in a browser
2. **To modify styles**: Edit `assets/main.css`
3. **To change content**: Edit `index.html`
4. **To update images**: Replace files in `assets/imgs/`

## Deployment

Per README.md, recommended hosting options:
1. **Netlify** (easiest) - Drag and drop all files
2. **GitHub Pages** - Push to repo, enable in settings
3. **Vercel** - Import and deploy

No build step required - deploy all files as-is.

## Important Links in the Site

- Church ceremony: https://maps.app.goo.gl/5HgrR8GhDUrXdzLB9 (Parroquia Santa Laura)
- Reception: https://maps.app.goo.gl/h5dVQQuwvkNhmuPz5 (Finca Monte Carmelo)
- RSVP confirmation link points to generic Google Maps search (may need updating to actual RSVP form)

## Notes on Content Differences

The two HTML files have slight content variations:
- Church location differs between files (index.html uses Pereira addresses, boda-sofi-alejo.html uses Bogotá addresses)
- Bible verses differ (Colossians 3:14 vs Ecclesiastes 3:11)
- Dress code wording varies slightly
- Before making changes, confirm which version is the source of truth with the user
