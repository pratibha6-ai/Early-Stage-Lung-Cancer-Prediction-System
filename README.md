# LungScan AI - Medical Imaging Analysis Platform

## Overview
A comprehensive web application for early-stage lung cancer detection using medical imaging analysis. This is a **demonstration/educational system** that simulates AI-powered cancer detection workflows with realistic mock predictions.

## 🚨 Important Disclaimer
**This is NOT a real medical diagnostic tool.** This application uses simulated AI predictions for educational purposes only. It should never be used for actual medical diagnosis or treatment decisions.

## Technology Stack

### Frontend Architecture
- **React 18** - Modern React with hooks and functional components
- **TypeScript** - Full type safety across frontend and backend
- **Vite** - Lightning-fast development server and build tool
- **Tailwind CSS** - Utility-first CSS framework for responsive design
- **shadcn/ui** - High-quality component library built on Radix UI
- **Framer Motion** - Smooth animations and transitions
- **TanStack Query** - Server state management and caching
- **Wouter** - Lightweight client-side routing
- **React Hook Form + Zod** - Type-safe form handling and validation

### Backend Architecture
- **Node.js + Express** - RESTful API server
- **TypeScript** - Type-safe backend development
- **Multer** - File upload middleware for medical images
- **In-Memory Storage** - Development storage layer
- **Mock AI Service** - Simulated cancer detection algorithms

### UI/UX Features
- **Purple Theme** - Professional purple color scheme with light/dark modes
- **Responsive Design** - Works on desktop, tablet, and mobile
- **Real-time Processing** - Live updates during scan analysis
- **Accessibility** - ARIA labels, keyboard navigation, screen reader support
- **Professional Medical UI** - Clean, clinical interface design

## Mock AI Features (Educational Only)

### Simulated Capabilities
- **Multi-format Support**: Accepts DICOM, PNG, JPG, JPEG, TIFF, GIF, BMP, WebP
- **Cancer Detection**: Simulates positive/negative/inconclusive results
- **Stage Classification**: Simulates Stage I-IV cancer staging
- **Risk Assessment**: Generates age, smoking, family history risk factors
- **Future Risk Prediction**: 5-year cancer development probability
- **Treatment Recommendations**: Suggests appropriate treatment options
- **Follow-up Scheduling**: Automated appointment recommendations

### Dataset Information (Mock)
**Note: This system does NOT use real medical data or trained AI models.**

The simulation mimics results that would come from:
- Large-scale lung cancer imaging datasets (simulated)
- Multi-institutional medical research data (simulated)
- 3D/4D/5D imaging analysis (simulated)
- Advanced deep learning models (mocked)

In a real implementation, you would need:
- LIDC-IDRI (Lung Image Database Consortium)
- NIH Clinical Center datasets
- TCGA (The Cancer Genome Atlas) imaging data
- Institutional medical imaging archives
- FDA-approved diagnostic algorithms

## Installation & Setup

### Prerequisites
- Node.js 18+ 
- npm or yarn package manager

### Local Development Setup

1. **Clone or download the project files**

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   - Navigate to `http://localhost:5000`
   - The app serves both frontend and backend on the same port

### Project Structure
```
├── client/src/           # Frontend React application
│   ├── components/       # Reusable UI components
│   ├── pages/           # Page components
│   ├── lib/             # Utilities and API client
│   └── hooks/           # Custom React hooks
├── server/              # Backend Express server
│   ├── index.ts         # Server entry point
│   ├── routes.ts        # API routes
│   └── storage.ts       # Data storage layer
├── shared/              # Shared TypeScript types
│   └── schema.ts        # Database schemas and types
└── package.json         # Dependencies and scripts
```

## Key Features

### File Upload System
- Drag-and-drop interface
- Support for medical imaging formats
- File validation and size limits (50MB)
- Real-time upload progress

### Analysis Workflow
1. **Upload**: User selects CT scan or X-ray image
2. **Processing**: Simulated AI analysis (4-second delay)
3. **Results**: Comprehensive medical report with:
   - Cancer detection results with confidence scores
   - Risk factor analysis
   - Treatment recommendations
   - Follow-up scheduling

### Data Schema
- **Medical Scans**: Patient ID, file metadata, analysis status
- **Predictions**: AI results with medical recommendations
- **Users**: Authentication system (prepared for future use)

## Technical Implementation

### Mock AI Algorithm
The system simulates realistic medical AI behavior:
- 15% chance of positive cancer detection
- 5% chance of inconclusive results
- 80% chance of negative results
- Confidence scores between 85-99%
- Realistic medical terminology and recommendations

### Security Features
- File type validation
- Size limit enforcement
- HIPAA-compliant design patterns
- Secure file handling in memory

### Performance Optimizations
- Image preprocessing simulation
- Efficient state management
- Optimized re-rendering
- Responsive loading states

## Color Scheme
- **Light Theme**: Soft purple background with dark purple buttons
- **Dark Theme**: Deep purple backgrounds with vibrant purple accents
- **High Contrast**: Excellent readability and accessibility
- **Professional**: Medical-grade color psychology

## API Endpoints

### File Upload
```
POST /api/scans/upload
- Accepts multipart/form-data with image file
- Returns scan ID for tracking
```

### Scan Status
```
GET /api/scans/:id
- Returns scan processing status
- Polls every 2 seconds during analysis
```

### Prediction Results
```
GET /api/predictions/scan/:scanId
- Returns complete AI analysis results
- Includes all medical recommendations
```

## Deployment Notes

### For VS Code Development
1. Ensure Node.js 18+ is installed
2. Use VS Code with TypeScript extensions
3. Install all dependencies with `npm install`
4. Run `npm run dev` to start development server
5. Open `http://localhost:5000` in browser

### Production Considerations
- Replace mock AI with real medical AI service
- Implement proper database (PostgreSQL schema included)
- Add user authentication and authorization
- Implement HIPAA compliance measures
- Add proper medical data encryption
- Obtain FDA approval for diagnostic use

## Important Legal Notice
This software is for educational and demonstration purposes only. It does not provide actual medical diagnosis and should never be used for patient care without proper validation, training, and regulatory approval.