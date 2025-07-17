# Index.html - Main Entry Point

## Purpose
The main HTML file that serves as the entry point for the VR Plumbing Simulator. This file should establish the basic structure and load all necessary resources.

## Requirements

### HTML Structure
1. **Container div**: Main container that holds the entire application
2. **UI Overlay**: Transparent overlay for 2D UI elements that work in both VR and desktop modes
3. **Toolbar**: Contains tool selection, part inventory, and simulation controls
4. **Instructions Panel**: Dynamic instructions for current task/lesson
5. **Progress Indicator**: Shows completion status of current plumbing task
6. **Loading Screen**: Displays while 3D assets and physics world initialize

### Import Map Configuration
- **Three.js**: Latest stable version for 3D rendering
- **Cannon-es**: Physics engine for realistic object interactions
- **WebXR Polyfill**: For VR compatibility across devices
- **Nipple.js**: Touch controls for mobile devices

### Meta Tags
- Proper viewport settings for mobile and VR
- WebXR meta tags for VR discovery
- Performance optimization hints

### Accessibility
- ARIA labels for VR/screen reader compatibility
- Keyboard navigation support
- High contrast mode support
- Screen reader announcements for tool changes

### Performance Considerations
- Lazy loading of heavy 3D assets
- Progressive enhancement for different device capabilities
- Memory management for long simulation sessions

