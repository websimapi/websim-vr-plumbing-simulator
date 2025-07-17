# Physics.js - Realistic Physics Simulation

## Purpose
Implement precise physics simulation for plumbing components, tools, and water flow using Cannon-es physics engine.

## Core Physics Systems

### Rigid Body Physics
- **Pipe Segments**: Realistic weight and collision for various pipe materials (PVC, copper, steel)
- **Fittings**: Accurate physics for elbows, tees, couplings, and adapters
- **Tools**: Proper weight and handling for wrenches, cutters, and measuring tools
- **Hardware**: Screws, bolts, clamps with realistic threading behavior

### Fluid Dynamics
- **Water Flow**: Realistic water pressure and flow through pipe systems
- **Leak Simulation**: Accurate water escape from poor connections
- **Pressure Testing**: Realistic pressure gauge readings
- **Drainage**: Gravity-based water flow through drain systems

### Material Properties
- **Pipe Materials**: Different friction, weight, and durability properties
- **Joint Types**: Threaded, soldered, glued, and compression fittings
- **Sealants**: Teflon tape, pipe dope, and gasket behavior
- **Corrosion**: Long-term material degradation simulation

### Collision Detection
- **Precision Fitting**: Exact alignment required for proper connections
- **Tool Interaction**: Realistic tool-to-object contact
- **Clearance Checking**: Prevent impossible installations
- **Damage Simulation**: Over-tightening and stress damage

### Constraints and Joints
- **Threaded Connections**: Realistic threading with proper torque
- **Soldered Joints**: Heat-based connection strength
- **Glued Connections**: Curing time and permanent bonds
- **Flexible Connections**: Realistic hose and flexible pipe behavior

### Performance Optimization
- **Sleeping Bodies**: Reduce computation for stationary objects
- **Spatial Partitioning**: Efficient collision detection
- **Simplified Shapes**: Performance-optimized collision meshes
- **Adaptive Timestep**: Maintain stability at 60fps

