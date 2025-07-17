# Main.js - Application Core

## Purpose
The central orchestrator that initializes and manages all subsystems of the VR Plumbing Simulator.

## Core Responsibilities

### Scene Management
- **3D Scene Setup**: Initialize Three.js scene with proper lighting
- **Camera System**: Switchable between desktop and VR cameras
- **Environment Loading**: Workshop/bathroom/basement environments
- **Asset Management**: Efficient loading and disposal of 3D models

### System Integration
- **Physics Engine**: Coordinate with physics.js for realistic interactions
- **VR Manager**: Handle VR/desktop mode switching
- **UI Manager**: Manage 2D/3D UI state synchronization
- **Tool Manager**: Coordinate tool selection and usage

### Application Lifecycle
- **Initialization**: Proper startup sequence with loading feedback
- **Update Loop**: 60fps game loop with delta time management
- **Cleanup**: Memory management and resource disposal
- **Error Handling**: Graceful fallbacks for unsupported features

### Event System
- **Input Handling**: Mouse, keyboard, touch, and VR controller inputs
- **Tool Events**: Pick up, drop, use, and combine tools
- **Physics Events**: Collision detection and response
- **UI Events**: Menu navigation and settings changes

### Performance Optimization
- **LOD System**: Level of detail for distant objects
- **Culling**: Frustum and occlusion culling
- **Batching**: Efficient rendering of similar objects
- **Memory Management**: Proper cleanup of unused resources

### Save/Load System
- **Progress Tracking**: Save completion status of lessons
- **Settings**: User preferences and customizations
- **Analytics**: Anonymous usage data for improvement
- **Offline Support**: Basic functionality without internet

