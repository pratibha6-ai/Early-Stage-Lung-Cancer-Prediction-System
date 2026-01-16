# Medical AI Scan Analysis Platform

## Overview

This is a medical AI scan analysis platform that allows healthcare professionals to upload medical images (CT scans, X-rays) and receive AI-powered cancer detection analysis. The application provides a complete workflow from image upload through processing to detailed medical reports with predictions, confidence scores, and treatment recommendations.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **React + TypeScript**: Modern React application with TypeScript for type safety
- **Vite**: Fast build tool and development server with hot module replacement
- **Tailwind CSS**: Utility-first CSS framework for responsive design
- **shadcn/ui**: High-quality component library built on Radix UI primitives
- **TanStack Query**: Server state management for API calls and caching
- **Wouter**: Lightweight client-side routing
- **Framer Motion**: Animation library for smooth UI transitions

### Backend Architecture
- **Express.js**: Node.js web framework handling API routes and middleware
- **TypeScript**: Full-stack type safety with ES modules
- **Multer**: File upload middleware for handling medical image uploads
- **In-Memory Storage**: Development storage layer with interfaces for future database integration
- **Mock AI Service**: Simulated cancer detection algorithms for demonstration

### State Management
- **Multi-stage UI Flow**: Upload → Processing → Results workflow with proper state transitions
- **Real-time Updates**: Polling mechanism to track scan analysis progress
- **Form Management**: React Hook Form with Zod validation for type-safe forms

### Database Design (Prepared for PostgreSQL)
- **Users Table**: User authentication and profile management
- **Medical Scans Table**: Scan metadata, file information, and processing status
- **Predictions Table**: AI analysis results with confidence scores, risk assessments, and medical recommendations
- **Drizzle ORM**: Type-safe database queries with schema validation

### File Upload System
- **Multi-format Support**: DICOM, PNG, JPG, JPEG, TIFF medical image formats
- **File Validation**: Type checking and size limits (50MB max)
- **Secure Processing**: Memory-based storage with proper error handling

### API Architecture
- **RESTful Endpoints**: Clean API design for scans and predictions
- **Error Handling**: Comprehensive error middleware with proper HTTP status codes
- **Request Logging**: Detailed API request/response logging for debugging
- **Type-safe Schemas**: Shared TypeScript types between frontend and backend

### UI/UX Design Patterns
- **Progressive Disclosure**: Step-by-step workflow reducing cognitive load
- **Real-time Feedback**: Loading states and progress indicators
- **Accessibility**: ARIA labels, keyboard navigation, and screen reader support
- **Responsive Design**: Mobile-first approach with adaptive layouts
- **Dark Mode**: System preference detection with manual toggle

### Development Workflow
- **Shared Types**: Common schema definitions in `/shared` directory
- **Path Aliases**: Clean import paths with TypeScript path mapping
- **Hot Reloading**: Instant feedback during development
- **Type Checking**: Strict TypeScript configuration preventing runtime errors

## External Dependencies

### Core Framework Dependencies
- **@neondatabase/serverless**: PostgreSQL database driver for Neon cloud database
- **drizzle-orm**: Type-safe ORM with PostgreSQL dialect support
- **connect-pg-simple**: PostgreSQL session store for Express sessions

### UI Component Libraries
- **@radix-ui/***: Comprehensive set of accessible UI primitives (30+ components)
- **@tanstack/react-query**: Server state management and caching
- **class-variance-authority**: Utility for creating type-safe component variants
- **tailwindcss**: CSS framework for rapid UI development

### File Handling
- **multer**: Multipart form data parsing for file uploads
- **@types/multer**: TypeScript definitions for multer

### Development Tools
- **tsx**: TypeScript execution engine for Node.js
- **esbuild**: Fast JavaScript bundler for production builds
- **@replit/vite-plugin-***: Replit-specific development enhancements

### Form and Validation
- **react-hook-form**: Performant forms with minimal re-renders
- **@hookform/resolvers**: Validation resolver for Zod integration
- **zod**: TypeScript-first schema validation
- **drizzle-zod**: Automatic Zod schema generation from Drizzle tables

### Styling and Animation
- **framer-motion**: Production-ready motion library for React
- **lucide-react**: Modern icon library with consistent design
- **clsx + tailwind-merge**: Conditional CSS class composition