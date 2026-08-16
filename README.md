# FlowCast — AI-Powered Smart Traffic Flow Prediction Platform

## Overview

FlowCast is a comprehensive web application for AI-powered traffic flow prediction. The platform uses machine learning models (LSTM-Transformer, TrafficGAN, Ensemble) to predict traffic congestion, optimize routes, and provide real-time traffic intelligence.

## Project Structure

```
flowcast/
├── client/
│   ├── index.html          # Main HTML entry with Google Fonts
│   ├── public/             # Static assets
│   └── src/
│       ├── App.tsx         # Main app with routing
│       ├── index.css       # Global styles (Urban Pulse dark theme)
│       ├── main.tsx        # React entry point
│       ├── components/
│       │   ├── Header.tsx  # Navigation header
│       │   ├── Footer.tsx  # Site footer
│       │   ├── ErrorBoundary.tsx
│       │   ├── Map.tsx     # Google Maps integration
│       │   └── ui/         # shadcn/ui components
│       ├── pages/
│       │   ├── Home.tsx          # Landing page with hero, features, stats
│       │   ├── Dashboard.tsx     # Traffic command center with charts
│       │   ├── Prediction.tsx    # ML prediction engine interface
│       │   ├── Routes.tsx        # Smart route optimizer
│       │   ├── About.tsx         # Project info, team, timeline
│       │   ├── Documentation.tsx # API docs, code examples
│       │   └── NotFound.tsx      # 404 page
│       ├── contexts/
│       │   └── ThemeContext.tsx
│       ├── hooks/
│       │   ├── useComposition.ts
│       │   ├── useMobile.tsx
│       │   └── usePersistFn.ts
│       └── lib/
│           └── utils.ts
├── server/
│   └── index.ts          # Express server for production
├── shared/
│   └── const.ts          # Shared constants
├── ideas.md              # Design brainstorm document
├── package.json          # Dependencies
├── tsconfig.json         # TypeScript config
├── tsconfig.node.json    # Node TypeScript config
├── vite.config.ts        # Vite configuration
├── components.json       # shadcn/ui config
└── .prettierrc           # Prettier config
```

## Tech Stack

### Frontend
- **React 19** with TypeScript
- **Tailwind CSS 4** (Urban Pulse dark theme)
- **shadcn/ui** component library
- **Recharts** for data visualization
- **Framer Motion** for animations
- **Wouter** for routing
- **Space Grotesk** display font + **Inter** body font

### Design System: Urban Pulse
- Dark slate base (#0F172A)
- Teal accent (#14B8A6) for primary actions
- Amber (#F59E0B) for warnings
- Red (#EF4444) for critical alerts
- HUD corner brackets on cards
- Pulse signal animations
- Asymmetric dashboard layouts

## Pages

1. **Home (/)** - Landing page with hero section, feature grid, stats bar, how-it-works section, AI engine overview, and CTA
2. **Dashboard (/dashboard)** - Traffic command center with KPI cards, 24-hour flow chart, active alerts, congestion by zone, vehicle mix pie chart, hourly comparison, and traffic map
3. **Prediction (/prediction)** - ML model selection, location/time window picker, forecast chart with confidence bands, and model performance metrics
4. **Routes (/routes)** - Route planner with origin/destination inputs, suggested routes with scoring, fuel/CO2 estimates, and AI recommendations
5. **About (/about)** - Project overview, mission values, technology stack, project timeline, team members, and statistics
6. **Documentation (/documentation)** - API reference, code examples (TypeScript, Python, WebSocket), model architecture diagram, and data pipeline documentation

## Getting Started

```bash
cd flowcast
pnpm install
pnpm dev
```

The development server starts at http://localhost:3000/

## Build for Production

```bash
pnpm build
pnpm start
```

## API Endpoints (Conceptual)

| Method | Path | Description |
|--------|------|-------------|
| GET | /api/v1/predict | Get traffic prediction |
| POST | /api/v1/route/optimize | Calculate optimal route |
| GET | /api/v1/traffic/current | Real-time traffic conditions |
| POST | /api/v1/traffic/subscribe | Subscribe to real-time updates |
| GET | /api/v1/models/health | Check ML model status |
| POST | /api/v1/data/ingest | Submit traffic data |

## License

MIT License

## Built With

- Vite 7
- TypeScript 5.6
- React 19
- Tailwind CSS 4
- Recharts 2.15
- Framer Motion 12

