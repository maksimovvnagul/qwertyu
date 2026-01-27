# Economics Club Website

## Overview

A static educational website for a high school Economics Club that explains economics as a science. The site provides an introduction to economics concepts, branches (micro/macro), famous economists, and real-life applications. It's designed as a single-page informational resource with smooth scrolling navigation and fade-in animations.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Technology**: Vanilla HTML, CSS, and JavaScript (no frameworks)
- **Design Pattern**: Single-page application with section-based navigation
- **Styling Approach**: CSS custom properties (variables) for theming with a clean, modern design
- **Typography**: Google Fonts integration (Inter for body, Playfair Display for headings)
- **Animations**: Intersection Observer API for scroll-triggered fade-in effects on content cards

### Key Design Decisions
1. **No Build Tools**: Pure static files without bundlers or preprocessors, making it simple to deploy and maintain
2. **Responsive Container**: Max-width container (1000px) with auto margins for centered content
3. **Sticky Navigation**: Fixed navigation bar for easy section access
4. **Card-Based Layout**: Content organized in `.card` sections with a grid system for sub-content

### File Structure
- `index.html` - Main HTML structure with semantic sections
- `style.css` - All styling with CSS variables for consistent theming
- `script.js` - Smooth scrolling and scroll-triggered animations

## External Dependencies

### CDN Resources
- **Google Fonts**: Inter (400, 600 weights) and Playfair Display (700 weight) for typography

### No Backend Dependencies
This is a purely static site with no server-side code, databases, or API integrations.