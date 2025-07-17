# Styles.css - Visual Design System

## Purpose
Comprehensive styling for the VR Plumbing Simulator that works across desktop, mobile, and VR environments.

## Design Requirements

### Color Palette
- **Primary**: Professional blue (#2196F3) - represents water/plumbing
- **Secondary**: Industrial orange (#FF9800) - represents tools/warnings
- **Success**: Green (#4CAF50) - correct connections/completions
- **Error**: Red (#F44336) - incorrect actions/warnings
- **Background**: Dark theme (#1a1a1a) to reduce eye strain in VR

### Typography
- **Primary Font**: Roboto or system font for clarity in VR
- **Sizes**: Responsive scaling for different viewing distances
- **Weight**: Medium/Bold for important UI elements
- **Contrast**: WCAG AA compliant for accessibility

### Layout System
- **Grid**: CSS Grid for tool organization
- **Flexbox**: For responsive UI components
- **Z-index Management**: Proper layering for UI overlays
- **Mobile-first**: Progressive enhancement for larger screens

### VR-Specific Styling
- **UI Panels**: Curved surfaces that work well in 3D space
- **Button Sizing**: Minimum 44px touch targets
- **Hover States**: Clear visual feedback for hand tracking
- **Depth Indicators**: Subtle shadows and highlighting

### Animations
- **Smooth Transitions**: 200-300ms for UI state changes
- **Loading Animations**: Engaging progress indicators
- **Feedback Animations**: Success/error state confirmations
- **Performance**: 60fps compatible animations

### Responsive Design
- **Mobile**: Touch-friendly interface with gesture support
- **Desktop**: Keyboard shortcuts and mouse interactions
- **VR**: Hand tracking compatible UI elements
- **Accessibility**: Screen reader and keyboard navigation

