# bluprint

**UofTHacks 13** - cursor for interior design

bluprint is an AI-powered web app and browser extension that turns room photos into interactive 3D spaces you can explore. Upload images of your room to generate a navigable 3D model, then browse furniture on e-commerce sites and drop 3D models into your space to see how items fit and feel before you buy them.

## Features

- **3D Room Reconstruction**: Upload room photos to generate interactive 3D models
- **Furniture Scraping**: Browser extension automatically extracts product details from furniture sites (IKEA, Wayfair, etc.)
- **3D Visualization**: Preview furniture at real scale in your virtual room
- **Interactive Viewer**: Explore and design your space with an intuitive 3D interface

## Screenshots

### Landing Page
![Landing Page](./screenshots/landing-page.png)

### Furniture Storage
![Furniture Storage](./screenshots/furniture-storage.png)

## Setup

1. Install dependencies:
```bash
npm install
```

```bash
npm run build
```

   - Open Chrome and go to `chrome://extensions/`
   - Enable "Developer mode" in the top right
   - Click "Load unpacked"
   - Select the `dist` folder from this project

## Development

```bash
# Build popup UI
npm run build:popup

# Build content script
npm run build:content

# Build both
npm run build
```

## Structure

- `manifest.json` - Extension manifest file (Manifest V3)
- `src/App.jsx` - Main React popup component
- `src/App.css` - Popup styling
- `src/content/` - Content scripts for web scraping
- `bluprint/` - Web app (Next.js)
