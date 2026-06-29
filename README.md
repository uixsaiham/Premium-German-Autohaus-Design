# Premium German Autohaus Design

A state-of-the-art, luxury automotive showroom landing page designed for a premium Stuttgart dealership. This application combines rich aesthetics, smooth animations, and a responsive experience to display an elite fleet of vehicles.

![Autohaus Showroom](screenshots/hero-bottom.png)

## Key Features

- **Preloader & Curtain Reveal**: Smooth entrance animation built using GSAP, establishing a premium brand feel from the first second.
- **Megamenu Navigation**: Dynamic multi-column dropdowns organized by Kollektion (Collection), Bestand (Inventory), Service, and Showroom.
- **Custom Cursor & Smooth Scroll**: Interactive custom cursor utilizing difference blend-mode combined with Lenis smooth-scrolling.
- **Parallax & Velocity Effects**: Immersive layout sections including mouse-tracking parallax on featured cars and velocity-based skewing.
- **Interactive Galleries**: Hover-revealed vertical expanding panel gallery showcasing vehicles.
- **Slot-Based Media Persistence**: Custom `<image-slot>` component for dragging and dropping imagery with local persistence via a sidecar JSON state.

## Tech Stack

- **Core**: HTML5, Vanilla CSS3 (custom layouts, grid, typography, custom scrollbars)
- **Scripting & Animation**: Vanilla JavaScript, GSAP (GreenSock Animation Platform), ScrollTrigger, Lenis Smooth Scroll
- **Development Tooling**: [Vite](https://vitejs.dev/)

## Getting Started

To run the project locally with hot-reloading:

### Prerequisites

Ensure you have [Node.js](https://nodejs.org/) installed.

### Installation

1. Install development dependencies:
   ```bash
   npm install
   ```

2. Start the local Vite server:
   ```bash
   npm run dev
   ```

3. Open the link provided in the terminal (typically `http://localhost:5173`) to view the application in your browser.

## Project Structure

```
├── index.html                   # Core entrance page (copied from Autohaus.dc.html)
├── Autohaus.dc.html             # Original design canvas HTML template
├── support.js                   # Design canvas custom runtime
├── image-slot.js                # Custom Web Component for local image placement
├── uploads/                     # Uploaded local media / imagery assets
├── screenshots/                 # UI screenshots and previews
├── .gitignore                   # Excluded build and OS cache files
├── package.json                 # Node package configuration
└── README.md                    # Project documentation
```

## License

This project is open-source and available under the [MIT License](LICENSE).
