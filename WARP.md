# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Development Commands

### Essential Commands
- `npm install` - Install all dependencies
- `npm start` - Start production server on port 3000
- `npm run dev` - Start development server with auto-reload (uses nodemon)
- `npm run serve` - Serve static files without Node.js server

### Build Commands
- `npm run build` - Build for production using webpack

## Project Architecture

### Core Components
This is a Figma-to-Code converter web application with a dual architecture:

1. **Client-Side Mode**: Static files served directly for simple usage
2. **Server-Side Mode**: Node.js Express server with API proxy capabilities

### Architecture Patterns

**Frontend (Client-Side)**
- **Entry Point**: `public/index.html` - Single-page application with tabbed interface
- **Main Logic**: `public/script.js` - Handles UI interactions, Figma API calls, and code generation
- **Styling**: `public/styles.css` - Application styling with responsive design

**Backend (Server-Side)**
- **Server**: `src/server.js` - Express server providing CORS proxy and advanced code generation
- **API Endpoints**:
  - `POST /api/figma/file/:fileId` - Proxy Figma API calls to avoid CORS
  - `POST /api/figma/file/:fileId/nodes` - Fetch specific Figma nodes
  - `POST /api/generate-code` - Advanced server-side code generation

### Key Classes and Functions

**Server-Side Code Generation (`src/server.js`)**
- `CodeGenerator` class - Main code generation engine
  - `generate()` - Processes entire design data
  - `processFrame()` - Converts Figma frames to code
  - `generateHTML()` - Creates semantic HTML with accessibility
  - `generateCSS()` - Generates responsive CSS with media queries
  - `generateJS()` - Adds interactivity for buttons and interactive elements
  - `extractStyles()` - Parses Figma styles to CSS properties

**Client-Side Processing (`public/script.js`)**
- `convertFigmaDesign()` - Main conversion orchestrator
- `fetchFigmaDesign()` - Direct Figma API integration
- `generateCodeFromDesign()` - Client-side code generation
- `processFrame()` and `processNode()` - Figma design tree parsing
- `updateCodeOutput()` and `updatePreview()` - UI updates

### Data Flow
1. User inputs Figma URL and API token
2. Client extracts file ID from URL
3. Figma API call (direct or via proxy) fetches design data
4. Design data processed through generation pipeline
5. Code output displayed in tabbed interface with live preview

### Framework Support
- **Target Frameworks**: HTML/CSS, React, Vue.js, Angular
- **CSS Frameworks**: Vanilla CSS, Tailwind CSS, Bootstrap, Styled Components
- **Generation Logic**: Framework-specific templates in generation functions

### API Integration
- **Figma API**: Integrates with Figma REST API v1
- **Authentication**: Uses personal access tokens
- **CORS Handling**: Server proxy endpoints for production use
- **Rate Limiting**: Configurable via environment variables

### Environment Configuration
Uses `.env` file for:
- `PORT` - Server port (default: 3000)
- `NODE_ENV` - Environment mode
- `FIGMA_API_TOKEN` - Optional default token
- `RATE_LIMIT` - API rate limiting
- `ALLOWED_ORIGINS` - CORS configuration

## Development Notes

### Code Generation Logic
The core conversion happens in two phases:
1. **Parsing**: Figma design tree traversal and node analysis
2. **Generation**: Framework-specific code output with responsive design

### Testing Approach
- No specific test framework configured
- Manual testing via web interface
- Test with various Figma design files and frameworks

### Figma Design Requirements
- Designs must be accessible via public URL or user must have permissions
- Works best with structured designs using frames and components
- Supports text, rectangles, vectors, and interactive elements

### Error Handling
- Client-side error display via alerts and console logging
- Server-side error middleware with structured JSON responses
- Figma API error proxying with appropriate status codes

### Performance Considerations
- Large Figma files may take longer to process
- CSS optimization includes duplicate rule removal
- Optional code minification for production builds
