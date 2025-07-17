# VR.js - Virtual Reality Integration

## Purpose
Comprehensive VR support for immersive plumbing education using WebXR API with seamless desktop fallback.

## VR System Requirements

### WebXR Integration
- **Device Detection**: Automatic VR headset detection and setup
- **Session Management**: Proper VR session initialization and cleanup
- **Fallback Handling**: Graceful degradation to desktop mode
- **Cross-Platform**: Support for Meta Quest, HTC Vive, Valve Index, etc.

### Hand Tracking
- **Controller Support**: Full 6DOF controller tracking
- **Hand Gesture Recognition**: Natural hand interactions for supported devices
- **Haptic Feedback**: Realistic vibration for tool use and collisions
- **Grip Detection**: Accurate grab/release mechanics

### Spatial Interaction
- **Object Manipulation**: Precise picking, moving, and placing of plumbing parts
- **Two-Handed Operations**: Realistic pipe cutting and threading
- **Tool Usage**: Proper wrench turning and measurement taking
- **Workspace Scaling**: Room-scale and standing VR support

### Comfort Features
- **Locomotion**: Teleportation and smooth movement options
- **Comfort Settings**: Vignetting, snap turning, and comfort modes
- **UI Adaptation**: 3D UI panels that follow user gaze
- **Safety Boundaries**: Respect VR guardian/chaperone systems

### Performance Optimization
- **Rendering**: Maintain 90fps for VR smoothness
- **Foveated Rendering**: Focus detail where user is looking
- **Reprojection**: Smooth experience even with occasional frame drops
- **Battery Management**: Efficient power usage on standalone headsets

### Accessibility
- **Multiple Height Support**: Accommodate seated and standing users
- **Colorblind Support**: Clear visual indicators beyond color
- **Audio Cues**: Spatial audio for tool feedback and instructions
- **Customizable Controls**: Remappable buttons and gestures

