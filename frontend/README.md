# Orbital Shield AI

A NASA/SpaceX-inspired space intelligence dashboard for real-time satellite tracking, collision detection, and orbital debris monitoring.

## Features

### 3D Globe Visualization
- Interactive Earth globe with realistic atmosphere rendering
- Animated orbital paths with glowing trails
- Real-time visualization of satellites, debris, and space stations
- Radar sweep animation effect
- Mouse controls: rotate, zoom, and pan

### Dashboard Panels
- **Stats Sidebar** - Live counts of tracked objects, satellites, debris, and high-risk items with global risk assessment
- **Alert Panel** - Collision warnings with time-to-closest-approach, minimum distance, and probability metrics
- **Object Details** - Detailed view of selected objects including velocity, altitude, inclination, and AI risk scoring

### Timeline Controller
- Simulate orbital positions up to 72 hours ahead
- Adjustable playback speeds (1x, 2x, 4x, 8x)
- Play/pause controls for animation

### Visual Effects
- Deep space background with animated starfield
- Glassmorphism UI with neon glow accents
- Smooth animations powered by Framer Motion
- HUD-style interface elements

## Tech Stack

- **Framework**: Next.js 15 (App Router)
- **3D Rendering**: Three.js with React Three Fiber
- **Animations**: Framer Motion
- **Styling**: Tailwind CSS v4
- **UI Components**: shadcn/ui
- **Language**: TypeScript

## Getting Started

### Prerequisites

- Node.js 18+
- pnpm (recommended) or npm

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd orbital-shield-ai

# Install dependencies
pnpm install

# Start the development server
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) to view the dashboard.

## Project Structure

```
├── app/
│   ├── globals.css          # Global styles and design tokens
│   ├── layout.tsx           # Root layout
│   └── page.tsx             # Main dashboard page
├── components/
│   ├── alert-panel.tsx      # Collision alert notifications
│   ├── globe-3d.tsx         # 3D Earth globe with orbital visualization
│   ├── object-details.tsx   # Selected object information panel
│   ├── space-background.tsx # Animated starfield background
│   ├── stats-sidebar.tsx    # Statistics and metrics sidebar
│   └── timeline-controller.tsx # Time simulation controls
├── lib/
│   └── space-data.ts        # Mock data for satellites and debris
└── public/
```

## Usage

### Interacting with the Globe
- **Click and drag** to rotate the view
- **Scroll** to zoom in/out
- **Click on objects** to view detailed information

### Timeline Controls
- Use the slider to jump to a specific time
- Click play/pause to animate orbital movements
- Adjust speed with the speed selector (1x-8x)

### Alert Monitoring
- High-risk collisions appear at the top of the alert panel
- Click on alerts to focus on the involved objects
- Risk levels: Critical (red), High (orange), Medium (yellow)

## Customization

### Adding New Satellites
Edit `lib/space-data.ts` to add new tracked objects:

```typescript
{
  id: 'new-sat-001',
  name: 'New Satellite',
  type: 'satellite',
  altitude: 450,
  velocity: 7.6,
  inclination: 51.6,
  raan: 120,
  argOfPerigee: 45,
  trueAnomaly: 180,
  color: '#00ff88',
  risk: 'low'
}
```

### Modifying Colors
Update design tokens in `app/globals.css`:

```css
--primary: oklch(0.65 0.22 255);  /* Primary blue */
--accent: oklch(0.7 0.18 280);    /* Purple accent */
--glow: oklch(0.75 0.25 200);     /* Cyan glow */
```

## Performance Notes

- The 3D scene uses instanced rendering for optimal performance
- Orbital calculations are simplified for demo purposes
- For production use, consider integrating with real TLE (Two-Line Element) data from sources like CelesTrak

## License

MIT License - see LICENSE file for details.

## Acknowledgments

- Inspired by NASA's Orbital Debris Program Office
- SpaceX mission control interfaces
- Three.js community for 3D rendering techniques
