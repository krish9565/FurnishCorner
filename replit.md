# FurnishCorners Interior Design Platform

## Overview

FurnishCorners is a full-stack interior design and home renovation platform that showcases portfolio projects, testimonials, and provides booking capabilities for design consultations. The application features a modern React frontend with a responsive design system and an Express.js backend with PostgreSQL database integration.

## User Preferences

Preferred communication style: Simple, everyday language.

## Recent Changes

**January 2025:**
- Built complete FurnishCorners interior design website
- Implemented portfolio showcase with category filtering
- Added booking system for design consultations and carpentry services
- Integrated WhatsApp communication
- Created responsive design with red/neutral color scheme
- User requested complete source code documentation

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite for fast development and optimized builds
- **Routing**: Wouter for lightweight client-side routing
- **UI Framework**: Radix UI primitives with Tailwind CSS for styling and shadcn/ui components for consistent design
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Form Handling**: React Hook Form with Zod validation for type-safe form validation
- **Styling**: Tailwind CSS with CSS custom properties for theming, neutral color palette with red primary accent

### Backend Architecture
- **Framework**: Express.js with TypeScript for API server
- **Database ORM**: Drizzle ORM for type-safe database operations with PostgreSQL
- **Validation**: Zod schemas for runtime type validation and API request/response validation
- **Development Setup**: Hot module replacement with Vite middleware in development, static file serving in production
- **Error Handling**: Centralized error handling middleware with structured error responses

### Data Storage Solutions
- **Primary Database**: PostgreSQL with Neon serverless driver for production scalability
- **Schema Design**: Three main entities - bookings, portfolio projects, and testimonials
- **Development Storage**: In-memory storage implementation for development/testing with sample data
- **Database Migrations**: Drizzle Kit for schema migrations and database management

### Authentication and Authorization
- **Current State**: No authentication system implemented - application is public-facing
- **Session Management**: Basic session infrastructure present but not actively used
- **Security**: CORS configuration and input validation through Zod schemas

### External Dependencies
- **Database**: Neon PostgreSQL for production database hosting
- **UI Components**: Radix UI for accessible, unstyled components
- **Styling**: Tailwind CSS for utility-first styling approach
- **Form Validation**: Zod for schema validation across frontend and backend
- **Image Assets**: Unsplash for portfolio project images
- **Development Tools**: Replit-specific plugins for development environment integration
- **WhatsApp Integration**: WhatsApp Business API link for customer communication