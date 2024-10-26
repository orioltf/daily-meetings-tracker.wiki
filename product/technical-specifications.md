- [Technical Specifications](#technical-specifications)
  - [Tech Stack](#tech-stack)
  - [Storage](#storage)
  - [User Interface](#user-interface)
  - [Browser Compatibility](#browser-compatibility)
  - [Performance](#performance)
  - [Data Security](#data-security)

# Technical Specifications

## Tech Stack

- Frontend:
  - TypeScript
  - Next.js with App Router
  - CSS (with PostCSS) and CSS Modules where strictly required only. No Tailwind
  - Shadcn/ui for components, with
    - `default` style
    - `rsc` true
    - `tsx` true
    - `cssVariables` true
    - next-theme
- Backend: None
- Database: IndexedDB or localStorage (browser)
- Deployment: Vercel

## Storage

- Browser-based storage (specific implementation TBD)
- Data persistence across browser sessions
- Project-specific data separation

## User Interface

- Clean, intuitive design
- Responsive layout
- No authentication required

## Browser Compatibility

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Progressive Web App capabilities for offline access

## Performance

- Fast loading times (<2s initial load)
- Efficient local data management

## Data Security

- All data stored locally
- No server-side storage
- Data backup/export capabilities (future enhancement)
