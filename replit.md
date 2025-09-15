# Rest Express Game - 3D Collectible Game

## Overview

This is a full-stack web application built with Express.js backend and React frontend, featuring a 3D collectible game using React Three Fiber. The application combines modern web technologies to create an interactive 3D gaming experience with a REST API backend.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **React 18** with TypeScript for the user interface
- **React Three Fiber** for 3D graphics and game rendering
- **Tailwind CSS** with custom design system using Radix UI components
- **Zustand** for state management (game state, audio controls)
- **TanStack Query** for server state management
- **Vite** as the build tool and development server

### Backend Architecture
- **Express.js** server with TypeScript
- **RESTful API** structure with `/api` prefix
- **In-memory storage** with interface for future database integration
- **Development middleware** for request logging and error handling

### Game Engine
- **Three.js** for 3D rendering through React Three Fiber
- **Custom game loop** with collision detection
- **Audio system** with mute/unmute controls
- **Keyboard controls** for player movement (WASD/Arrow keys)

## Key Components

### Database Layer
- **Drizzle ORM** configured for PostgreSQL
- **Neon Database** as the PostgreSQL provider
- **Schema definitions** in shared directory for type safety
- **Migration system** with `drizzle-kit`

### Game Systems
- **Player Controller**: Handles movement, collision detection, and camera following
- **Game World**: Manages obstacles, collectibles, and ground rendering
- **Audio Manager**: Controls background music and sound effects
- **State Management**: Centralized game state with phase management (ready/playing/ended)

### UI Components
- **Radix UI** primitives for accessible components
- **Custom game UI** with score display and controls
- **Responsive design** with mobile considerations
- **Theme system** with CSS custom properties

## Data Flow

### Game State Flow
1. Game initializes in "ready" phase
2. Player starts game by pressing Space or clicking
3. Game transitions to "playing" phase
4. Player movement updates position and checks collisions
5. Collectible pickup updates score and collection count
6. Obstacle collision triggers "ended" phase
7. Player can restart to return to "ready" phase

### API Data Flow
1. Client makes requests to `/api/*` endpoints
2. Express routes handle requests using storage interface
3. Storage layer abstracts data operations (currently in-memory)
4. Responses sent back with proper error handling

## External Dependencies

### Core Libraries
- **@neondatabase/serverless**: Database connection for PostgreSQL
- **drizzle-orm**: Type-safe ORM for database operations
- **@react-three/fiber**: React renderer for Three.js
- **@react-three/drei**: Helper components for React Three Fiber
- **@tanstack/react-query**: Server state management

### UI & Styling
- **@radix-ui/***: Accessible UI component primitives
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Component variant management
- **lucide-react**: Icon library

### Development Tools
- **vite**: Fast build tool and development server
- **tsx**: TypeScript execution for Node.js
- **esbuild**: Fast JavaScript bundler for production

## Deployment Strategy

### Build Process
1. **Frontend Build**: Vite builds React app to `dist/public`
2. **Backend Build**: ESBuild bundles server code to `dist/index.js`
3. **Database**: Drizzle migrations apply schema changes

### Production Setup
- **Environment Variables**: `DATABASE_URL` required for database connection
- **Asset Handling**: Static files served from `dist/public`
- **API Routes**: Express server handles both API and static file serving

### Development Workflow
- **Hot Reload**: Vite dev server with HMR for frontend
- **API Development**: Express server with tsx for TypeScript execution
- **Database**: Drizzle push for schema synchronization

### Scaling Considerations
- **Storage Interface**: Designed for easy migration from memory to database
- **Asset Optimization**: Support for large 3D models and audio files
- **Performance**: Game loop optimized for 60fps rendering