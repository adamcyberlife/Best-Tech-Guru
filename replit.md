# replit.md

## Overview

This is a cyberpunk-themed "Developer Affirmations" application. Users can view random motivational affirmations tailored for developers, displayed with matrix-style glitch animations. The app features a stylized terminal/hacker aesthetic with neon green colors, scanline effects, and a boot-up sequence animation.

The core functionality is simple: fetch and display random affirmations from a database, with the ability to add new affirmations through a modal interface.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: TanStack React Query for server state
- **Styling**: Tailwind CSS with custom cyberpunk theme (neon green, dark backgrounds)
- **UI Components**: shadcn/ui component library (New York style) with Radix UI primitives
- **Animations**: Framer Motion for glitch effects and transitions
- **Build Tool**: Vite with path aliases (@/, @shared/, @assets/)

### Backend Architecture
- **Framework**: Express.js on Node.js
- **API Design**: REST endpoints defined in shared/routes.ts with Zod validation
- **Database ORM**: Drizzle ORM with PostgreSQL dialect
- **Development**: Hot reloading via Vite middleware in dev mode

### Project Structure
```
client/           # React frontend
  src/
    components/   # UI components including shadcn/ui
    pages/        # Route pages (Home, not-found)
    hooks/        # Custom React hooks
    lib/          # Utilities and query client
server/           # Express backend
  index.ts        # Server entry point
  routes.ts       # API route handlers
  storage.ts      # Database access layer
  db.ts           # Database connection
shared/           # Shared code between client/server
  schema.ts       # Drizzle schema definitions
  routes.ts       # API contract with Zod schemas
```

### Data Flow
1. API contracts defined in `shared/routes.ts` with Zod schemas
2. Database schema in `shared/schema.ts` using Drizzle
3. Server routes validate and handle requests in `server/routes.ts`
4. Client uses custom hooks (`use-affirmations.ts`) that leverage React Query and the shared API types

### Build Process
- Development: `npm run dev` - runs Vite dev server with Express backend
- Production: `npm run build` - builds frontend with Vite, bundles backend with esbuild
- Output: `dist/` folder with `index.cjs` (server) and `public/` (static assets)

## External Dependencies

### Database
- **PostgreSQL**: Required for production. Connection via `DATABASE_URL` environment variable
- **Drizzle Kit**: Schema migrations with `npm run db:push`

### Key NPM Packages
- `drizzle-orm` / `drizzle-zod`: Database ORM and schema validation
- `@tanstack/react-query`: Server state management
- `framer-motion`: Animation library for glitch effects
- `lucide-react`: Icon library
- `zod`: Runtime type validation for API contracts
- Full shadcn/ui component suite via Radix UI primitives

### Environment Variables
- `DATABASE_URL`: PostgreSQL connection string (required)
- `PORT`: Server port (defaults to 5000)
- `NODE_ENV`: development or production