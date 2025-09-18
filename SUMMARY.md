# NodeBase - Workflow Application Summary

## Overview

**NodeBase** is a visual workflow application built on top of [tldraw](https://github.com/tldraw/tldraw), providing a node-based visual programming interface for creating executable workflows. The application allows users to connect functional nodes to build computational graphs with real-time execution capabilities.

## Key Features

### 🔧 Core Functionality
- **Visual Node Editor**: Drag-and-drop interface for creating workflow diagrams
- **Real-time Execution**: Nodes update instantly to show computational results
- **Interactive Connections**: Click and drag to connect node inputs and outputs
- **Async Workflow Execution**: Simulates real-world service integration with play/stop controls

### 🎯 Node Types
- **Mathematical Operations**: Add, Subtract, Multiply, Divide nodes
- **Input Controls**: Slider node for numeric input with visual controls
- **Logic Operations**: Conditional node for branching logic
- **Data Sources**: Earthquake node for external data integration

### 🎨 User Interface
- **Vertical Toolbar**: Custom workflow-focused tool palette
- **On-Canvas Node Picker**: Context-sensitive node creation interface
- **Workflow Regions**: Visual grouping of connected nodes with execution controls
- **Port-based Interactions**: Click output ports to create new connected nodes

## Technical Architecture

### Built With
- **React 18** + **TypeScript** - Modern React development
- **Vite** - Fast development build tool
- **tldraw 4.0** - Extensible drawing canvas framework
- **Classnames** - CSS class management
- **Radix UI** - Accessible UI components

### Core Systems

#### 1. Node System (`src/nodes/`)
- **NodeShapeUtil**: Custom tldraw shape implementation for workflow nodes
- **Node Definitions**: Extensible architecture for creating new node types
- **Port Management**: Input/output connection points with value propagation
- **Type Safety**: Full TypeScript validation for node data

#### 2. Connection System (`src/connection/`)
- **Connection Shapes**: Visual links between nodes
- **Binding Utilities**: Manages relationships between connected shapes
- **Smart Insertion**: Ability to insert nodes within existing connections
- **Z-order Management**: Keeps connections below other shapes

#### 3. Execution Engine (`src/execution/`)
- **Real-time Updates**: Instant value propagation through connected nodes
- **Async Execution**: Simulates real-world API calls and service integration
- **Execution Graph**: Manages workflow state and execution flow

#### 4. Port Interaction (`src/ports/`)
- **Interactive Ports**: Click and drag behaviors for creating connections
- **Visual Feedback**: Hover states and connection previews
- **State Management**: Custom tldraw tool extensions for port interactions

## Development Patterns

### Creating New Node Types
1. Extend `NodeDefinition` abstract class in `src/nodes/types/`
2. Implement required methods: `getDefault()`, `getPorts()`, `execute()`, etc.
3. Add to `NodeDefinitions` registry in `nodeTypes.tsx`
4. Update toolbar configuration

### Custom Interactions
- Leverage tldraw's extensible tool system
- Custom state machines for specialized behaviors
- Event handling through tldraw's reactive system

## File Structure
```
src/
├── App.tsx                 # Main application with tldraw integration
├── nodes/                  # Node system implementation
│   ├── NodeShapeUtil.tsx   # Core node shape definition
│   ├── nodeTypes.tsx       # Node type registry and utilities
│   └── types/              # Individual node implementations
├── connection/             # Connection system for linking nodes
├── ports/                  # Port interaction and management
├── execution/              # Workflow execution engine
└── components/             # UI components and toolbar
```

## Usage & Development

### Getting Started
```bash
# Install dependencies
yarn install

# Start development server
yarn dev

# Open http://localhost:5173
```

### Key Interactions
- **Create Nodes**: Use vertical toolbar or drag from toolbar
- **Connect Nodes**: Drag from output ports to input ports
- **Insert Nodes**: Click on connection midpoints
- **Execute Workflows**: Use play button on workflow regions
- **Real-time Values**: Watch values propagate through connections

## Extensibility

The application is designed for extensibility:
- **Custom Node Types**: Easy to add new computational nodes
- **External Integrations**: Built-in patterns for API integration
- **UI Customization**: Flexible toolbar and component system
- **Execution Patterns**: Support for both sync and async operations

## License & Attribution

- **MIT License** - Open source project
- **Based on tldraw** - Leverages tldraw's powerful canvas framework
- **Community Driven** - Designed as a starter template for workflow applications

---

**NodeBase** serves as a comprehensive foundation for building visual programming tools, workflow automation systems, and node-based editors with professional-grade interactivity and extensibility.
